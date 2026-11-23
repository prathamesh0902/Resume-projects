# Agents Reference: Agents, Functions and Docstrings

## Index

- [`app/agents/Lineage_construction_agents/ambiguity_resolver.py`](#appagentslineage_construction_agentsambiguity_resolverpy)
- [`app/agents/Lineage_construction_agents/deduplicate_final_lineage.py`](#appagentslineage_construction_agentsdeduplicate_final_lineagepy)
- [`app/agents/Lineage_construction_agents/edge_case_post_processor.py`](#appagentslineage_construction_agentsedge_case_post_processorpy)
- [`app/agents/Lineage_construction_agents/incomplete_chunk_column_discovery_agent.py`](#appagentslineage_construction_agentsincomplete_chunk_column_discovery_agentpy)
- [`app/agents/Lineage_construction_agents/incomplete_chunk_table_lineage_agent.py`](#appagentslineage_construction_agentsincomplete_chunk_table_lineage_agentpy)
- [`app/agents/Lineage_construction_agents/relationship_discovery_agent.py`](#appagentslineage_construction_agentsrelationship_discovery_agentpy)
- [`app/agents/Lineage_construction_agents/resolve_select_star.py`](#appagentslineage_construction_agentsresolve_select_starpy)
- [`app/agents/Lineage_construction_agents/sql_extraction_agent.py`](#appagentslineage_construction_agentssql_extraction_agentpy)
- [`app/agents/Lineage_construction_agents/sttm_generator_agent.py`](#appagentslineage_construction_agentssttm_generator_agentpy)
- [`app/agents/Lineage_construction_agents/ultimate_source_resolver.py`](#appagentslineage_construction_agentsultimate_source_resolverpy)
- [`app/agents/Lineage_construction_agents/wide_statement_lineage_agent.py`](#appagentslineage_construction_agentswide_statement_lineage_agentpy)
- [`app/agents/entity_discovery_agents/table_discovery_agent.py`](#appagentsentity_discovery_agentstable_discovery_agentpy)
- [`app/agents/pre_processing_agents/chunking_agent/chunker.py`](#appagentspre_processing_agentschunking_agentchunkerpy)
- [`app/agents/pre_processing_agents/chunking_agent/chunking_agent.py`](#appagentspre_processing_agentschunking_agentchunking_agentpy)
- [`app/agents/pre_processing_agents/chunking_agent/merge_small_chunks.py`](#appagentspre_processing_agentschunking_agentmerge_small_chunkspy)
- [`app/agents/pre_processing_agents/chunking_agent/rechunk_large_chunks.py`](#appagentspre_processing_agentschunking_agentrechunk_large_chunkspy)
- [`app/agents/pre_processing_agents/code_cleaning_agent.py`](#appagentspre_processing_agentscode_cleaning_agentpy)
- [`app/agents/pre_processing_agents/column_propagator.py`](#appagentspre_processing_agentscolumn_propagatorpy)
- [`app/agents/pre_processing_agents/dependency_mapping_agent.py`](#appagentspre_processing_agentsdependency_mapping_agentpy)
- [`app/agents/pre_processing_agents/dialect_detector_agent.py`](#appagentspre_processing_agentsdialect_detector_agentpy)
- [`app/agents/pre_processing_agents/special_instructions_agent.py`](#appagentspre_processing_agentsspecial_instructions_agentpy)
- [`app/agents/validation/agentic_validation_mapping_level_agent.py`](#appagentsvalidationagentic_validation_mapping_level_agentpy)
- [`app/agents/validation/code_grounding_validation.py`](#appagentsvalidationcode_grounding_validationpy)
- [`app/agents/validation/cyclic_pattern_identification.py`](#appagentsvalidationcyclic_pattern_identificationpy)
- [`app/agents/validation/low_confidence_score_validation.py`](#appagentsvalidationlow_confidence_score_validationpy)

_Total: 25 modules, 307 classes/functions, 191 with docstrings, 116 without._

<a id="appagentslineage_construction_agentsambiguity_resolverpy"></a>
## app/agents/Lineage_construction_agents/ambiguity_resolver.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `(module)` | module | - | Detect ambiguous SQL columns, resolve from script DDL, and preserve both views.<br>The edge-case post-processor consumes detection details from lineage/JSON and<br>separate corrected rows for downstream lineage. This module does not write files. |
| `strip_bteq` | function | 33 | Remove BTEQ commands and split SQL without breaking quoted semicolons. |
| `sanitize_sql` | function | 139 | ${VAR}/$VAR -&gt; VAR; drop leading LOCKING clauses; CT/CV shorthand; GLOBAL TEMPORARY. |
| `parse` | function | 156 | Normalize Teradata syntax; leave unsupported statements unassessed. |
| `_bare_name` | function | 179 | Last dot-segment of a table/column reference, unquoted and lowercased. |
| `_table_ref_matches` | function | 196 | Allow bare-name matching, but never equate two different qualified paths. |
| `extract_table_refs` | function | 206 | Normalized target/source names, retaining explicit database qualifiers. |
| `extract_scoped_table_refs` | function | 246 | Extract table references per target statement using existing parser helpers. |
| `resolve_statements_by_refs` | function | 266 | Return every statement with the row's source/target mapping, independent of chunk numbering. |
| `Schema` | class | 292 | table (lower, 'db.table' or 'table') -&gt; set of columns (lower), plus where it came from. |
| `Schema.find` | function | 334 | Stored key for 'db.table' or 'table'; a bare name also matches a unique qualified one. |
| `_paren_items` | function | 390 | First identifier of each comma-separated item in the (...) group opening at text[start]. |
| `_selected_sources` | function | 423 | The FROM/JOIN sources a scope reads from. |
| `_ctas_columns` | function | 435 | Output columns of a CTAS / view body; None when a SELECT * cannot be expanded. |
| `replay_ddl` | function | 503 | Replay CREATE / ALTER / RENAME / DROP in order.<br>Returns, per statement index, the schema as it was just before that<br>statement is analysed against exactly the tables it could see. |
| `Source` | class | 665 | A FROM-clause source: its alias, known columns (None = unknown) and the base tables behind it. |
| `ColumnVerdict` | class | 754 | Detection before resolution; candidate lists remain available for auditing. |
| `_sources_for_node` | function | 763 | Joined sources visible to 'node''s own (innermost) Select scope. |
| `_build_scope_sources` | function | 775 | id(Select node) -&gt; its joined sources, for every nested scope under select_root (all UNION branches included). |
| `_dml_sources` | function | 794 | Flat join sources for UPDATE/MERGE/DELETE; sqlglot builds no Select scope for these. |
| `_referenced_columns` | function | 829 | Walk direct and derived references once, using each column's own scope. |
| `_flag_ambiguity` | function | 846 | Flag unqualified references in scopes with two or more sources. |
| `ResolutionVerdict` | class | 898 | DDL ownership decision, kept separate from original detection flag. |
| `_resolve_ambiguity` | function | 905 | Resolve one positive raw-DDL match, even when other candidates lack DDL. |
| `_expand_select_items` | function | 931 | Flatten select_body.selects, expanding any '*'/'alias.*' into the referenced source's own items. |
| `_flatten_set_operation_branches` | function | 964 | Leaf SELECTs of a (possibly nested) UNION/INTERSECT/EXCEPT, left-to-right. |
| `_target_select_items` | function | 971 | Map each bare target column name to the source-side expression(s) that can produce it.<br>A UNION's output column names come from its first branch, but every branch gets its own<br>candidate expression here (keyed by that branch's own source tables) so a lineage row whose<br>Source_Table only appears in a later branch is judged against the expression that actually<br>produced it, instead of silently reusing the first branch's (possibly unrelated) expression. |
| `_select_branch_exprs` | function | 1016 | Return all matching branch expressions. |
| `_analyze_statement` | function | 1051 | Per bare target column name: the source-side expression(s) (one per UNION branch) that can<br>produce it, plus the join-source lookup needed to judge ambiguity for any specific column<br>referenced within those expressions.<br>Returns None on a parse error, else a (possibly empty) (items, scope_lookup) pair. |
| `_combine_resolutions` | function | 1130 | Resolve only when every assessed statement agrees on the same owner. |
| `_verdict_row` | function | 1145 | Output for one lineage row given the verdict for its own Target_Col (None -&gt; no match -&gt; not ambiguous). |
| `analyze_lineage_ambiguities` | function | 1171 | Return detection details and corrected lineage from one analysis. |
| `_resolve_frame` | function | 1198 | Group rows by raw job and keep detection details separate from corrections. |
| `_analyze_file` | function | 1273 | Assess a job's rows using full SQL statements and time-ordered DDL snapshots. |

**No docstring:** `Statement`, `table_name`, `is_star`, `_collect_table_names`, `Schema.__init__`, `Schema.__len__`, `Schema.key`, `Schema.add`, `Schema.remove`, `Schema.copy`, `Schema.label`, `Source.__init__`, `Source.of`, `_dml_scope_sources`, `_combine_verdicts`

<a id="appagentslineage_construction_agentsdeduplicate_final_lineagepy"></a>
## app/agents/Lineage_construction_agents/deduplicate_final_lineage.py

_No documented functions._

**No docstring:** `ordered_unique`, `clean_job_name`, `parse_confidence`, `first_pass_deduplicate`, `second_pass_merge`, `read_rows`, `clear_constant_table_source`, `deduplicate_file`

<a id="appagentslineage_construction_agentsedge_case_post_processorpy"></a>
## app/agents/Lineage_construction_agents/edge_case_post_processor.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `(module)` | module | - | Refine lineage while keeping raw detection, corrected CSV, and audit JSON separate. |
| `refine_lineage_edge_cases` | function | 24 | Annotate raw rows, refine copies, and persist this run's accumulated output. |
| `resolve_lineage_edge_cases` | function | 113 | Expand supported stars; retain unresolved rows and their diagnostic report. |
| `persist_edge_case_reports` | function | 128 | Write complete corrected lineage; keep ambiguity diagnostics in JSON only. |

**No docstring:** `_prefer_registered_view_names`

<a id="appagentslineage_construction_agentsincomplete_chunk_column_discovery_agentpy"></a>
## app/agents/Lineage_construction_agents/incomplete_chunk_column_discovery_agent.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `_choose_unique_pair_from_skeleton` | function | 18 | If the skeleton implies exactly one source-&gt;target edge, return it (normalized). |
| `_resolve_table_name` | function | 37 | Resolve a normalized table name to the canonical name from the skeleton when possible. |
| `_deterministically_reduce_pending` | function | 70 | Reduce unnecessary pending by filling obvious target/source tables.<br>Strategy:<br>- Determine (target, source) table ONLY from the TABLE LINEAGE skeleton when it implies a single unique edge.<br>- For pending groups with missing target_table, fill it when we can.<br>- If we can also determine a unique source table, upgrade pending columns into complete mappings.<br>This does NOT attempt to infer missing Source_Col/Target_Col beyond what LLM already extracted. |
| `_normalize_pending_groups` | function | 163 | Normalize LLM pending output into a list of {alias, target_table, columns} groups. |
| `_normalize_pending_columns_in_groups` | function | 194 | Convert each group's columns into list[dict] when the LLM returns list rows. |
| `IncompleteChunkColumnDiscoveryAgent` | function | 229 | Pass 2: one LLM call per incomplete-sequence sub-chunk to extract column mappings.<br>Uses the global table skeleton from Pass 1 plus accumulated pending-column state.<br>Returns {"complete_mappings": [....], "pending": [...]}. |
| `IncompleteChunkFinalSweepAgent` | function | 336 | Final sweep: one LLM call to force-resolve still pending after the last chunk.<br>Uses only the table skeleton and code_ref snippets inside each pending column. |

**No docstring:** `_norm_table_name`

<a id="appagentslineage_construction_agentsincomplete_chunk_table_lineage_agentpy"></a>
## app/agents/Lineage_construction_agents/incomplete_chunk_table_lineage_agent.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `_merge_alias_map` | function | 13 | Merge alias→table maps; conflicting aliases accumulate all candidates as a list. |
| `IncompleteChunkTableLineageAgent` | function | 30 | Pass 1: one LLM call per incomplete-sequence sub-chunk to build the table skeleton.<br>Accumulates target_tables, source_tables, table_aliases, and table_relationships<br>across chunks. Returns the updated skeleton after merging this chunk's output. |

**No docstring:** _none_

<a id="appagentslineage_construction_agentsrelationship_discovery_agentpy"></a>
## app/agents/Lineage_construction_agents/relationship_discovery_agent.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `_is_volatile_table` | function | 21 | True when a target table name identifies a Teradata volatile table. |
| `is_target_table` | function | 27 | Return 'Y' when a target table name identifies a Teradata target table, 'N' otherwise. |
| `_strip_line_numbers` | function | 34 | Drop the visible 'NNNN \| ' line-number prefix added by add_line_numbers(). |
| `_strip_appended_context` | function | 39 | Drop the '/* --- APPENDED CONTEXT ... --- */' block added by dependency_mapping_agent. |
| `enrich_with_joins` | function | 56 | Attach parser-discovered sources per target statement, with lineage fallback. |
| `RelationshipDiscoveryAgent._resolve_code_reference` | function | 128 | Replace a 'start-end' Code_Reference line range with the actual source lines it points to. |
| `RelationshipDiscoveryAgent._parse_lineage_csv` | function | 150 | Parse an LLM CSV response into row dicts, tolerating rows that break parsing.<br>The LLM sometimes re-emits the header row mid-response (as if starting a second table) or truncates a row; either case would otherwise cause csv.DictReader/float() to blow up and discard every already-parsed row.<br>Here we skip just the offending row and keep the rest. |

**No docstring:** `_parse_line_ranges`, `RelationshipDiscoveryAgent`, `RelationshipDiscoveryAgent.extract_table_lineage`, `RelationshipDiscoveryAgent.extract_column_lineage`, `RelationshipDiscoveryAgent.relationship_discovery`

<a id="appagentslineage_construction_agentsresolve_select_starpy"></a>
## app/agents/Lineage_construction_agents/resolve_select_star.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `normalize` | function | 22 | Return a normalized string for comparisons. |
| `is_star` | function | 30 | Return True when the value represents '*'/ALL. |
| `parent_job_key` | function | 35 | Remove chunk suffix from a job name. |
| `resolve_table` | function | 44 | Find a table in known_tables.<br>First tries an exact match, then tries a suffix match for qualified names.<br>Examples:<br>CUSTOMER<br>DB.SCHEMA.CUSTOMER<br>A suffix match is only accepted when exactly one table matches. |
| `classify_statement` | function | 83 | Classify only CREATE statements.<br>INSERT, UPDATE, and MERGE are intentionally ignored because<br>they describe column usage, not the complete table schema. |
| `classify_rows` | function | 101 | Determine the statement type for every row.<br>Only CREATE is recognized.<br>If a row has no explicit CREATE statement, it may inherit CREATE<br>from a previous row for the same target table.<br>The inheritance is retained because some input datasets represent<br>one CREATE statement across multiple mapping rows, for example:<br>CREATE -&gt; table -&gt; col1<br>table -&gt; col2<br>table -&gt; col3 |
| `expand_star_row` | function | 146 | Expand one '*' row into individual column mappings. |
| `collect_created_columns` | function | 174 | Collect table/schema information from CREATE statements only.<br>Returns:<br>created_tables: Tables for which CREATE information exists.<br>create_columns: Mapping of table -&gt; columns discovered from CREATE rows. |
| `get_table_columns` | function | 224 | Return the complete known schema for a table.<br>IMPORTANT:<br>Only CREATE-derived columns are considered.<br>If the table was not established by CREATE, return None. |
| `resolve_source_columns` | function | 257 | Resolve Source_Col='*' into actual source columns.<br>CREATE information is mandatory.<br>INSERT / UPDATE / MERGE cannot provide the schema. |
| `filter_target_columns` | function | 303 | Match source columns against the target table.<br>CREATE is the only source of target table schema information.<br>If the target table has no CREATE information, the source columns<br>are retained without target filtering. |
| `resolve_scope` | function | 401 | Resolve all '*' rows within one scope.<br>A scope can be either:<br>- one job<br>- the entire input, when scope='global'<br>SELECT * can only be resolved when the source table has CREATE-derived schema information. |
| `resolve_select_star_rows` | function | 519 | Resolve SELECT * mappings.<br>scope='global':<br>Resolve all rows together.<br>scope='job':<br>Resolve each parent job separately.<br>Rules:<br>1. CREATE is required to establish schema.<br>2. CREATE columns are the authoritative schema.<br>3. INSERT / UPDATE / MERGE are ignored.<br>4. If source table has no CREATE schema, SELECT * remains unresolved. |

**No docstring:** _none_

<a id="appagentslineage_construction_agentssql_extraction_agentpy"></a>
## app/agents/Lineage_construction_agents/sql_extraction_agent.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `_load_sql_executor_names` | function | 32 | Load query-executing method names from the dialect configuration.<br>Example configuration:<br>{<br>"sql_statements":<br>{<br>"executor_names": [<br>"sql",<br>"read_ndw"<br>]<br>}<br>}<br>Falls back to the built-in names if configuration is unavailable. |
| `_strip_sql_prefix_comments` | function | 193 | Remove leading SQL comments so SELECT/WITH detection still works.<br>Supports:<br>-- comment<br>/* comment */ |
| `_is_rewrite_eligible_sql` | function | 228 | Only SELECT/WITH SQL is converted into CREATE TABLE.<br>Other SQL such as INSERT, UPDATE, DELETE, CREATE, DROP, etc. remains untouched. |
| `_is_dynamic_or_unsafe_literal` | function | 241 | Reject literals whose SQL value depends on unsupported runtime computation.<br>Safe examples:<br>SELECT * FROM {table}<br>SELECT * FROM {schema}.{table.name}<br>Unsafe examples:<br>SELECT * FROM %(tables)s |
| `_is_safe_format_suffix` | function | 266 | Permit safe '.format(...)' SQL placeholders.<br>Supports:<br>"SELECT * FROM {table}".format(table)<br>query = "SELECT * FROM {table}".format(table=table)<br>query = f"SELECT * FROM {table}".format(table)<br>Rejects computed expressions. |
| `SqlAssignment` | class | 364 | Static string assignment.<br>Example:<br>query = "SELECT ..."<br>becomes:<br>name = query<br>body = SELECT... |
| `TempViewInfo` | class | 384 | Information about a chained temp-view call.<br>Example:<br>spark.sql(query).createOrReplaceTempView("customer_view") |
| `_extract_literal_assignments` | function | 403 | Return static string assignments in source order. |
| `_resolve_sql_literal` | function | 461 | Return SQL body for a literal argument.<br>Returns empty string for identifiers or unsafe/dynamic values. |
| `_make_create_table` | function | 485 | Generate:<br>CREATE TABLE &lt;name&gt; AS (<br>&lt;SQL&gt;<br>); |
| `_line_span` | function | 506 | Expand (start, end) to cover the complete physical line(s). |
| `_is_standalone_assignment` | function | 523 | Return True when assignment is the only statement on its physical line(s). |
| `_apply_edits` | function | 546 | Apply source edits.<br>Overlapping edits are skipped after the first applicable edit. |
| `_find_temp_view_after` | function | 588 | Look immediately after an executor call for:<br>.createOrReplaceTempView("name")<br>or:<br>.createOrReplaceGlobalTempView("name")<br>Whitespace/newlines between the executor and method are supported. |
| `_preferred_sql_name` | function | 635 | Determine the semantic name for extracted SQL.<br>Precedence:<br>temp-view name<br>assignment target<br>SQL variable<br>query<br>A registered temp-view name wins over the Python assignment target<br>because it's the name every downstream consumer actually references<br>(e.g. 'df = spark.sql(...).createOrReplaceTempView("foo")' then later<br>'spark.sql("... FROM foo ...")') - naming the extracted CREATE VOLATILE<br>TABLE after the Python variable instead would create a table no later<br>query can find.<br>Examples:<br>df = spark.sql(...).createOrReplaceTempView("customer")<br>-&gt; customer<br>spark.sql(...).createOrReplaceTempView("customer")<br>-&gt; customer<br>df = spark.sql(...)<br>-&gt; df<br>query = "SELECT ..."<br>spark.sql(query)<br>-&gt; query<br>spark.sql("SELECT ...")<br>-&gt; query |
| `_rewrite_pyspark_code` | function | 692 | Extract SQL from a single PySpark file.<br>Naming precedence:<br>df = spark.sql(...)<br>-&gt; df<br>df = spark.sql(...).createOrReplaceTempView("foo")<br>-&gt; foo<br>spark.sql(...).createOrReplaceTempView("foo")<br>-&gt; foo<br>query = "..."<br>spark.sql(query)<br>-&gt; query, unless there is a consumer assignment<br>spark.sql("...")<br>-&gt; query<br>Returns:<br>(rewritten_python_code,<br>create_table_statements,<br>) |
| `SqlExtractionAgent` | class | 1054 | Lift embedded PySpark SQL into a combined .sql file before chunking. |
| `SqlExtractionAgent.preprocess` | function | 1059 | Populate preprocessed_dir from raw_dir.<br>PySpark files are rewritten:<br>SQL literal -&gt; CREATE TABLE &lt;semantic name&gt; AS (...)<br>Every other file is copied verbatim.<br>Returns simple counts for logging. |
| `SqlExtractionAgent._reset_dir` | function | 1147 | Empty and recreate the output directory. |
| `SqlExtractionAgent._write_combined_sql` | function | 1174 | Write all extracted CREATE TABLE statements<br>into one SQL file. |

**No docstring:** `_build_sql_exec_assign_pattern`

<a id="appagentslineage_construction_agentssttm_generator_agentpy"></a>
## app/agents/Lineage_construction_agents/sttm_generator_agent.py

_No documented functions._

**No docstring:** `_strip_spurious_namespace_prefix`, `_contains_volatile_db`, `source_to_target_mapping`

<a id="appagentslineage_construction_agentsultimate_source_resolverpy"></a>
## app/agents/Lineage_construction_agents/ultimate_source_resolver.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `(module)` | module | - | Resolve 'true source' and 'true sink' tables in lineage_discovery_results.csv back to their literal origin/destination (e.g. an S3 path) by walking the raw source file's assignment chain, for dialects where a table can be a<br>Python/PySpark variable rather than a physical DB table (spark.read.parquet(path)<br>-&gt; df -&gt; createOrReplaceTempView, and the mirror image: df -&gt; df.write.parquet(path)).<br>Uses ONLY the raw code file + lineage_discovery_results.csv as input (no LLM call, no other pipeline artifacts). Never mutates lineage_discovery_results.csv;<br>writes two separate files alongside it: ultimate_source_paths.csv (resolution summary) and lineage_discovery_results_with_ultimate_sources.csv (the original lineage rows, with any resolved true-source/true-sink table name substituted in place by its literal ultimate path - no extra hop rows are added). |
| `_merge_summary_rows` | function | 172 | Merge summaries, excluding physical paths from Original_Table. |
| `_apply_name_substitutions` | function | 189 | Replace Source_Table/Target_Table values in place wherever a resolved true-source/true-sink name occurs, instead of appending separate hop rows. |
| `_build_table_resolution_map` | function | 209 | Map lineage table names to physical sources reachable upstream.<br>A table with its own resolved physical write target becomes a new physical boundary for downstream hops. Without that stop-point, downstream temp/volatile tables can incorrectly inherit the pre-write upstream source. |
| `_string_literal_text` | function | 281 | Best-effort literal text of a node for static regex matching, covering both plain strings and f-strings (spark.sql(f"""...""") is the common idiom where there's no actual {..} interpolation - a bare f-string parses as ast.JoinedStr, never ast.Constant). Any real interpolation is swapped for a placeholder so FROM/JOIN clauses on either side still match. |
| `_spark_sql_sources` | function | 298 | Resolve sources referenced by spark.sql(...).<br>Handles:<br>df = spark.sql("SELECT * FROM foo")<br>df = spark.sql(f"SELECT * FROM foo")<br>query = "SELECT * FROM foo"<br>df = spark.sql(query)<br>Returns statically identifiable table/view names. |
| `_extract_sql_sources` | function | 358 | Extract statically visible FROM/JOIN sources from SQL.<br>This intentionally stays conservative. It does not attempt to fully parse<br>SQL or evaluate dynamic SQL. |
| `_find_true_sources` | function | 374 | Tables that appear as Source_Table but never as Target_Table. |
| `_find_true_targets` | function | 381 | Tables that appear as Target_Table but never as Source_Table - final<br>sinks with no downstream consumer recorded, the mirror of<br>_find_true_sources. |
| `_job_names_by_table` | function | 389 | All chunk-specific Job_Names that reference a given Source_Table, so<br>the resolution summary can be reported per chunk instead of per whole file. |
| `_job_names_by_target_table` | function | 401 | All chunk-specific Job_Names that reference a given Target_Table - the<br>mirror of _job_names_by_table. |
| `_write_combined_lineage` | function | 414 | Write lineage_discovery_results_with_ultimate_sources.csv - a distinct<br>file from lineage_discovery_results.csv, which this module never touches. |
| `_index_assignments` | function | 423 | Map variable name -&gt; every Assign node targeting it, in source order.<br>ast.walk() is breadth-first, not source order (e.g. it yields a top-level assignment before assignments nested inside an earlier function/if body), so each name's list must be explicitly sorted by line number - callers rely on list order to find the nearest *preceding* assignment. |
| `_find_temp_view_producer` | function | 440 | Find '&lt;expr&gt;.createOrReplaceTempView("view_name")' and return the<br>receiver expression plus the call's line number. |
| `_df_chain_refs` | function | 482 | Names referenced by rhs that are worth following:<br>a Call/Attribute chain (the receiver of a DataFrame-chain method call, or an argument to any call (covers both attribute reads like spark.read.parquet(path) and plain helper functions like read_from_datalake(path)). |
| `_literal_read_arg` | function | 511 | If rhs is a call to a known read method with the source path inlined directly as a string literal (spark.read.parquet("s3a://...")), return that literal. This is the one-step counterpart to the two-step 'path = "..."; df = spark.read.parquet(path)' pattern _df_chain_refs follows by tracing the Name argument back to its own assignment. |
| `_resolve_chain` | function | 529 | Walk backward from start_name until a literal is found, or no further defining assignment exists. start_name is a SQL/catalog-level identifier (temp view or table), so it's checked against createOrReplaceTempView exactly once; every subsequent hop is a plain Python variable, so a variable happening to share the same spelling as the starting temp view name (a common ETL idiom: df -&gt; filtered_df -&gt; view named after df) is NOT a cycle - only _MAX_HOPS bounds runaway/circular assignment chains. |
| `_chain_root_name` | function | 635 | Walk down a Call/Attribute chain (e.g. df.write.mode(...).parquet(...)) to its root receiver. Unlike a read call, a write call is typically preceded by an arbitrary number of chained .mode(...)/.option(...)/. write<br>links, so this descends through all of them rather than checking one hop. |
| `_find_write_call` | function | 645 | Find '&lt;var_name&gt;....&lt;write-method&gt;(path)' (e.g. df.write.mode("overwrite").parquet(path)) and return the path argument expression plus the call's line number. |
| `_norm_path` | function | 664 | Compare-only normalisation: s3a/s3n -&gt; s3, no trailing slash. |
| `_align_sources_with_statement_tables` | function | 673 | Reassign an edge whose source the statement does not read.<br>'joins' holds the tables parsed from the statement that produced the edge.<br>When it names exactly one table and the edge's source is a different<br>table, the source is a mis-attribution (typically an ancestor skipping<br>a persisted hop). Only the table the statement reads is the real source. |
| `_remove_physical_shortcuts` | function | 711 | Keep adjacent physical hops instead of equivalent cross-boundary edges.<br>Match columns and transformations, not just tables: a direct COALESCE input is not redundant with an upstream ANALYTIC -&gt; COALESCE calculation.<br>Work within a parent job so unrelated jobs cannot invalidate each other. |
| `_persisted_write_path` | function | 794 | Physical path this table's data is eventually written to.<br>'name' is often a temp view, which no write call mentions by name, so forward tracing is seeded from every variable that can carry it:<br>- the DataFrame that registered the view,<br>- any DataFrame built by spark.sql(...) reading the view. |
| `_insert_persist_boundaries` | function | 824 | Cut leaked edges across a write/re-read.<br>For an edge P -&gt; C where P is eventually written to X and C's own backward trace is a read of X, rewrite it to X only if no row already targets X for that column. Result: ... -&gt; P -&gt; X and X -&gt; C -&gt; ... are separate hops; P's upstream can no longer reach C's downstream. |
| `_find_temp_view_registration` | function | 942 | Find '&lt;var_name&gt;....createOrReplaceTempView("view_name")' - the no-physical-write counterpart to _find_write_call, so a sink that only ever lands in a temp view (never written to a literal path) can still be resolved to that view name instead of being left unresolved. |
| `_format_call_text` | function | 962 | Best-effort literal text for '"template {0}".format(a, b, ...)' - the .format() counterpart to the f-string handling in _string_literal_text. Each positional arg is resolved to its own literal (tracing one assignment hop back through a Name); anything not statically resolvable (e.g. a function parameter) becomes __DYNAMIC__ so the templated shape is still visible instead of the whole path being dropped. |
| `_literal_text_of` | function | 1001 | Literal string behind expr, resolving one hop back through a Name if the value itself is a variable (e.g. df.write.parquet(path)). |
| `_resolve_forward_chain` | function | 1019 | Walk forward from start_name until it's written to a literal path (df.write...(path)), or no further downstream consumer exists in this file. The mirror image of _resolve_chain: that one walks backward from a sink to where it was read; this walks forward from a sink to where it's ultimately written. |

**No docstring:** `resolve_ultimate_sources`, `_write_summary`, `_is_physical_path`, `_contains_read_call`, `_nearest_prior_assignment`

<a id="appagentslineage_construction_agentswide_statement_lineage_agentpy"></a>
## app/agents/Lineage_construction_agents/wide_statement_lineage_agent.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `_Unsupported` | class | 21 | Statement shape this agent cannot guarantee - fall back to LLM. |
| `_normalize_teradata_parser_syntax` | function | 54 | Rewrite Teradata-only spelling that sqlglot cannot parse reliably. |
| `_depth0_keyword` | function | 87 | Index of the first whole-word occurrence of 'keyword' in 'text' at paren-depth 0, outside quoted strings/comments; -1 if none. Used to find the real clause boundaries without being fooled by nested subqueries. |
| `_reorder_teradata_update_from` | function | 138 | Teradata's native multi-table UPDATE places FROM before SET::<br>'UPDATE target FROM source_list SET col = expr, ... [WHERE ...]'.<br>No sqlglot dialect (including 'teradata' itself) parses that clause order, so rewrite it into the ANSI order that sqlglot parsing already understands:<br>'UPDATE target SET ... FROM source_list [WHERE ...]'. Returns 'sql' unchanged when it isn't the Teradata-native shape (already ANSI-ordered, no FROM at all, or not an UPDATE). |
| `_strip_line_number_prefixes` | function | 174 | Chunk files may carry visible 'NNNN \| code' prefixes; strip them when the majority of lines are numbered so sqlglot sees plain SQL. |
| `_arg` | function | 186 | sqlglot 30.x renamed reserved-word arg keys (from -&gt; from_, with -&gt; with_); accept both spellings so the agent works across versions. |
| `_star_qualifier` | function | 201 | Star-ness of one projection: '' for a bare '*', the table alias for a qualified 'alias.*' (sqlglot parses that as 'Column(this=Star())',<br>NOT as an 'exp.Star' - so a plain 'isinstance(x, exp.Star)'<br>check silently misses it), or None when the projection isn't a star at all. |
| `_source_key` | function | 215 | SQL identifiers are case-insensitive unless explicitly quoted. |
| `_compose_transformation` | function | 257 | Outermost-first chain of the transformations a column passed through.<br>Parts may already be composed chains (the temp-table pass joins a chain<br>onto a chain), so they are flattened to single steps<br>before de-duping -<br>otherwise a step repeats across the join: 'ARITHMETIC &gt; CAST' + 'CAST'. |
| `_Src` | class | 296 | A FROM/JOIN entry: either a real table or a resolvable scope. |
| `_Scope` | class | 305 | A CTE / derived table / MERGE USING subquery.<br>It is an implementation detail of the statement, so it is never a Source_Table or Target_Table. Instead, 'resolve(col)' walks its own projection list to the real table(s) that ultimately feed that column. |
| `_Scope._selects` | function | 323 | Every SELECT branch of this scope (a UNION contributes each side). |
| `_Scope._branches` | function | 341 | [(sources, projections_by_lowered_name, star_projections), ...].<br>Built once per scope: these statements can carry a thousand projections and every consumed column would otherwise rescan the whole list (O(n^2) on exactly the shapes this agent exists for). |
| `_Scope.output_columns` | function | 367 | Explicit projection names of the FIRST branch.<br>A qualified 'alias.*' is expanded in place through that source's own (recursively resolved) column list. Returns [] when a bare '*' is present, or a qualified star's source has no resolvable column list of its own (unknown output - caller falls back accordingly). |
| `_flatten_from_group` | function | 486 | Expand one FROM/JOIN item into its real source node(s).<br>Normally a FROM item is a single Table/Subquery and any further JOINs live on the enclosing SELECT's own 'joins' arg. But a parenthesized join group - e.g. 'FROM ( (SELECT ...) AS a JOIN (SELECT ...) AS b ON ...)' with no alias on the outer parens - is parsed by sqlglot as an unaliased wrapper Subquery whose '.this' is the group's first member,<br>which itself carries the group's 'joins' list directly (NOT the SELECT level). A naive from_.this / select.args['joins'] walk only ever sees that first member and silently drops every other table in the group - this unwraps such groups so every real source is found. |
| `_scope_sources` | function | 514 | alias_or_name -&gt; _Src for this SELECT's FROM/JOIN clause only. A subquery or a CTE reference becomes a '_Src(scope=...)': resolvable, never emitted as a lineage node. |
| `_resolve_column_to_real` | function | 549 | Resolve one column reference. |
| `_proj_contributions` | function | 595 | Real (table, column) contributions of ONE projection expression. |
| `_expr_rows` | function | 634 | Lineage rows for ONE projection/assignment expression. |
| `_star_through_scope` | function | 682 | 'SELECT *' over a scope that stars as well: push the star down to the real tables underneath, so no scope name reaches the output. |
| `_expand_star_projection` | function | 721 | Expand a qualified 'table.*' projection into one column reference per underlying output column of that source, so it can be spliced back into a projection list positionally (alongside explicit columns).<br>When the statically-known column list of that source (a plain physical table, or a nested scope that itself stars unresolvably) has no statically-known column list, the star is NOT expanded - a single literal '*' placeholder is returned instead, so the caller still emits a (less precise) passthrough mapping rather than dropping the whole statement to the LLM. |
| `_expand_select_aliases` | function | 744 | Inline unqualified references to unambiguous aliases in the same SELECT. |
| `_select_into_lineage` | function | 1079 | 'SELECT ... INTO tgt FROM ...' (T-SQL / Postgres) - a CTAS in disguise. Handled so that 'SELECT ... INTO #tmp' produces the hop the temp-table collapse needs. |
| `_identifier_is_temp` | function | 1140 | sqlglot flags a T-SQL '#tmp' / '##tmp' name on the Identifier (and drops the '#' from the name itself). |
| `_temp_table_names` | function | 1149 | (fully-qualified names, bare names) of temp tables in this input.<br>Covers CREATE TEMPORARY / VOLATILE / TRANSIENT TABLE and temp views,<br>'SELECT ... INTO #tmp', and T-SQL '#tmp' / '##tmp' references wherever they appear. |
| `_collapse_temp_nodes` | function | 1200 | Rewrite 'real -&gt; temp' + 'temp -&gt; final' into 'real -&gt; final'. Temp tables live only for the duration of the run, so they are not data assets: the delivered mapping must name the ultimate source. Rows whose target is a temp table are dropped (they are the intermediate hop); rows whose source is a temp table are re-pointed at the real producing table(s), column by column. |
| `extract_sql_lineage` | function | 1315 | Deterministically extract column lineage from INSERT / MERGE / CTAS statements. Returns (records, fallback_sqls): statements that could not be handled, OR whose result still contains an unresolved (UNKNOWN) source table, are returned verbatim so the caller routes ONLY those through the LLM pipeline - which can use broader context (naming conventions, surrounding code) that this syntactic parser cannot. |
| `wideStatementLineageAgent` | function | 1411 | Entry point for the incomplete-chunk resolver (edge cases only).<br>'code' is the REASSEMBLED text of one incomplete sub-chunk sequence (the pieces of a single oversized chunk, joined in order). Visible 'NNNN \| ' line-number prefixes are stripped before parsing. Returns (records, fallback_sqls) - see module docstring. When fallback_sqls is empty, the caller can skip the LLM passes entirely for this sequence; otherwise it runs them ONLY on the fallback statements. |

**No docstring:** `_mask_template_vars`, `_unmask_template_vars`, `_normalize_sqlglot_dialect`, `_unalias`, `_code_ref`, `_classify`, `_compose_code_ref`, `_Src.__init__`, `_Scope.__init__`, `_Scope.defines`, `_Scope.resolve`, `_Scope._resolve`, `_query_lineage`, `_insert_lineage`, `_merge_lineage`, `_update_lineage`, `_create_lineage`, `_is_temp_create`, `_is_temp`

<a id="appagentsentity_discovery_agentstable_discovery_agentpy"></a>
## app/agents/entity_discovery_agents/table_discovery_agent.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `(module)` | module | - | Table discovery agent: discover database tables referenced in a file.<br>Flow:<br>read source/code input (caller uses utils.read_files)-&gt; load prompt template-&gt; build final user prompt<br>-&gt; call llmCall(...)-&gt; clean response<br>-&gt; parse structured output-&gt; return discovered tables |

**No docstring:** `TableDiscoveryAgent`, `TableDiscoveryAgent.tableDiscovery`

<a id="appagentspre_processing_agentschunking_agentchunkerpy"></a>
## app/agents/pre_processing_agents/chunking_agent/chunker.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `ChunkingAgent.detect_block_indentation_based` | function | 6 | Detects the indentation of a block of code based on the provided patterns.<br>Args:<br>lines (list): A list of strings representing lines of code.<br>i (int): The index of the current line to check for indentation.<br>patterns (dict): A dictionary containing regex patterns for block detection.<br>all_block_patterns (list): A list of all block patterns to check against.<br>Returns:<br>Optional[Tuple[int, int]]: A tuple containing the start and end indices of the detected block,<br>or None if no block is detected. |
| `ChunkingAgent.detect_block_non_indentation_based` | function | 65 | Detects a block of code based on the provided patterns without considering indentation.<br>Args:<br>lines (list): A list of strings representing lines of code.<br>i (int): The index of the current line to check for a block.<br>patterns (dict): A dictionary containing regex patterns for block detection.<br>all_block_patterns (list): A list of all block patterns to check against.<br>Returns:<br>Optional[Tuple[int, int]]: A tuple containing the start and end indices of the detected block,<br>or None if no block is detected. |
| `ChunkingAgent.chunk_code` | function | 193 | Chunks the provided code into blocks based on the specified language configuration.<br>Args:<br>code (str): The code to be chunked.<br>language_config (dict): A dictionary containing regex patterns for block detection.<br>Returns:<br>list[dict]: A list of dictionaries, each representing a chunk of code with its type and content. |

**No docstring:** `ChunkingAgent`

<a id="appagentspre_processing_agentschunking_agentchunking_agentpy"></a>
## app/agents/pre_processing_agents/chunking_agent/chunking_agent.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `ChunkingAgentWrapper._load_language_config` | function | 63 | Load the language-specific chunking configuration. |
| `ChunkingAgentWrapper.chunking` | function | 87 | Chunk source code for downstream processing.<br>Processing flow:<br>1. Load language configuration.<br>2. Clean the source code.<br>3. Perform initial logical chunking.<br>4. Rechunk oversized chunks using token count only,<br>while preserving complete lines.<br>5. Merge small chunks where possible.<br>6. Generate chunk labels.<br>7. Save the final chunks. |
| `ChunkingAgentWrapper._generate_chunk_labels` | function | 196 | Generate labels for final chunks.<br>Normal chunks:<br>1<br>2<br>3<br>Split chunks belonging to the same<br>sub_chunk_group:<br>1.1<br>1.2<br>2.1<br>2.2<br>3.1<br>3.2<br>The parent label (e.g. '2') is<br>never created when the group has multiple sub-chunks. |

**No docstring:** `ChunkingAgentWrapper`, `ChunkingAgentWrapper.__init__`, `ChunkingAgentWrapper._config_resource`, `ChunkingAgentWrapper._load_chunk_routing_config`, `ChunkingAgentWrapper._language_config_resource`

<a id="appagentspre_processing_agentschunking_agentmerge_small_chunkspy"></a>
## app/agents/pre_processing_agents/chunking_agent/merge_small_chunks.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `SmallChunkMerger.merge_small_chunks` | function | 12 | Merge small chunks into larger ones based on the max_chunk_size. |

**No docstring:** `SmallChunkMerger`

<a id="appagentspre_processing_agentschunking_agentrechunk_large_chunkspy"></a>
## app/agents/pre_processing_agents/chunking_agent/rechunk_large_chunks.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `RechunkLargeChunks` | class | 10 | Rechunk oversized code chunks using token count only.<br>Rules:<br>1. Never split a line.<br>2. Add complete lines until adding the next line would exceed<br>max_token_length.<br>3. If a single line itself exceeds max_token_length, keep that line intact as its own chunk.<br>4. Preserve absolute source line numbers.<br>5. Preserve the original chunk metadata. |
| `RechunkLargeChunks.group_id` | function | 24 | Return the group ID for a chunk.<br>If the chunk already belongs to a sub-chunk group, reuse it.<br>Otherwise, create a group ID from the original chunk metadata. |
| `RechunkLargeChunks.split_chunk_by_tokens` | function | 36 | Split a chunk using token count while preserving complete lines.<br>The algorithm greedily adds complete lines to the current chunk.<br>A line is added only if the resulting chunk remains within the token limit.<br>A single line larger than max_token_length is kept intact because breaking that line would violate the complete-line requirement. |
| `RechunkLargeChunks.rechunk_large_chunks` | function | 134 | Rechunk all chunks that exceed max_token_length.<br>Chunks that already fit within the token limit are returned unchanged. |
| `RechunkLargeChunks.recursive_rechunk_until_small` | function | 180 | Rechunk oversized chunks until they fit within the token limit.<br>Since the splitting logic already greedily packs complete lines,<br>normally only one pass is required. max_iterations is retained as a safety mechanism in case the splitting behavior is changed in the future. |

**No docstring:** _none_

<a id="appagentspre_processing_agentscode_cleaning_agentpy"></a>
## app/agents/pre_processing_agents/code_cleaning_agent.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `CodeCleaner._strip_python_statement_strings` | function | 11 | Remove only docstrings/bare string statements, keeping assigned or<br>argument strings (e.g. SQL held in 'query = """..."""') intact. |
| `CodeCleaner.non_required_lineage_blocks` | function | 125 | Remove non-required blocks of code based on the language configuration. |
| `CodeCleaner.clean_code` | function | 146 | Clean the code by removing comments and non-required blocks. |

**No docstring:** `CodeCleaner`, `CodeCleaner.compile_patterns`, `CodeCleaner.remove_comments_from_code`

<a id="appagentspre_processing_agentscolumn_propagatorpy"></a>
## app/agents/pre_processing_agents/column_propagator.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `(module)` | module | - | Back-propagate column information through intermediate lineage hops. |
| `_to_record` | function | 29 | Build a record with the same schema as column_lineage.json |
| `propagate_from_records` | function | 56 | Core propagation logic - operates on plain Python lists (no I/O).<br>Args:<br>col_records:<br>column_lineage_rows<br>table_lineage:<br>table_lineage<br>confidence_decay:<br>multiplier applied to confidence score per inferred backward hop<br>Returns:<br>(new_records, skipped_fan_in_count)<br>new_records contains only the newly inferred hops<br>(not the originals). |
| `enrich_and_persist_lineage` | function | 200 | Read |
| `backpropagate_and_update_csv` | function | 274 | Run backward column propagation against an already-written lineage CSV<br>(e.g. lineage_discovery_results_with_ultimate_sources.csv) and<br>table_lineage.json, appending any newly inferred hops back into that same CSV in place so every downstream reader (STTM, etc.) sees them. Returns the newly inferred records (empty list if the inputs are missing or nothing was inferred). |
| `compute_lineage_metrics` | function | 314 | Build run metrics from counts captured before persistence.<br>'terminal_candidates' are produced tables/columns with no observed consumer. They are reported separately because a terminal output is not automatically a defect. Fan-in cases are also reported separately because they are ambiguous, not confirmed missing lineage. |

**No docstring:** `_is_pass_through`

<a id="appagentspre_processing_agentsdependency_mapping_agentpy"></a>
## app/agents/pre_processing_agents/dependency_mapping_agent.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `_get_chunk_info` | function | 50 | Return (base_name, chunk_number). Non-chunk files get chunk_number=0. |
| `_get_sub_chunk_info` | function | 58 | Return (base_name, chunk_number, sub_number).<br>sub_number is set only for sub-chunks (base_chunk_3.1 → sub_number=1).<br>Plain chunks and non-chunk files return sub_number=None. |
| `_load_wide_statement_patterns` | function | 95 | Compile start-line patterns for statement types eligible for wide-lineage routing.<br>Sourced from config.yaml CHUNK_ROUTING.PARSER_ELIGIBLE_LANGUAGE_KEYS (create/insert/merge)<br>combined with the dialect's level_2_config.json start_pattern for<br>each key, so eligibility stays in sync with the chunking agent's own definitions. |
| `_is_wide_statement_start` | function | 148 | Detect whether a chunk's leading content starts an eligible create/insert/merge statement. |
| `_clear_directory` | function | 156 | Delete a directory's contents without removing the directory itself. |
| `_resolve_alias` | function | 177 | Return the table for an alias only when the mapping is unambiguous. |
| `_merge_pending_groups` | function | 187 | Merge pending groups, deduplicating columns by (alias, target_table, source_col, target_col). |
| `_drop_resolved_from_pending` | function | 212 | Remove pending columns that have been resolved.<br>Uses (Target_Table, Target_Col) matching because Source_Table may be discovered later. |
| `_resolve_pending_programmatically` | function | 248 | Resolve pending groups whose alias is now unambiguously known - no LLM call.<br>Returns (newly_resolved_records, still_pending_groups). |
| `DependencyMappingAgent.write_file` | function | 322 | Write content to a file. |
| `DependencyMappingAgent.extract_numbered_lines` | function | 385 | Extract lines from content based on specified line ranges. |
| `DependencyMappingAgent.group_chunks` | function | 436 | Group files in the input directory by their base name (without extension). |
| `DependencyMappingAgent.merge_rechunked_code` | function | 445 | Merge rechunked pieces into one numbered dependency-extraction input.<br>Rechunked files use names such as<br>'job_chunk_2.1' and<br>'job_chunk_2.2'. They are merged in order and exposed as<br>'job_chunk_2' so dependency extraction runs once for the sequence.<br>The original part names are returned for the incomplete-lineage pass. |
| `DependencyMappingAgent.process_chunk_merging` | function | 483 | Merge normal chunked files, re-routing eligible sub-chunk groups to the parser-direct/wide-lineage path. |
| `DependencyMappingAgent.select_last_definition` | function | 763 | Pick a single canonical definition per entity name.<br>Resolution rules (applied in order):<br>1. If an entity is defined in multiple files, prefer the file appearing<br>LATER in 'file_order' (the "last called/processed" file).<br>2. If an entity is defined multiple times within the same file, prefer the occurrence with the highest starting line number (the LAST definition in that file).<br>When 'file_order' is omitted, the iteration order of 'metadata_list'<br>(i.e. the order in which files were processed) is used.<br>Returns:<br>Dict mapping entity name -&gt; {"file", "entity_type", "ranges"}.<br>Entities with no usable name or no defining file are skipped. |
| `DependencyMappingAgent.build_defs_index` | function | 843 | Index defined entities per file.<br>Returns: file -&gt; name -&gt; {"entity_type", "ranges"}.<br>If the same entity is defined multiple times in the SAME file, the occurrence with the highest starting line is kept. |
| `DependencyMappingAgent.resolve_program_call` | function | 926 | Pick the defining file for a program call, scoped to the caller.<br>Priority:<br>1. Among the caller's own file-type calls (e.g. '%include' / import)<br>that occur on or before the program call's line, pick the most recently included file that defines the program. This honours the execution order: the last file the caller pulled in wins.<br>2. If no caller include defines the program, fall back to the global canonical map (the "last defined globally" entry from 'select_last_definition').<br>Returns {"file", "entity_type", "ranges"} or None when unresolved. |
| `DependencyMappingAgent.resolve_dependency_name` | function | 1004 | Try multiple heuristics to resolve a dependency name to a key in file_contents.<br>Returns the matched key from file_contents or None if not found. |
| `DependencyMappingAgent.resolve_incomplete_chunk_sequences` | function | 1177 | Unified hybrid resolution for incomplete chunk sequences (sub-chunks base_chunk_N.M).<br>PASS 1 - table skeleton over the sub-chunk sequence (cheap, table-level only).<br>PASS 2 - stateful column extraction using the skeleton + accumulated pending state.<br>FINAL SWEEP - force-resolves any columns still pending after the last sub-chunk.<br>Returns (metadata_list unchanged, resolved_parents set, all_resolved_lineage_records). |

**No docstring:** `_chunk_sort_key`, `_config_resource`, `_is_mapping_complete`, `_record_key`, `_pending_column_count`, `DependencyMappingAgent`, `DependencyMappingAgent.normalize_entity`, `DependencyMappingAgent.parse_line_ranges`, `DependencyMappingAgent.extract_dependencies`, `DependencyMappingAgent.get_call_ranges`, `DependencyMappingAgent._candidate_symbol_names`, `DependencyMappingAgent.resolve_fallback_definition`, `DependencyMappingAgent.get_all_dependencies`, `DependencyMappingAgent.build_parent_mappings`, `DependencyMappingAgent.plot_dependency_graph`, `DependencyMappingAgent.fullContextEnrichmentPipeline_new`

<a id="appagentspre_processing_agentsdialect_detector_agentpy"></a>
## app/agents/pre_processing_agents/dialect_detector_agent.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `(module)` | module | - | Dialect detector agent: detects SQL/language dialects. |
| `DialectDetectorAgent` | class | 19 | Detects the dialect of a source file from its extension. |

**No docstring:** `DialectDetectorAgent.detect_dialect`

<a id="appagentspre_processing_agentsspecial_instructions_agentpy"></a>
## app/agents/pre_processing_agents/special_instructions_agent.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `(module)` | module | - | Special instructions agent: loads per-dialect special instructions for prompts. |
| `SpecialInstructionsAgent.append_special_instructions` | function | 11 | Load special instructions for a dialect from its instructions JSON file. |

**No docstring:** `SpecialInstructionsAgent`

<a id="appagentsvalidationagentic_validation_mapping_level_agentpy"></a>
## app/agents/validation/agentic_validation_mapping_level_agent.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `MappingLevelValidationAgent` | class | 19 | Validate column-lineage mappings against source code.<br>Groups mappings per job, batches them, sends each batch to the LLM along with only the relevant slice of code, and streams the results to<br>'validated_final_lineage/validations.csv'. In the pipeline it is gated by<br>:meth:'should_run', which inspects the code-grounding and low-confidence<br>reports produced earlier in the run. |
| `MappingLevelValidationAgent.run` | function | 81 | Pipeline entry: gate on upstream reports, then validate the CSV.<br>Called once per file by the orchestrator. Runs validation only when<br>:meth:'should_run' returns True, writing results to<br>validated_final_lineage/validations.csv as in standalone mode. |
| `MappingLevelValidationAgent.should_run` | function | 108 | Gate the agentic validation on upstream validation outputs.<br>Triggers when code grounding is incomplete (table/column grounding rate below 100%) or when the low-confidence layer flagged more lineage rows than its own percentage threshold. Both signals are read from their on-disk reports written earlier in the pipeline. |
| `MappingLevelValidationAgent.validate` | function | 140 | Validate column-lineage mappings against the source code (streaming CSV output).<br>For every mapping in the input CSV the LLM decides whether the mapping is correct<br>('is_mapping_correct') and whether its transformation is correct. Work is split into<br>per-source batches, each sent to the LLM with only the relevant slice of code.<br>Retries with backoff guard against transient LLM failures.<br>Returns a dict with output paths and stats. Full row lists are included only when<br>'return_data=True'. |
| `MappingLevelValidationAgent.load_code_files` | function | 342 | Load source files into the validator code lookup map keyed by file name. |
| `MappingLevelValidationAgent._compact_mapping_payload` | function | 397 | Trim verbose text fields to keep LLM payloads small and stable. |
| `MappingLevelValidationAgent._slice_code_for_batch` | function | 411 | Return only code lines that reference tables/columns in this batch (+/- N lines of context).<br>Falls back to the (truncated) full code if no needles match. This keeps the LLM payload small even when the same job's code is reused across many batches. |
| `MappingLevelValidationAgent._parse_csv_response` | function | 508 | Parse the LLM's CSV response without converting it through JSON. |

**No docstring:** `MappingLevelValidationAgent.__init__`, `MappingLevelValidationAgent._read_csv`, `MappingLevelValidationAgent._normalize_mapping`, `MappingLevelValidationAgent._extract_validations`, `MappingLevelValidationAgent._df_to_json_safe_records`, `MappingLevelValidationAgent._fallback_validations`, `MappingLevelValidationAgent._call_llm_with_retry`, `MappingLevelValidationAgent._process_batch`, `_CsvWriter`, `_CsvWriter.__init__`, `_CsvWriter.write_many`, `_CsvWriter.close`, `run_mapping_validation`, `validate_job_lineage_and_save`, `_load_code_files`

<a id="appagentsvalidationcode_grounding_validationpy"></a>
## app/agents/validation/code_grounding_validation.py

_No documented functions._

**No docstring:** `is_synthetic_table`, `loadCodeFiles`, `extractUniqueItems`, `_normalize_item_for_search`, `searchInCode`, `_lineage_key`, `filter_lineage_csv`, `validateItems`, `EntityExistenceCheck`

<a id="appagentsvalidationcyclic_pattern_identificationpy"></a>
## app/agents/validation/cyclic_pattern_identification.py

| Function / Class | Type | Line | Docstring |
|---|---|---|---|
| `annotate_cycle_flags` | function | 10 | Set "is_self_cycle" (Source_Table == Target_Table on the same row) and<br>"is_cycle" (row's edge participates in a multi-table A -&gt; B -&gt; ... -&gt; A<br>cycle) on every row in place, so lineage CSVs carry both cycle types<br>independently of the JSON-producing detectCycles() pass. |
| `_findAllCycles` | function | 145 | Find all unique cycles in a directed graph using DFS. |

**No docstring:** `detectCycles`, `_buildSummary`

<a id="appagentsvalidationlow_confidence_score_validationpy"></a>
## app/agents/validation/low_confidence_score_validation.py

_No documented functions._

**No docstring:** `LowConfidenceValidation`, `_build_summary`
