---
name: research-workflow
description: >-
  Dynamic Python orchestration templates via run_workflow for multi-query scientific
  literature sweeps, batch paper screening/extraction, and parallel red-team audits.
  Use when orchestrating 5+ papers, multi-angle literature queries, or multi-stage pipelines.
---

# Research Dynamic Workflows (`run_workflow`)

Use `run_workflow` instead of manual sequential `invoke_subagent` loops whenever a research task fans out across **many independent queries, ≥ 5 papers, or staged extraction-then-audit pipelines**. Each `agent()` call runs in an isolated context and returns strict JSON matching `schema`, keeping the orchestrator's context clean.

## Decision Rule: `invoke_subagent` vs `run_workflow`
- **Use `invoke_subagent`**: 1–4 concurrent tasks, exploratory discovery, interactive multi-turn refinement (`send_message`), or tasks needing human clarification mid-flight.
- **Use `run_workflow`**: ≥ 5 items (batch paper screening, structured extraction across papers, multi-subtopic literature sweeps, or multi-perspective auditing) with programmatic aggregation.

## Template A: Multi-Query Parallel Search + Independent Audit Gate

```python
phase("Parallel Literature Search")
queries = args["queries"]

hits = await parallel(queries, lambda q: agent(
    f"Search environmental/microbiology literature for subtopic: {q}. "
    f"Use Scientific Literature skills (OpenAlex/PubMed/EuropePMC/bioRxiv) and map-ncbi-taxonomy if species appear. "
    f"Return ONLY verified papers with real DOI/PMID/URL.",
    type_name="lit-searcher",
    role=f"Search: {q[:28]}",
    model="flash",
    schema={
        "type": "array",
        "items": {
            "type": "object",
            "properties": {
                "title": {"type": "string"},
                "year": {"type": "integer"},
                "identifier": {"type": "string"},
                "system_or_species": {"type": "string"},
                "key_finding": {"type": "string"},
                "limitations": {"type": "string"}
            },
            "required": ["title", "identifier", "key_finding"]
        }
    }
))

phase("Independent Citation & Synthesis Audit")
audit = await agent(
    f"Independently verify identifiers and consistency across these retrieved records:\n{hits}",
    type_name="research-auditor",
    role="Audit Search Hits",
    model="inherit",
    schema={
        "type": "object",
        "properties": {
            "verdict": {"type": "string", "enum": ["PASS", "REVISE"]},
            "critical_issues": {"type": "array", "items": {"type": "string"}},
            "verified_count": {"type": "integer"},
            "summary": {"type": "string"}
        },
        "required": ["verdict", "critical_issues", "summary"]
    }
)
log(f"Audit verdict: {audit['verdict']} (verified={audit.get('verified_count', 0)})")
return audit
```

## Template B: Batch Paper Screening / Extraction → Quantitative Synthesis → Audit

```python
phase("Per-Paper Structured Extraction")
papers = args["papers"]  # list of file paths or identifiers

extracted = await parallel(papers, lambda p: agent(
    f"Inspect paper/source {p} using paper-processing or read_file. "
    f"Extract experimental matrix, target contaminant/microbe, n, kinetics/efficiency, and key caveats. "
    f"Never guess missing values; use null or 'not_reported'.",
    type_name="lit-searcher",
    role=f"Extract: {str(p)[-24:]}",
    model="flash_lite",
    schema={
        "type": "object",
        "properties": {
            "source": {"type": "string"},
            "organism_or_matrix": {"type": "string"},
            "sample_size_n": {"type": ["integer", "null"]},
            "primary_metric": {"type": "string"},
            "statistical_test": {"type": "string"},
            "caveats": {"type": "string"}
        },
        "required": ["source", "primary_metric"]
    }
))

phase("Quantitative Synthesis")
synthesis = await agent(
    f"Synthesize extracted records into summary statistics and save CSV/figures in {args['out_dir']}:\n{extracted}",
    type_name="data-analyst",
    role="Meta-Synthesis",
    model="inherit",
    schema={
        "type": "object",
        "properties": {
            "summary_csv": {"type": "string"},
            "figures": {"type": "array", "items": {"type": "string"}},
            "key_findings": {"type": "string"}
        },
        "required": ["summary_csv", "key_findings"]
    }
)

phase("Audit Gate")
audit = await agent(
    f"Audit the extraction consistency and synthesis outputs in {args['out_dir']}.",
    type_name="research-auditor",
    role="Audit Synthesis",
    model="inherit",
    schema={
        "type": "object",
        "properties": {
            "verdict": {"type": "string", "enum": ["PASS", "REVISE"]},
            "issues": {"type": "array", "items": {"type": "string"}}
        },
        "required": ["verdict", "issues"]
    }
)
log(f"Synthesis audit: {audit['verdict']}")
return {"synthesis": synthesis, "audit": audit}
```

## Operational Guardrails
- Always pass compact inputs (`Args` or file paths) rather than embedding huge file contents inside script strings.
- If one item in `parallel()` fails, all siblings cancel—catch expected missing-data cases inside the agent schema (e.g., `["string", "null"]`) rather than letting an agent abort without calling `finish`.
