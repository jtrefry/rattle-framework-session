# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it.
- Follow the [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md).
- Its one job: signed session cookies, and who is signed in. Anything else belongs in another library.
- It may be built on `axum-core`, `rattle-framework-crypto`, and what `axum-core` is built on. Only the example and the tests may use `axum`.
- Never trust a cookie before its signature is checked. For every way to change a cookie, there must be a test that shows that it is refused.
- **A key with fewer than 32 bytes is always refused.** The contract of `Sessions::new` says so, and also that any longer key is taken as it is.
- **The tag covers what a value is for, not only the value.** Here that is the cookie's name. A test moves a cookie to another name.
- `README.md` shows `examples/guests.rt`. CI fails if they differ.
- A change is done when `bazel test //...` passes on Linux.
