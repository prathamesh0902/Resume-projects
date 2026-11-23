# Lineage Lens ETL — End-to-End Data Lineage & Architecture Analysis

---

## 1. Executive Summary

Lineage Lens ETL is a metadata pipeline that reverse-engineers **column/table lineage** for Comcast's EBI data platform by:

1. Parsing raw SQL/PySpark/BTEQ scripts and view DDL from Git using an **LLM (Azure OpenAI GPT-4.1)**.
2. Enriching the extracted lineage with schema metadata from **Teradata DBC**, asset/ownership lookups, and process-control lag metrics.
3. Tracing/merging per-layer lineage graphs (Martech → Model/MLOps → Gold → Silver → Bronze → EBI → Reports) into unified upstream/downstream graphs using a custom BFS engine (`core/`).
4. Loading the final graphs into **Aurora MySQL** (`lineagelens` / `lineagelens_prod`), a **DBASS MySQL** schema (`ebi`) for the DX API, an **Atlas** metadata catalog, and a **Neo4j** graph database for interactive traversal.
5. Serving a UI (search, STTM/column trace, table-level graph, asset-level graph, impact analysis) from the final Aurora tables.

The system spans **7+ heterogeneous source systems** (Git/GHE, Teradata NDW, MySQL `ebi_dev`/`ebi`, Aurora `lineagelens`, DBASS `ebi`, MinIO/S3, Databricks/QueryFabric, Neo4j), is orchestrated partly by **Kubernetes pods + Airflow DAGs**, and relies heavily on **manually-run Jupyter notebooks** for later pipeline stages — a significant operational and reproducibility risk (see §9).

---

## 2. System Architecture Overview

```mermaid
flowchart TB
    subgraph SOURCES["Sources"]
        GIT["Git/GHE repos\n(BTEQ .sql, Spark .sql/.py, Views)"]
        TD["Teradata NDW\nDBC.columnsV, PROCESS_CONTROL/MASTER"]
        S3["MinIO / S3\n(dx.dl.comcast.ebidata, Martech xlsx)"]
        QF["Databricks / QueryFabric\n(dx_aie catalogs)"]
        MYD["MySQL ebi_dev\n(bteq raw)"]
    end

    subgraph BRONZE["Bronze Layer (Automated: pod + Airflow)"]
        BTEQP["bteq_ai_parser.py\nBteqLineageAiParser"]
        SPARKP["spark_ai_parser.py\nLineageAiParser"]
        VIEWP["view_parser.py\nViewParser (Airflow)"]
        OAI["open_ai_chat_executor.py\nOpenAIChatExecutor -> Azure OpenAI"]
        LDP["Lineage_data_prep*.py\nLineageDataProcessor / LineageTracer"]
    end

    subgraph MYSQL["MySQL: ebi_dev / ebi (DBASS)"]
        T1[(ebi_dev.table_details / column_details)]
        T2[(ebi.table_details_bteq / column_details_bteq)]
        T3[(ebi.table_details_spark / column_details_spark)]
        T4[(ebi.view_star_expand_lineage)]
        T5[(ebi.cross_ref_asset_nm / viewstoasset_mapping)]
    end

    subgraph AURORA["Aurora: lineagelens (dev) / lineagelens_prod"]
        A1[(lineage_ebi_data_skipped_volatile)]
        A2[(lineage_ebi_data)]
        A3[(model_metadata / mlops_table_details)]
        A4[(reporting_table_details)]
        A5[(is_searchable / ui_is_searchable)]
        A6[(lineage_column_minimal_data)]
        A7[(lineage_ebi_level1_minimal_data)]
        A8[(lineage_table_minimal_data)]
        A9[(lineage_ui_level_data / lineage_ui_asset_level_data)]
        %% lines 60-61 (nodes A10 and A11) were not visible in the screenshots
    end

    subgraph CORE["core/ Lineage Engine"]
        LB["LineageBuilder"]
        LH["LineageHop.upstream_compress / downstream_retrace"]
        LM["LineageMerger / merge_lineages"]
        TG["TraceLineageGeneric (BFS)"]
    end

    subgraph CONSUMERS["Consumption"]
        UI["Lineage Lens UI\n(search, STTM, graph, impact analysis)"]
        DXAPI["DX API\n(reads DBASS ebi.lineage_column_minimal_data)"]
        ATLAS["Atlas Catalog\n(ebi_atlas_dev.assets/tables_meta)"]
        NEO["Neo4j Graph DB\n(lineage_loader.py / lineage_reader.py)"]
    end

    GIT --> BTEQP & SPARKP & VIEWP
    OAI -.LLM parse.-> BTEQP
    OAI -.LLM parse.-> SPARKP
    TD --> BTEQP
    TD --> SPARKP
    BTEQP --> T2
    SPARKP --> T3
    VIEWP --> T4
    MYD --> LDP
    T1 & T2 & T3 & T4 & T5 --> LDP
    LDP --> A1 & A2
    QF --> A3
    S3 --> A4
    A1 & A2 & A3 & A4 --> A5
    A1 & A2 & A3 & A4 & S3 --> CORE
    CORE --> A6 & A7 & A8 & A9 & A11
    A9 --> UI
    A6 --> DXAPI
    A9 & A5 --> ATLAS
    A2 --> NEO
    NEO --> NEO
```

---

## 3. Inventory of Data Sources, Ingestion Points, APIs, Files & Storage

| # | Source / System | Connector | Used By | Notes |
|---|---|---|---|---|
| 1 | **Git/GHE repositories** (BTEQ `.sql`, Spark `.sql`/`.py`, view DDL) | `curl` with GHE token | [bteq_ai_parser.py](../Bronze_layer/utilities/bteq_ai_parser.py), [spark_ai_parser.py](../Bronze_layer/utilities/spark_ai_parser.py), `view_parser.py` | Hardcoded GHE token found in parser source (see §10.1) |
| 2 | **Azure OpenAI (GPT-4.1)** | HTTPS REST via `SecureAzureOpenAIClient` | [open_ai_chat_executor.py](../Bronze_layer/utilities/open_ai_chat_executor.py) | Endpoint `https://cieclineagepoc.openai.azure.com/`, prompt templates `bteq_parse_prompt.md`, `spark_parse_prompt.md` |
| 3 | **Teradata NDW** (DBC system views, process control) | ODBC/LDAP via `DatabaseConnector.teradata_connect()` | `dbc_extractor.py`, `Lineage_data_prep`, `db_connector.py` (both Bronze and core) | `DBC.columnsV`, `NDW_EBI_DMR_SHARED_VIEWS.PROCESS_CONTROL`/`PROCESS_MASTER`, `NDW_RDM_VIEWS.EBI_DATA_PRODUCTS` |
| 4 | **MySQL `ebi_dev`** | `mysql.connector` via Vault | Bronze parsers | `table_details`, `column_details` (incremental BTEQ raw) |
| 5 | **MySQL `ebi` (DBASS)** | Same connector, different schema | Bronze parsers, view parser | `table_details_bteq/spark`, `column_details_bteq/spark`, `view_star_expand_lineage`, `cross_ref_asset_nm`, `viewstoasset_mapping` |
| 6 | **Aurora MySQL `lineagelens` / `lineagelens_prod`** | `mysql.connector` / SQLAlchemy via `DatabaseConnector` | `Lineage_data_prep*.py`, all `examples/step*` notebooks, `Data_copy_from_dev_to_prod.ipynb` | Final UI-facing tables (§5) |
| 7 | **MinIO / S3** (`dx.dl.comcast.ebidata`, `lineage_martech/prod`) | `ebiutils.Minio` / Spark `s3a://` | `Lineage_data_prep.py` (`extract_minio_columns`), `step3_Final_builder_example_table.ipynb` | Martech Excel files, MinIO/dx_dl table DESCRIBE |
| 8 | **Databricks / QueryFabric (Trino)** | `ebiutils.QueryFabric` | `mlops_data_read 1.ipynb`, `db_connector.py` | `dx_aie.dxdl_ebi_dp2_p_001/003` catalogs (model metadata, EFS gold lineage) |
| 9 | **Neo4j Graph DB** | `neo4j` Python driver (bolt) | [lineage_loader.py](../Scripts_before_main_execution/script_for_load_with_volatile/Neo4J/lineage_loader.py), [lineage_reader.py](../Scripts_before_main_execution/script_for_load_with_volatile/Neo4J/lineage_reader.py) | Graph load of `lineage_ebi_data` (with volatiles) |
| 10 | **Atlas metadata catalog** (`ebi_atlas_dev`) | MySQL connector | [atlas_initial_load.ipynb](../Atlas/atlas_initial_load.ipynb), `is_searchable_load.ipynb` | `assets`, `schema_registry`, `tables_meta`, `ownership_contacts` |
| 11 | **Report SQL files** (custom_sql/, direct_sql/) | Local filesystem read | `Scripts_before_main_execution/Reports_source_load/report_parser.ipynb` | Manually supplied by reporting team |
| 12 | **NRDP Cube CSVs** | Local/CSV read (tab-separated) | `examples/NRDP_CUBE/*.csv`, used in step1-step3 notebooks | External team-provided data |
| 13 | **Kubernetes** (pod orchestration) | `kubectl` via `lineage_data_prep_wrapper.sh` | Bronze layer automation | Downloads scripts via curl into pod, executes 3 Python scripts sequentially |
| 14 | **Airflow (AWS MWAA `dx-ebi-mwaa-prod`)** | DAG `solutions_view_parser_airflow`, `solutions_lineage_ui_data_prep_workflow` | View parser, UI data prep | Manually triggered for views |
| 15 | **SMTP** (`mailrelay.comcast.com:25`) | Email notification | `lineage_data_prep_wrapper.sh` | Sends pod success/failure logs |

---

## 4. Stage-by-Stage Lineage Trace (Source → Consumption)

### Stage 0 — Source
- BTEQ/Spark/View SQL scripts committed to Git (GHE) repos.
- Teradata `DBC.columnsV` holds authoritative column metadata for star-expansion.
- Databricks/QueryFabric holds ML model metadata (`models_ebi_prod_control_model_metadata`) and EFS gold lineage.
- MinIO holds Martech-provided lineage spreadsheets.

### Stage 1 — Ingestion (Bronze Layer, automated)
| Sub-stage | File : Class.Function | Reads | Writes |
|---|---|---|---|
| BTEQ parse | [bteq_ai_parser.py](../Bronze_layer/utilities/bteq_ai_parser.py) : `BteqLineageAiParser.get_lineage()` → `.load_lineage_to_db()` | Git BTEQ `.sql` files, `DBC.columnsV` | `ebi.table_details_bteq`, `ebi.column_details_bteq` (INSERT, incremental) |
| Spark parse | [spark_ai_parser.py](../Bronze_layer/utilities/spark_ai_parser.py) : `LineageAiParser` (bteq/spark mode) | Git `.sql`/`.py` scripts | `ebi.table_details_spark`, `ebi.column_details_spark` (INSERT, incremental) |
| LLM extraction | [open_ai_chat_executor.py](../Bronze_layer/utilities/open_ai_chat_executor.py) : `OpenAIChatExecutor.execute_prompt()` | `bteq_parse_prompt.md` / `spark_parse_prompt.md` + SQL text | Structured JSON `{TargetTable, SourceTables, Columns, Joins}` |
| SQL normalization | [sql_cleaner.py](../Bronze_layer/utilities/sql_cleaner.py) (Bronze copy) : `SqlCleaner.*` | Raw SQL text | Cleaned SQL string (comments/QUALIFY/locking clauses/Teradata DDL noise stripped) |
| Column metadata enrich | [dbc_extractor.py](../Bronze_layer/utilities/dbc_extractor.py) : `DBC_Extractor.get_columns_for_list_of_tables_views()` | `SELECT * FROM DBC.columnsV WHERE DatabaseName\|\|'.'\|\|TableName IN (...)` (chunked 20/tables) | In-memory column cache, used for `SELECT *` star expansion |
| View parse | `view_parser.py` (Airflow, `Bronze_layer/utilities/view_parser_scripts/`) | View DDL from MySQL, DBC/Spark DESCRIBE for `SELECT *` expansion | `ebi.view_star_expand_lineage` (incremental) |
| Asset lookups | Manual insert / `view_to_asset_mapping.ipynb` | `ebi.view_star_expand_lineage` | `ebi.cross_ref_asset_nm` (manual), `ebi.viewstoasset_mapping` (automated) |

Orchestration: `lineage_data_prep_wrapper.sh` fetches a GHE token from a K8s secret → creates pod from `lineage-ui-data-prep-pod.yaml` → pod curls scripts and executes in order.

### Stage 2 — Validation / Cleansing / Pre-processing
File: [Lineage_data_prep.py](../Bronze_layer/pre_processing/Lineage_data_prep.py) : `LineageDataProcessor`
- `process_final_data()` → calls `UIDataPrep.fetch_and_prepare_data()` / `.process_data()` ([ui_data_prep_script.py](../Bronze_layer/pre_processing/ui_data_prep_script.py))
- Removes rows with `_uat`, `_dev`, `_bkp` suffixes (test/non-prod tables).
- Normalizes table names: strips `{ } ( )`, prepends `volatile_db.` for schema-less tables, resolves S3 paths (`s3://…` → `volatile_db.table`).
- Cross-references asset names via `ebi.cross_ref_asset_nm`, falls back to `'ebi'` or `'dx'`.
- `lag_calculation()`: joins `NDW_EBI_DMR_SHARED_VIEWS.PROCESS_CONTROL` + `PROCESS_MASTER`, derives lag_days/frequency (Monthly/Quarterly heuristics).
- Two parallel variants: **skip-volatile** ([Lineage_data_prep.py](../Bronze_layer/pre_processing/Lineage_data_prep.py)) vs **with-volatile** ([Lineage_data_prep_with_volatile.py](../Bronze_layer/pre_processing/Lineage_data_prep_with_volatile.py)) — both run in the same pod.

### Stage 3 — Transformation / Tracing (core/ engine)
- `LineageTracer._trace_lineage()` / `build_hierarchy()` (in `Lineage_data_prep.py`) recursively walks `lineage_map: {(table, column): [(src_table, src_col, transformation), ...]}` to leaf sources, with memoization + visited-set cycle guard.
- Generic reusable engine in `core/`:
  - [lineage_trace_generic.py](../core/lineage_trace_generic.py) : `TraceLineageGeneric.build_lineage_graph()` / `bfs_lineage_dual()` — N-component BFS with 3 cycle-detection modes (root/intermediate/diamond).
  - [lineage_hop.py](../core/lineage_hop.py) : `LineageHop.upstream_compress()` / `downstream_retrace()` — BFS-compresses non-searchable intermediate nodes down to searchable junctions; flags `is_cyclic_reference`.
  - [lineage_merger.py](../core/lineage_merger.py) / [lineage_merge.py](../core/lineage_merge.py) : `LineageMerger`/`MergeConfig` — stitches per-layer DataFrames at shared junction nodes (reverse/bottom-up order for correct level numbering).
  - [lineage_builder.py](../core/lineage_builder.py) : `LineageBuilder` — fluent façade (`add_dataset`, `build_lineage`, `build_and_merge`, `enrich_lineage_with_metadata`, `compute_purpose`).

### Stage 4 — Enrichment
- `LineageBuilder.enrich_lineage_with_metadata()` joins `asset_name`, `git_link`, `type`, `lag` (JSON) from lookup DataFrames (`cross_ref_asset_nm`, `ebi_data_products`, MLOps/model metadata, Martech, Reports).
- `LineageBuilder.compute_purpose()` labels rows `upstream_<level>` / `downstream_<level>` per searchable table (min level).
- Git link normalization regex fixes `raw.githubusercontent`/`refs/heads` URL forms.
- Asset name dedup (`clean_asset_name()`): comma-separated asset lists collapsed, prefers non-Martech values.

### Stage 5 — Storage (Aurora `lineagelens`)
| Notebook | Writes to | Load type |
|---|---|---|
| [step1_Final_builder_example_column.ipynb](../examples/step1_Final_builder_example_column.ipynb) | `lineage_column_minimal_data_tmp` (staging) | atomic swap (finalized in step3) |
| [step2_Final_builder_example_table_ebi.ipynb](../examples/step2_Final_builder_example_table_ebi.ipynb) | `lineage_ebi_level1_minimal_data` | TRUNCATE + INSERT (upstream level=1 + downstream) |
| [step3_Final_builder_example_table.ipynb](../examples/step3_Final_builder_example_table.ipynb) | `lineage_table_minimal_data` (staging), `lineage_ui_level_data`, `ui_is_searchable`, `lineage_ui_asset_level_data`, `chat_bot_table` | TRUNCATE+INSERT / atomic `RENAME TABLE ... _tmp` swap |
| `mlops_data_read 1.ipynb` | `model_metadata`, `mlops_table_details` | TRUNCATE + INSERT |
| `Reports_source_load/report_parser.ipynb` | `reporting_table_details` | TRUNCATE + INSERT |
| `is_searchable_load.ipynb` | `is_searchable` | TRUNCATE + INSERT |
| `EBI_DATA_PRODUCTS_data_copy_for_data_dictionary.ipynb` | `ebi_data_products` (from Teradata `NDW_RDM_VIEWS.EBI_DATA_PRODUCTS`) | CREATE TABLE + INSERT |
| `atlas_initial_load.ipynb` / `is_searchable_load.ipynb` | `ebi_atlas_dev.assets`, `.schema_registry`, `.tables_meta` | INSERT (auto id = MAX(id)+1) |
| `script_for_load_with_volatile/Neo4J/lineage_loader.py` | Neo4j `(:Asset)-(:Table)-(:Column)-[:FEEDS_INTO]->(:Column)` | Batched UNWIND (batch=500) from `lineage_ebi_data` |

### Stage 6 — Promotion to Production
[Data_copy_from_dev_to_prod.ipynb](../examples/Data_copy_from_dev_to_prod.ipynb): copies `ui_is_searchable`, `lineage_column_minimal_data`, `lineage_ui_asset_level_data`, `lineage_ui_level_data`, `ebi_data_products` from `lineagelens` (dev) → `lineagelens_prod`, and `lineage_column_minimal_data` → DBASS `ebi` schema (for DX API). Uses `_tmp` staging + `RENAME TABLE` atomic swaps; datetime columns explicitly reformatted for MySQL compatibility.

### Stage 7 — Consumption
- **Lineage Lens UI**: reads `lineage_ui_level_data` (table graph), `lineage_column_minimal_data` (STTM/column trace), `ui_is_searchable` (search dropdown), `lineage_ui_asset_level_data` (asset graph).
- **DX API**: reads DBASS `ebi.lineage_column_minimal_data`.
- **Atlas catalog UI**: reads `ebi_atlas_dev.assets/tables_meta/schema_registry`.
- **Neo4j** (`lineage_reader.py`): ad-hoc Cypher search/impact-analysis queries for internal tooling.
- **Chatbot** (`chat_bot_table`): upcoming feature, not yet consumed by a documented client.

---

## 5. Column-Level Lineage & Key Table Schemas

From `examples/DDL.sql` and notebook `INSERT`/`CREATE TABLE` statements:

- **`lineage_column_minimal_data`** — finest grain: `searchable_table_name, table_name, dependent_table_name, searchable_column_name, target_column, dependent_column_name, level, asset_name, git_link, type, lag, purpose` (+ indexes on `searchable_table_name/column_name/asset_name/type`).
- **`lineage_ebi_level1_minimal_data`** — table-level, level=1 only (immediate joins/neighbours), used by the "joins" UI icon.
- **`lineage_table_minimal_data`** — full multi-level upstream+downstream table lineage (staging for `lineage_ui_level_data`).
- **`lineage_ui_level_data`** — UI materialized view built via SQL `UNION` of the three tables above with derived flags:
  - Column rows where `searchable_column_name != 'N/A'` → `is_flow='Y'`.
  - Level-1 rows from `lineage_ebi_level1_minimal_data` not already present at column level, excluding `dependent_table_name LIKE 'volatile%'` → `is_flow='N'`.
  - Rows from `lineage_table_minimal_data` where asset in `('MODEL','EFS')` → `is_flow='Y'`.
- **`ebi_data_products`** — 17-column dictionary table (`id, dpg_leader, ebi_domain, sub_domain, data_owner, data_product, iop_priority, iop_incident_launch, record_inserted_ts, record_updated_ts, ...`) sourced from Teradata `NDW_RDM_VIEWS.EBI_DATA_PRODUCTS`.

**Column derivation cleaning**: `deriv(col1|col2,col3)` strings are split on `[|,]` and trimmed (`clean_column_derivations()` in `core/ui_data_prep.py`, and equivalent Spark SQL `transform(split(regexp_replace(...), '[|,]'), x -> trim(x))` in [m02_ingest_from_bronze.ipynb](../main_flows/m02_ingest_from_bronze.ipynb)).

**Pseudo-source system** (business rule, `ui_data_prep_script_phase8.py` / `core/ui_data_prep.py`): literals, system functions (`current_date`, `sysdate`, `unix_timestamp`, ...), and variables that are not real tables are mapped to synthetic sources `sys_internal.const.*`, `sys_internal.sysfunc.<fn>`, `sys_internal.var.<name>` so they don't break the lineage graph.

---

## 6. Business Rules & Transformation Logic (Consolidated)

| Rule | Where enforced | Description |
|---|---|---|
| Volatile table handling | `ui_data_prep_script.py` vs `..._with_volatile.py`, `LineageHop` | Two parallel pipelines: one skips intermediate volatile/staging tables, one preserves them for full-hop graph traversal (Neo4j, `lineage_ebi_data`) |
| Searchable classification | `is_searchable_load.ipynb`, `LineageHop.upstream_compress` | Table is searchable if in NDW/EBI schema or `s3://`/`s3a://` path AND does not match `%stg%/%stage%/%jrnl%/wrk_*` patterns |
| Asset name resolution | `ui_data_prep_script.py`, `sttm_tracer.py` | 3-step fallback: `cross_ref_asset_nm` lookup → `ebi_data_products` lookup → heuristic (`'ebi'` if table contains "ebi", else `'dx'`) |
| Volatile/self-ref exclusion | step1/step3 notebooks | Edges where `source_table_name LIKE 'batch_control\|batch_cntrl\|batch_ctrl\|process_cntrl\|process_control'` filtered; self-referential edges intentionally **kept** for EBI |
| Cyclic reference detection | `TraceLineageGeneric`, `LineageHop` | 3 cases: root cycle (A→B→C→A), intermediate cycle (ancestor revisit), diamond/fan-in (not a cycle) — flagged via `is_cyclic_reference` Y/N |
| Merge ordering | `LineageMerger.merge()` | Reverse/bottom-up merge order (Bronze→Silver→Gold→...→Martech) to prevent intermediate nodes being misclassified as lineage roots |
| Level semantics | Across `core/` | Negative levels = upstream distance from target; positive = downstream distance; `purpose` = `upstream_<n>`/`downstream_<n>` (min level per searchable table) |
| Lag/frequency normalization | `Lineage_data_prep.py: lag_calculation()` | Days between `PROCESS_CONTROL` runs bucketed into "Monthly" (28-31d) / "Quarterly" (89-91d) heuristics |
| Star-column expansion | `bteq_ai_parser.py`, `dbc_extractor.py` | `SELECT *`/`table.*` expanded using cached `DBC.columnsV` (Teradata) or Spark `DESCRIBE TABLE`/`DESCRIBE FORMATTED` (MinIO) |
| Atomic table swap | step2/step3/data-copy notebooks | `CREATE TABLE _tmp LIKE ...` → `INSERT` → `RENAME TABLE live→old, tmp→live` for zero-downtime UI reads |

---

## 7. Schema Evolution Observations

- Multiple **phased/legacy duplicates** exist side-by-side: `Scripts_before_main_execution/Lineage_data_prep_phase8.py` & `ui_data_prep_script_phase8.py` vs. the authoritative `Bronze_layer/pre_processing/` versions — repository history shows evolution through "phase 8", "phase 10+", "phase 22 fix" (self-ref prefix) comments embedded in code, but no formal migration/versioning docs.
- `core/lineage_trace.py` (`TraceLineage`, hardcoded 2-3 key components) is superseded by `core/lineage_trace_generic.py` (`TraceLineageGeneric`, N components) — both still present, risking accidental use of the legacy class.
- `core/lineage_merge.py` (function-based `LineageMerger`) vs `core/lineage_merger.py` (dataclass-based `LineageMerger` + `MergeConfig`) — **same class name, two different implementations**, high risk of import collisions/confusion (`REFACTORING_SUMMARY.md` in repo root suggests an in-progress consolidation).
- `Scripts_before_main_execution/` as a whole is explicitly documented (readme.md) as containing "older local copies ... used for manual/ad-hoc runs before the pod-based automation was set up" — i.e., a deprecated code path that is still present and importable.

---

## 8. Dependency & Processing Sequence Diagram

```mermaid
sequenceDiagram
    participant Git as Git/GHE
    participant Pod as K8s Pod (wrapper.sh)
    participant OAI as Azure OpenAI
    participant TD as Teradata DBC
    participant EBI as MySQL ebi/ebi_dev
    participant Aur as Aurora lineagelens
    participant Core as core/ engine
    participant UI as UI / DX API / Atlas / Neo4j

    Pod->>Git: curl BTEQ/Spark/view scripts
    Pod->>TD: DBC.columnsV (schema lookup)
    Pod->>OAI: prompt(sql/spark code)
    OAI-->>Pod: JSON {TargetTable, SourceTables, Columns}
    Pod->>EBI: INSERT table_details_bteq/spark, column_details_*
    Note over Pod: Airflow DAG (ad hoc) parses views -> view_star_expand_lineage
    Pod->>EBI: process_control/process_master lag query
    Pod->>Aur: INSERT lineage_ebi_data(_skipped_volatile)
    Note over Aur: manual notebooks (step1-3) run afterwards
    Aur->>Core: fetch lineage_ebi_data*, is_searchable, mlops/report/martech data
    Core->>Core: upstream_compress / downstream_retrace / merge_lineages
    Core->>Aur: TRUNCATE+INSERT / atomic swap (lineage_ui_level_data, lineage_column_minimal_data, ...)
    Aur->>UI: serve via lineagelens_prod (after Data_copy_from_dev_to_prod)
    Aur->>UI: DBASS ebi.lineage_column_minimal_data (DX API)
    Aur->>UI: Neo4j load (lineage_loader.py)
```

**Critical manual hand-off point**: everything up to `lineage_ebi_data(_skipped_volatile)` is automated (pod + Airflow). Steps 3 ("MLOps"), 4 ("Reports"), 5 ("is_searchable"), the three `examples/step*` builder notebooks, and prod promotion are **all manually executed Jupyter notebooks** — there is no scheduler/orchestrator (Airflow DAG) wired for this second half of the pipeline based on the repository content.

---

## 9. Assumptions & Lineage Gaps

- **Assumption**: All BTEQ/Spark SQL committed to Git is syntactically parseable after `SqlCleaner` normalization; no formal grammar validation — correctness depends entirely on GPT-4.1 output quality.
- **Gap**: No retry/circuit-breaker around Azure OpenAI calls (`open_ai_chat_executor.py`); a single API failure can abort an entire parse batch (mitigated only by pod-level exit-code + email alert, not per-item resiliency).
- **Gap**: The manual "second half" of the pipeline (steps 2-6 in readme.md) has no CI/scheduling — freshness of `lineage_ui_level_data` depends on someone remembering to re-run 6+ notebooks in the correct order.
- **Gap**: `main_flows/` notebooks (`m01`-`m043`, `unified_data_modelling.ipynb`) appear to be a **parallel/alternate implementation** (Delta Lake based, `create_delta_view`, temp SQL views) that duplicates logic already in `core/` and `Bronze_layer/` — unclear which is authoritative; this is a lineage-of-the-lineage-system ambiguity.
- **Hidden logic**: Self-referential edges are intentionally kept ("needed for EBI") only in some notebooks and only commented inline — not documented as a formal business rule anywhere else, so future maintainers might "fix" it as a bug.
- **Hidden logic**: Deduplication when the same (table, source_table) pair appears in both BTEQ and view lineage silently **prefers the BTEQ version** — no logged conflict resolution.
- **Assumption**: `volatile_db.` prefix is safe to prepend to any schema-less table name; would collide if a real schema is literally named `volatile_db`.
- **Gap**: No data-quality dashboard/metrics; issues (missing lineage, broken star-expansion, LLM hallucination) are only detectable by manually inspecting UI output.

---

## 10. Security Concerns & Risks

### 10.1 Critical
1. **Hardcoded secrets in source code** (do not reproduce values further — rotate immediately):
   - A GitHub personal-access token is embedded directly in [Bronze_layer/utilities/bteq_ai_parser.py](../Bronze_layer/utilities/bteq_ai_parser.py) and [spark_ai_parser.py](../Bronze_layer/utilities/spark_ai_parser.py). This must be revoked and moved to the Kubernetes secret already used by `lineage_data_prep_wrapper.sh` (GHE token is otherwise correctly fetched from `kubectl get secret` there).
   - A Vault AppRole secret is hardcoded in [Bronze_layer/utilities/open_ai_chat_executor.py](../Bronze_layer/utilities/open_ai_chat_executor.py) instead of being read from `config.ini`/environment.
   - `core/utility/f91_common_functions.py` contains hardcoded Vault approle/subject values in plain module-level variables.
   - Notebook cells in `atlas_initial_load.ipynb`, `data_copy_ebi_line.ipynb`, and the Neo4j `lineage_loader.py`/`lineage_reader.py` (`MYSQL_DEFAULTS`, `NEO4J_DEFAULTS`) contain default/hardcoded DB credentials.
   - **Recommendation**: rotate all exposed tokens/passwords immediately, purge from Git history, and migrate to Vault/Kubernetes secrets exclusively.
2. **Prompt injection risk**: `OpenAIChatExecutor.execute_prompt()` uses `prompt.format(**kwargs)` to inject raw SQL/Spark code into the LLM prompt with no escaping/sanitization. Maliciously crafted SQL comments could manipulate the JSON the LLM returns, corrupting downstream lineage records. Recommend structured/function-calling APIs or strict output-schema validation instead of naive string formatting.
3. **SQL construction via string interpolation**: Table names are interpolated into `IN (...)` clauses (`dbc_extractor.py`, `DBC_Extractor.get_columns_for_list_of_tables_views`) and temp file paths are built with f-strings from `process_id` (`bteq_ai_parser.py`). While the immediate values come from internal metadata (lower injection likelihood than user input), there is no parameterization/allow-listing, so if a Git script or config value contains adversarial content it flows unescaped into a query string.

### 10.2 High
- **No least-privilege separation**: the same `DatabaseConnector` classes expose full read/write access to `ebi_dev`, `ebi`, Aurora, and Teradata from a single credential set cached for the process lifetime (`db_connector.py`), increasing blast radius if a script is compromised.
- **TRUNCATE + INSERT without transactional backup**: `model_metadata`, `mlops_table_details`, `reporting_table_details`, `is_searchable`/`ui_is_searchable` are truncated and reloaded with no snapshot/rollback strategy; a partial failure mid-load leaves the UI serving an empty or half-populated table until the next run.
- **Broad exception handling**: most parser/loader methods catch `Exception` broadly and log-and-continue, which can mask systemic failures (e.g., OpenAI quota exhaustion silently producing partial lineage).
- **Regex-heavy SQL cleaning** (`SqlCleaner`) uses nested-quantifier patterns (e.g., `/\*.*?\*/`) that can suffer catastrophic backtracking on adversarial or very large SQL scripts (potential DoS on the parsing pod).

### 10.3 Medium
- Teradata password is fetched once and cached for the connector's lifetime — acceptable for short batch jobs but risky if the connector object is reused in a long-lived service.
- `select_from_mysql` (Spark helper) always reads with `numPartitions=1`, serializing large table reads — a performance bottleneck, not just a QA nit.
- No central log aggregation; pod logs are emailed as gzip attachments over plaintext SMTP (`mailrelay.comcast.com:25`) rather than pushed to a SIEM/log store.
- Case-insensitive lowercasing of all lineage keys (`TraceLineageGeneric._lower_str`) can silently merge two distinct objects that differ only by case in the source systems.

---

## 11. Bottlenecks & Operational Risks

| Bottleneck | Location | Impact |
|---|---|---|
| Manual multi-notebook pipeline | `examples/step1-3`, `mlops_data_read`, `report_parser`, `is_searchable_load`, `Data_copy_from_dev_to_prod` | Requires a human to run 6+ notebooks in the correct order; no idempotency guarantees if run out of order |
| Single-pod sequential execution | `lineage-ui-data-prep-pod.yaml` | All 3 Bronze scripts run serially in one pod; a failure partway wastes prior work and requires a full pod restart |
| O(n²)/exponential-risk BFS | `core/lineage_hop.py`, `core/lineage_trace_generic.py` | Memoization mitigates but does not eliminate blow-up on dense/deeply-cyclic graphs (millions of rows observed: 1.17M upstream rows in step3) |
| Single-threaded MySQL reads | `core/utility/f21_mysql_helper.py: select_from_mysql` | `numPartitions=1` serializes large reads, elongating batch runtime |
| Large in-memory DataFrames | step3 notebook (1.1M+ rows loaded into pandas) | No streaming/chunking; memory pressure risk as lineage volume grows |
| No scheduling for second half of pipeline | Entire `examples/`, `Scripts_before_main_execution/` stage | Staleness risk — `lineage_ui_level_data` can silently lag behind newly parsed Bronze data indefinitely |

---

## 12. Recommendations (Prioritized)

1. **Immediately rotate and remove all hardcoded credentials/tokens** identified in §10.1; replace with Vault/Kubernetes-secret lookups consistently across `Bronze_layer/`, `core/utility/`, `Scripts_before_main_execution/`, and `Atlas/`.
2. **Sanitize/validate LLM prompt inputs and outputs** — enforce a strict JSON schema validator on OpenAI responses before writing to `ebi.*` tables; avoid naive `str.format(**kwargs)` prompt construction.
3. **Automate the manual notebook stages** (steps 2-6) into an Airflow DAG or equivalent scheduler with proper dependency ordering, retries, and alerting, matching the existing automation for Bronze ingestion.
4. **Consolidate duplicate/legacy modules**: resolve the two `LineageMerger` implementations (`core/lineage_merge.py` vs `core/lineage_merger.py`), retire `core/lineage_trace.py` in favor of `TraceLineageGeneric`, and remove or clearly deprecate `Scripts_before_main_execution/` phase-8 duplicates and `main_flows/` if superseded.
5. **Add data-quality gates**: row-count/anomaly checks before each atomic table swap, and reconciliation checks between skip-volatile and with-volatile pipelines.
6. **Improve resiliency**: add retries/circuit breakers for Azure OpenAI and Teradata calls, and transactional/staged loads (already partially implemented via `_tmp` + `RENAME TABLE`) for all truncate-and-load tables, not just the UI-facing ones.
7. **Parallelize large reads** (`select_from_mysql`, Spark DataFrame reads) using partition columns to reduce batch runtime.

---

## 13. File-Level Reference Index

<details>
<summary>Expand for full file-to-purpose mapping used to build this report</summary>

**core/**
- `lineage_builder.py` — `LineageBuilder` façade
- `lineage_trace_generic.py` — `TraceLineageGeneric` (N-component BFS/cycle detection)
- `lineage_trace.py` — `TraceLineage` (legacy 2-3 component tracer)
- `lineage_merge.py` — function-based `LineageMerger`
- `lineage_merger.py` — dataclass-based `LineageMerger` + `MergeConfig`
- `lineage_hop.py` — `LineageHop.upstream_compress/downstream_retrace`
- `sql_cleaner.py` — `SqlCleaner` (Teradata/BTEQ SQL normalization)
- `sttm_tracer.py` — `LineageTracer` (STTM-specific tracer)
- `ui_data_prep.py` — `UIDataPrep` (view parsing via `sqllineage`, derivation cleaning)
- `utility/db_connector.py`, `utility/f11_db_connector.py` — MySQL/Teradata/QueryFabric/S3 connectors
- `utility/f21_mysql_helper.py`, `utility/f31_teradata_helper.py` — Spark read/write helpers
- `utility/f91_common_functions.py` — hashing/rename helpers (contains hardcoded Vault values)
- `utility/joins_explode.py` — lineage dict → DataFrame flattening

**Bronze_layer/**
- `pre_processing/Lineage_data_prep.py`, `Lineage_data_prep_with_volatile.py` — master orchestrators (`LineageDataProcessor`, `LineageTracer`)
- `pre_processing/ui_data_prep_script.py`, `ui_data_prep_script_with_volatile.py`, `nb_ui_data_prep.py` — `UIDataPrep` transform/clean logic
- `pre_processing/lineage_data_prep_wrapper.sh`, `lineage-ui-data-prep-pod.yaml` — K8s orchestration
- `utilities/bteq_ai_parser.py`, `spark_ai_parser.py` — LLM-based lineage extraction
- `utilities/open_ai_chat_executor.py` — Azure OpenAI wrapper
- `utilities/dbc_extractor.py` — Teradata DBC column metadata
- `utilities/sql_cleaner.py`, `db_connector.py` — shared utilities (duplicated in `core/utility` and `Scripts_before_main_execution/`)

**Scripts_before_main_execution/** (legacy/manual)
- `Lineage_data_prep_phase8.py`, `ui_data_prep_script_phase8.py` — earlier-phase duplicates of Bronze logic
- `is_searchable_load.ipynb`, `view_to_asset_mapping.ipynb`, `data_copy_ebi_line.ipynb`, `mlops_data_read 1.ipynb` — manual load notebooks
- `Reports_source_load/report_parser.ipynb` — report SQL lineage parsing
- `script_for_load_with_volatile/` — older with-volatile scripts + `Neo4J/lineage_loader.py` / `lineage_reader.py`

**examples/**
- `step1_Final_builder_example_column.ipynb` — column-level upstream/downstream trace (STTM)
- `step2_Final_builder_example_table_ebi.ipynb` — table-level level-1 trace
- `step3_Final_builder_example_table.ipynb` — full multi-layer merge and UI table build
- `Data_copy_from_dev_to_prod.ipynb`, `data_copy_aurora_to_dbass.ipynb` — prod/DX API promotion
- `EBI_DATA_PRODUCTS_data_copy_for_data_dictionary.ipynb` — Teradata → Aurora dictionary load
- `generic_lineage_usage.ipynb`, `mlops_lineage_example.ipynb`, `lineage_merge_usage.ipynb`, `complete_end_to_end_example.ipynb` — usage/demo notebooks for `core/`
- `DDL.sql` — canonical schema for `lineage_column_minimal_data`, `lineage_ebi_level1_minimal_data`, `lineage_table_minimal_data`, `lineage_ui_level_data`

**main_flows/** (alternate/Delta-Lake based implementation, overlap with `core/` + `Bronze_layer/`)
- `m01_ingest_from_source.ipynb` — Teradata DBC ingestion via generic `ingest_from_source()`
- `m02_ingest_from_bronze.ipynb` — SQL-view based BTEQ/Spark union and normalization
- `m03_ingest_from_silver.ipynb` — placeholder/minimal
- `m041/m042/m043_impact_analysis_*.ipynb` — upstream/downstream/full BFS impact analysis (duplicates `TraceLineage` logic)
- `unified_data_modelling.ipynb` — placeholder

**Atlas/**
- `atlas_initial_load.ipynb` — loads `ebi_atlas_dev.assets/schema_registry/tables_meta` from `lineagelens.ebi_data_products` + `ui_is_searchable`

</details>

---

*This report reflects static code analysis of the repository at the time of generation and does not include runtime/production data validation. Treat all "row count" figures cited from notebook outputs as illustrative snapshots, not guaranteed current volumes.*
