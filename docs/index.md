# tts_dante

Derivation Assistant for Novel Telemetry Expression: derives analysis products from telemetry.

## Pages

- [Dante](core/dante.md): the core Dante class.
- [Derive](core/derive.md): the derivation engine.
- [EHA derivers](derivers/eha.md): derivers for EHA telemetry.
- [Agent skills](agents/README.md): per-repo instance data for agent skills.

## Building the docs

Built HTML is never committed to a branch. `site/` is gitignored.

```
mkdocs build --strict --site-dir site
```

CI runs the build and then `tts-docs-publish` on every push that changes the docs, which publishes the site to `gh-pages` under the branch's folder.
