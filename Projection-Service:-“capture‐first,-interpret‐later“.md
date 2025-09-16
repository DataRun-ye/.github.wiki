# Concrete architecture (diagram + components)
**pattern:** “capture-first, interpret-later“.
**Goals:** analytics clarity, domain fidelity, reproducibility, and safe evolution.

```mermaid
flowchart LR
  subgraph CaptureLayer [A: Universal Raw Storage]
    SUB[DataSubmission] --> RAW_REP[repeat_payloads]
  end

  subgraph ProjectionLayer [B: Semantic Projection Service]
    RAW_REP --> ProjectionSvc["Projection Service / Jobs"]
    ProjectionSvc --> ProjCfg["Projection Configs (versioned)"]
    ProjectionSvc -->|writes| EventFact[(event_fact)]
    ProjectionSvc -->|writes| Entity[(entity_table)]
    ProjectionSvc -->|writes| Rel[(relationship_table)]
    ProjectionSvc -->|writes| MV[(materialized_views)]
  end

  CLIENT --> SUB
  METADATA[TemplateVersion & RepeatType snapshots] --> ProjectionSvc
```

Components:

* **Capture Layer (A)**: write-optimized DB with minimal structure: `data_submission` and `repeat_payloads`. No semantics here.
* **Projection Service (B)**: reads raw rows (stream or batch), reads projection metadata/config, runs deterministic mapping, writes to semantically typed tables (events, entities, relationships, aggregates).
* **Projection Config Registry**: declarative JSON rules that map a repeat shape → one or more target tables and specify dedupe/natural-key rules and transformations.
* **Audit & Lineage**: every projected row stores provenance: `source_submission_uid`, `template_version_uid`, `projection_config_version`, `projection_run_id`.
