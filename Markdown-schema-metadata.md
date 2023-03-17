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

## Custom schema configuration

Custom schema configurations are defined using Java [`ServiceLoader`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/ServiceLoader.html). Service type `com.elovirta.dita.markdown.SchemaProvider` has two methods:

* `isSupportedSchema(URI)` — check whether schema URI is supported by this provider.
* `createMarkdownParser(URI)` — create `MarkdownParser` instance for  given schema.

The custom `MarkdownParser` class should extend the default implementation `MarkdownParserImpl`.

### Example

Example customization for `urn:acme:dita:custom.xsd` schema.

`src/main/java/com/acme/AcmeSchemaProvider.java`:
```java
package com.acme;

import com.elovirta.dita.markdown.SchemaProvider;

import com.vladsch.flexmark.ext.abbreviation.AbbreviationExtension;
// …
import com.vladsch.flexmark.ext.anchorlink.AnchorLinkExtension;
import com.vladsch.flexmark.parser.Parser;
import com.vladsch.flexmark.util.data.MutableDataSet;

import java.net.URI;

import static java.util.Arrays.asList;

public class AcmeSchemaProvider implements SchemaProvider {
    private static final URI SCHEMA = URI.create("urn:acme:dita:custom.xsd");

    @Override
    public boolean isSupportedSchema(URI schema) {
        return SCHEMA.equals(schema);
    }

    @Override
    public MarkdownParser createMarkdownParser(URI schema) {
        return new MarkdownParserImpl(new MutableDataSet()
                .set(Parser.EXTENSIONS, asList(
                        AbbreviationExtension.create(),
                        AnchorLinkExtension.create(),
                        AttributesExtension.create(),
                        FootnoteExtension.create(),
                        InsExtension.create(),
                        JekyllTagExtension.create(),
                        SuperscriptExtension.create(),
                        TablesExtension.create(),
                        AutolinkExtension.create(),
                        YamlFrontMatterExtension.create(),
                        DefinitionExtension.create(),
                        StrikethroughSubscriptExtension.create()))
                .set(DefinitionExtension.TILDE_MARKER, false)
                .set(TablesExtension.COLUMN_SPANS, true)
                .set(TablesExtension.APPEND_MISSING_COLUMNS, false)
                .set(TablesExtension.DISCARD_EXTRA_COLUMNS, true)
                .set(TablesExtension.HEADER_SEPARATOR_COLUMN_MATCH, true)
                .set(DitaRenderer.SHORTDESC_PARAGRAPH, true)
                .toImmutable());
    }
}
```

`src/test/resources/META-INF/services/com.elovirta.dita.markdown.SchemaProvider`:
```
com.acme.AcmeSchemaProvider
```

Packaging the code into a plug-in follows [Adding a Java library to the classpath](https://www.dita-ot.org/dev/topics/plugin-javalib.html) documentation.