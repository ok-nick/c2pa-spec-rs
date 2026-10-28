# c2pa-spec-codegen

Binary that regenerates the committed Rust sources in
[`c2pa-spec`](../c2pa-spec) from the CDDL, YAML, and ABNF files in
the C2PA schemas bundle.

Regenerate from the committed schemas:

```sh
cargo run -p c2pa-spec-codegen
```

Fetch the latest schemas bundle first, then regenerate:

```sh
cargo run -p c2pa-spec-codegen -- --download
```

[cddl]: https://github.com/anweiss/cddl
