# pulp_rust Changelog

[//]: # (You should *NOT* be adding new change log entries to this file, this)
[//]: # (file is managed by towncrier. You *may* edit previous change logs to)
[//]: # (fix problems like typo corrections or such.)
[//]: # (To add a new change log entry, please see the contributing docs.)
[//]: # (WARNING: Don't drop the towncrier directive!)

[//]: # (towncrier release notes start)

## 0.1.0 (2026-12-16) {: #0.1.0 }

#### Features {: #0.1.0-feature }

- Add support for Role Based Access Control in pulp_rust as in other plugins.
  Fixed sync dispatch to use proper `exclusive_resources`/`shared_resources` kwargs.
  [#23](https://github.com/pulp/pulp_rust/issues/23)
- Added per-user Cargo token authentication for Cargo API endpoints (publish, yank, unyank, /me),
  replacing the hardcoded stub token. Tokens are created via the REST API and sent by Cargo
  in the `Authorization` header.
  [#24](https://github.com/pulp/pulp_rust/issues/24)
- A repository can no longer be used for both pull-through caching and uploads at the same time.
  [#28](https://github.com/pulp/pulp_rust/issues/28)
- Cargo tokens can now be restricted to specific distributions and actions.
  [#48](https://github.com/pulp/pulp_rust/issues/48)
- Rust package content is now named RustPackage in the API schema and Python model.
  [#49](https://github.com/pulp/pulp_rust/issues/49)

---

## 0.0.0 (2026-04-15) {: #0.0.0 }

No significant changes.

---
