# millings-constraint-layer
constraint-governance
/constraint-heatmap
  /schemas
    constraint.taxonomy.v1.1.json
    ingestion.event.v1.json
    heatmap.snapshot.v1.json
  /docs
    regulator-briefing.md
    dashboard-spec.md
  /examples
    sample.ingestion.json
    sample.snapshot.json
  LICENSE
  README.md{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Constraint Taxonomy v1.1",
  "type": "object",
  "properties": {
    "id": {"type": "string"},
    "class": {"enum": ["structural","capability","governance","environmental","coordination","meta"]},
    "name": {"type": "string"},
    "definition": {"type": "string"},
    "failure_mode": {"type": "string"}
  },
  "required": ["id","class","name","definition","failure_mode"]
}{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Ingestion Event v1",
  "type": "object",
  "properties": {
    "source_type": {"type": "string"},
    "timestamp": {"type": "string", "format": "date-time"},
    "claims": {"type": "array", "items": {"type": "string"}},
    "constraints_detected": {"type": "object"},
    "authority_gate": {
      "type": "object",
      "properties": {
        "decision_authority_present": {"type": "boolean"},
        "artifact_present": {"type": "boolean"},
        "binding_language_present": {"type": "boolean"}
      },
      "required": ["decision_authority_present","artifact_present","binding_language_present"]
    }
  },
  "required": ["source_type","timestamp","claims","constraints_detected","authority_gate"]
}{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Heat Map Snapshot v1",
  "type": "object",
  "properties": {
    "severity_index": {"type": "number"},
    "constraint_scores": {"type": "object"},
    "execution": {"enum": ["ALLOW","REFUSE"]}
  },
  "required": ["severity_index","constraint_scores","execution"]
}
