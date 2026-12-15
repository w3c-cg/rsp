
# Specifications of the RDF Stream Processing Community Group

This is the repository for the RDF Stream Processing Community Group (RSP CG) specifications.

## Contributing

Please see [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for details.

Please make changes through a [pull request](https://github.com/w3c-cg/rsp/pulls).

Any feedback, suggestions, or questions are welcome – please [open an issue](https://github.com/w3c-cg/rsp/issues/new) for that.

The [RSP CG wiki](https://www.w3.org/community/rsp/wiki/Main_Page) contains more information about the Community Group, its activities, and how to get involved.

## Specifications

Currently, this repository contains the following specifications:

- RDF Messages Primer – [source code](spec/primer.bs), [published version](https://w3c-cg.github.io/rsp/spec/primer)
    - An informative introduction to RDF Messages, with diagrams, examples, use cases, and pointers to RDF Message Stream Profiles.
- RDF Messages – [source code](spec/messages.bs), [published version](https://w3c-cg.github.io/rsp/spec/messages)
    - Extends RDF 1.2 Concepts with the abstract concepts of RDF Messages, RDF Message Streams, RDF Message Logs, and RDF Message Stream Profiles.
- Serializations of RDF Message Logs, each with its own test suite, in [spec/serializations/](spec/serializations/):
    - N-Triples, N-Quads, Turtle, and TriG – [source code](spec/serializations/turtle.bs), [tests](spec/serializations/turtle-tests.bs), [published version](https://w3c-cg.github.io/rsp/spec/serializations/turtle)
    - NDJSON-LD – [source code](spec/serializations/ndjson-ld.bs), [tests](spec/serializations/ndjson-ld-tests.bs), [published version](https://w3c-cg.github.io/rsp/spec/serializations/ndjson-ld)
    - YAML-LD – [source code](spec/serializations/yaml-ld.bs), [published version](https://w3c-cg.github.io/rsp/spec/serializations/yaml-ld)
    - RDF/XML – [source code](spec/serializations/rdf-xml.bs), [tests](spec/serializations/rdf-xml-tests.bs), [published version](https://w3c-cg.github.io/rsp/spec/serializations/rdf-xml)
- RDF Message Stream Profiles, in [spec/profiles/](spec/profiles/):
    - RDF Time Series Sources – [source code](spec/profiles/tss.bs), [vocabulary](spec/profiles/tss.ttl), [published version](https://w3id.org/tss/specification)
- RDF Messages Tests – [source code](spec/messages-tests.bs), [published version](https://w3c-cg.github.io/rsp/spec/messages-tests)
    - General requirements for interoperability tests of parsers and serializers that support RDF Message Logs, with links to the test suites per serialization.

Additionally, there is the [index.bs](index.bs) file that lists the specifications ([published version](https://w3c-cg.github.io/rsp)).

### Editing the specifications

We use [bikeshed](https://speced.github.io/bikeshed/) with [pipx](https://pipx.pypa.io/stable/) to build the specifications. The CI build ([w3c/spec-prod](https://github.com/w3c/spec-prod)) uses Bikeshed 7.x, so pin the same major version locally: newer versions use a different syntax highlighter that does not support all languages used in these specs. To build a spec, run:

```bash
pipx run --spec 'bikeshed==7.*' bikeshed spec spec/<spec-name>.bs
```

Specs in subfolders are built the same way, e.g. `spec/serializations/turtle.bs` or `spec/profiles/tss.bs`.

You can also start bikeshed in watch mode to automatically rebuild the specs on changes, and have it serve the specs on a local web server:

```bash
pipx run --spec 'bikeshed==7.*' bikeshed serve spec/<spec-name>.bs
```

To view, for example, `messages.bs`, open `http://localhost:8000/spec/messages.html` in your web browser.
