# tree-sitter-html

[![CI](https://github.com/grammar-grove/tree-sitter-html/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-html/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for HTML, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [tree-sitter/tree-sitter-html](https://github.com/tree-sitter/tree-sitter-html) and detached from its fork
network. Upstream changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the
last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- A comment inside a start tag is an error: HTML has no comments there, and a browser reads `<!--` as the start of an
  attribute name.
- An element whose end tag HTML requires can be an error when the file ends before it, though a browser closes it:
  `<div><span>x` is one, `<div>x` is not.
- Grammars that extend this one include `src/scanner.c`; its header lists what they may override.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
