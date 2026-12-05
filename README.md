# @brickhouse-tech/json-schema-lts (archived)

> **Archived — use upstream [`json-schema@^0.4.0`](https://www.npmjs.com/package/json-schema), which includes the CVE-2021-3918 fix.**
> This fork is no longer maintained and will not receive further releases.

## Migrating back to upstream

```bash
npm uninstall @brickhouse-tech/json-schema-lts
npm install json-schema@^0.4.0
```

If you used an npm alias (`json-schema@npm:@brickhouse-tech/json-schema-lts`), replace it with `json-schema@^0.4.0`. The API is the same.

## Why this fork is archived

Earlier versions of this README said upstream was abandoned with no release since 2014 and that the CVE fix was never published. Both claims were wrong:

- Upstream `json-schema` published 0.3.0 (January 2021) and 0.4.0 (November 2021).
- [CVE-2021-3918](https://github.com/advisories/GHSA-896r-f27r-55mw) (prototype pollution, affects `< 0.4.0`) was fixed upstream in commit [`22f1461`](https://github.com/kriszyp/json-schema/commit/22f146111f541d9737e832823699ad3528ca7741) and published in `json-schema@0.4.0`.

This fork's `lib/` matches upstream 0.4.0. The only code difference is one unreleased upstream commit that uses `Object.prototype.hasOwnProperty.call`, so `validate()` no longer throws on instances with an own `hasOwnProperty` key or a null prototype. That is a robustness fix, not a security fix. The fork adds no security fixes beyond upstream 0.4.0.

## License

AFL-2.1 OR BSD-3-Clause (same as upstream). Original code by Kris Zyp.
