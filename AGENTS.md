# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it.
- Follow the [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md).
- Its one job: signed session cookies, and who is signed in. Anything else belongs in another library.
- It may be built on `axum-core`, `rattle-crypto`, and what `axum-core` is built on. Only the example and the tests may use `axum`.
- A cookie is what a stranger sent. Every way to change one needs a test that shows it reads as nobody.
- `README.md` shows `examples/guests.rt`. CI fails if they differ.
- A change is done when `bazel test //...` passes on Linux.
