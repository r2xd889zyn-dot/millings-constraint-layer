/schemas/constraint.taxonomy.v1.1.json{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Constraint Taxonomy v1.1",
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "id": {
      "type": "string",
      "pattern": "^[A-Z]{1,2}-[0-9]+$"
    },
    "class": {
      "enum": [
        "structural",
        "capability",
        "governance",
        "environmental",
        "coordination",
        "meta"
      ]
    },
    "name": { "type": "string" },
    "definition": { "type": "string" },
    "failure_mode": { "type": "string" }
  },
  "required": ["id", "class", "name", "definition", "failure_mode"]
}
