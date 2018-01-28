# Requirements

DITA-OT 2.2 is required. Earlier versions of DITA-OT do not have the
required extension points.

# Install

1.  Run the plug-in installation command:

    ~~~~ {.sh}
    dita -install https://github.com/jelovirt/dita-ot-markdown/releases/download/1.3.0/com.elovirta.dita.markdown_1.3.0.zip
    ~~~~

The `dita` command line tool requires no additional configuration.
Running DITA-OT using Ant requires adding plug-in contributed JAR files
to `CLASSPATH` with e.g. `-lib plugins/com.elovirta.dita.markdown`.
