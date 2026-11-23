# Modules Overview in 3 Points

## Stage 1 – Pre-processing (`app/agents/pre_processing_agents/`)

### dialect_detector_agent.py
1. `DialectDetectorAgent.detect_dialect(extension)` takes a file extension.
2. It returns the dialect, such as `pyspark` for `.py` or `bteq` for SQL.
3. The orchestrator uses that value to choose the preprocessing path and the prompts.

### special_instructions_agent.py
1. `SpecialInstructionsAgent` loads dialect-specific extra rules.
2. For example, it carries Teradata or PySpark quirks.
3. Those rules are appended to the LLM prompts later in the pipeline.

### code_cleaning_agent.py
1. `CodeCleaner` strips noise from the code, such as comments and extra whitespace.
2. This reduces token usage and confusion for the LLM.
3. It leaves the statements themselves intact for downstream parsing.

### chunking_agent/
1. `chunking_agent.py` (`ChunkingAgentWrapper`) is the entry point. It picks the dialect and splits the code into logical chunks. `chunker.py` (`ChunkingAgent`) does the splitting.
2. `merge_small_chunks.py` (`SmallChunkMerger`) merges chunks that are too small.
3. `rechunk_large_chunks.py` (`RechunkLargeChunks`) splits chunks that exceed token limits. Chunks end up sized for LLM context.

### dependency_mapping_agent.py (the largest, about 1,556 lines)
1. `DependencyMappingAgent.fullContextEnrichmentPipeline_new` works out which chunk depends on which. This covers temp tables, aliases and wide statements.
2. It resolves aliases, pending or unresolved column groups, and "incomplete" chunks. Most of this is deterministic, with the LLM as a fallback.
3. It outputs `resolved_records` and a `normal_chunk_registry`, which are the enriched chunks used by all later stages.

### column_propagator.py
1. It back-propagates column information through intermediate hops, such as pass-through tables.
2. `backpropagate_and_update_csv` creates inferred lineage rows for the skipped hops.
3. `compute_lineage_metrics` reports coverage statistics.

---

## Stage 2 – Entity discovery (`app/agents/entity_discovery_agents/`)

### table_discovery_agent.py
1. `TableDiscoveryAgent` takes each chunk and builds a prompt from the template.
2. It calls the LLM, cleans the response and parses it.
3. It returns the source and target tables found in each chunk.

---

## Stage 3 – Lineage construction (`app/agents/Lineage_construction_agents/`)

### sql_extraction_agent.py (PySpark only, runs before chunking)
1. `SqlExtractionAgent` finds `spark.sql(...)` calls and SQL held in string variables.
2. It rewrites them as SQL statements, including temp views and `CREATE TABLE`.
3. That lets PySpark code go through the same SQL pipeline as BTEQ.

### relationship_discovery_agent.py
1. `RelationshipDiscoveryAgent` takes the chunks and the discovered tables.
2. It uses the LLM to build table-level and column-level lineage with transformations.
3. `enrich_with_joins` adds join context.

### wide_statement_lineage_agent.py
1. It handles very wide statements, such as `SELECT`s with hundreds of columns, using sqlglot instead of the LLM.
2. It walks scopes and expands stars, aliases and CTEs to get the real source column.
3. It builds the transformation expressions and code references for each column.

### incomplete_chunk_table_lineage_agent.py and incomplete_chunk_column_discovery_agent.py
1. They handle chunks where the context is incomplete. Examples are a column used in one chunk but defined in another, or a chunk cut off mid-statement.
2. The table agent merges alias maps. The column agent works out which table each pending column belongs to, using skeleton matching, then a final sweep.
3. `inject_incomplete.py` puts their results back into the main output.

### resolve_select_star.py
1. It detects `SELECT *` rows in the lineage.
2. It looks up the created or known columns of the source table, using DDL and earlier statements.
3. It expands each star row into one row per column.

### ambiguity_resolver.py
1. It flags SQL columns that could belong to more than one table.
2. It replays the script's DDL to build schemas and picks the right owner.
3. It keeps both the raw and corrected views and does not write files.

### edge_case_post_processor.py
1. `refine_lineage_edge_cases` is the wrapper around `ambiguity_resolver.py`.
2. It keeps the raw detection, the corrected CSV and the audit JSON separate.
3. It writes the reports with `persist_edge_case_reports`.

### deduplicate_final_lineage.py
1. It removes duplicate lineage rows in a first pass.
2. A second pass merges near-duplicates, for example by job name and confidence.
3. It also clears the source on constant-table rows.

### ultimate_source_resolver.py (PySpark only)
1. It takes the "true source" and "true sink" tables and resolves them back to a literal path, such as an S3 path. It does this by walking Python assignment chains in the AST (`spark.read.parquet(path) → df` → temp view, and the reverse for writes).
2. It uses no LLM. It reads only the raw file and the lineage CSV, and it caps the walk at 25 hops.
3. It writes `ultimate_source_paths.csv` and a lineage CSV with the resolved names substituted in. It never changes the original lineage file.

### sttm_generator_agent.py
1. `source_to_target_mapping` turns the column lineage into the final source-to-target mapping.
2. It cleans up namespace prefixes and volatile databases. It also uses `table_resolution_map` from the ultimate source resolver.
3. It outputs the mapping CSV, which is the main deliverable for PySpark inputs.

---

## Stage 4 – Validation (`app/agents/validation/`)

### code_grounding_validation.py
1. `EntityExistenceCheck` verifies that each table and column in the lineage actually appears in the code.
2. It skips synthetic tables, and `filter_lineage_csv` drops ungrounded rows.
3. This guards against LLM hallucinations.

### cyclic_pattern_identification.py
1. `detectcycles` finds circular dependencies in the lineage graph.
2. `annotate_cycle_flags` marks the rows involved.
3. It produces a cycle summary report.

### low_confidence_score_validation.py
1. `LowConfidenceValidation` flags lineage rows whose confidence is below a threshold.
2. It builds a summary of these rows.
3. This tells reviewers which rows to check manually.

### agentic_validation_mapping_level_agent.py
1. `MappingLevelValidationAgent` uses an LLM to validate each mapping against the code.
2. `run_mapping_validation` and `validate_job_lineage_and_save` run it per job and write the results to CSV.
3. It is an optional deeper check. The orchestrator does not call it.

---

## Supporting layers

### app/config/__init__.py
1. It loads `config.yaml`, which is the single source of truth for folders and prompt paths.
2. It resolves the runtime root and the input and output directories.
3. `ensure_output_dirs` creates the output folders.

### app/prompts/__init__.py and utils/prompt_loader.py
1. They load prompt templates from the YAML file.
2. `get(key)` and `get_prompt_section` fetch a template.
3. `fill_template` injects variables into it.

### app/llm/llmCall.py
1. It is the single LLM entry point, via Azure OpenAI or a flow gateway. It sends a strict system and user message pair.
2. `set_run_context` and `_save_run_tokens` track tokens per run and per agent.
3. `llm/providers/` is a placeholder for backends.

### app/utils/
1. `read_files.py`, `save_output.py`, `save_discovery_csv.py` and `inject_incomplete.py` handle I/O and CSV writing.
2. `clean_llm_response.py` extracts clean JSON or text from LLM output. `count_tokens.py` counts tokens. `add_line_number_to_code.py` prefixes line numbers so the LLM can cite them.
3. `__init__.py` provides `get_logger`.

---

## Orchestrators (repo root)

1. `main.py` is the entry point. `orchestrator_v4.py` is the latest pipeline, and `orchestrator.py`, `_v2` and `_v3` are earlier versions.
2. The flow is: detect dialect → (PySpark SQL extraction) → chunk → dependency mapping → table discovery → relationship discovery → edge-case refinement and back-propagation → ultimate source and STTM (`.py` only) → validations.
3. `PipelineStage` lets you stop after any stage. `process_file` reads `data_store/input/raw/` and writes `lineage_output.json`.
