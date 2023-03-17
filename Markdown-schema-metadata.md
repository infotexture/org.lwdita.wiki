The `MarkdownReader` class supports `$schema` YAML key to define parsing and conversion to DITA.

```markdown
---
$schema: urn:oasis:names:tc:dita:xsd:concept.xsd
---

# Concept title

Shortdesc content.

Body content.
```

The `$schema` value is URI that is mapped to a parser configuration. If the URI specifies e.g. an XML Schema or RELAX NG schema, no validation will take space. The URI is simply an identifier to parser configuration.

The `$schema` key must be the first key in the YAML header.

## Built-in schemas

### DITA topic

* `urn:oasis:names:tc:dita:xsd:topic.xsd`
* `urn:oasis:names:tc:dita:xsd:topic.rng`

### DITA concept

* `urn:oasis:names:tc:dita:xsd:concept.xsd`
* `urn:oasis:names:tc:dita:xsd:concept.rng`

### DITA task

* `urn:oasis:names:tc:dita:xsd:task.xsd`
* `urn:oasis:names:tc:dita:xsd:task.rng`

### DITA reference

* `urn:oasis:names:tc:dita:xsd:reference.xsd`
* `urn:oasis:names:tc:dita:xsd:reference.rng`