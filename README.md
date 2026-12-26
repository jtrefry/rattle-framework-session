<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-session: Who is signed in, in a cookie nobody can forge. The picture is of Moonshadow, a silver rattlesnake by a lake under the full moon.">
</p>

<h1 align="center">rattle-session</h1>

<p align="center">
  <b>Signed session cookies for <a href="https://github.com/anthropics/rattle">Rattle</a>, and a <code>SignedIn</code> that a route cannot forget.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-session/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-session/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-is-in-it">What is in it</a> · <a href="#what-it-does-for-you">What it does for you</a> · <a href="#use-it-in-your-app">Use it</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

A route that is not `public` must say who is calling, or it does not compile. `SignedIn` is how it says so for people: it reads a signed cookie, and your app decides whose it is.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library is one of the parts that you can add.

## An example

```rust
#![dialect(Rust)]
#![never_panics]

use std::process::ExitCode;
use std::sync::Arc;

use axum::{routes, with, Cookies, HttpError, ServeConfig, State, With};
use session::{Accounts, Sessions, SignedIn};

#[derive(Clone)]
struct App {
    sessions: Arc<Sessions>,
}

/// Who is calling. The app decides, so an account can be closed at once.
impl Accounts for App {
    type Account = String;

    fn signed_in(&self, cookies: &Cookies) -> Result<String, HttpError> {
        self.sessions.read(cookies).ok_or_else(|| HttpError::unauthorized("sign in first"))
    }
}

/// `SignedIn` is a `Caller`, so this route needs no other check.
fn home(SignedIn(me): SignedIn<String>) -> String {
    format!("Welcome back, {me}.\n")
}

/// A real app checks who it is first, such as with a passkey.
fn sign_in(State(app): State<App>) -> With<&'static str> {
    with("signed in\n").cookie(app.sessions.start("guest"))
}

fn sign_out(State(app): State<App>) -> With<&'static str> {
    with("signed out\n").cookie(app.sessions.end())
}

routes! { App {
    GET "/" => home,
    POST "/sign-in" public => sign_in,
    POST "/sign-out" public => sign_out,
} }

fn run() -> Result<(), String> {
    // A real app keeps its key, or every restart signs everybody out.
    let key = axum::random_bytes::<32>().map_err(|error| error.to_string())?;
    let app = App { sessions: Arc::new(Sessions::new(&key)?) };
    axum::run(app, ([127, 0, 0, 1], 8080).into(), ServeConfig::new()).map_err(|error| error.to_string())
}

fn main() -> ExitCode {
    axum::exit(run())
}
```

`GET /` has no `public`, so leaving out `SignedIn` would stop the build. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is in it

| Part | What for |
|---|---|
| `Sessions::new(key)` | Cookies signed with your key, of 32 bytes or more |
| `start`, `end`, `read` | Sign somebody in, sign them out, and find out who it is |
| `cookie_name`, `lifetime` | Another name than `session`, and another end than seven days |
| `SignedIn<Account>` | The caller, as the first argument of a handler |
| `Accounts` | How your app turns a cookie into an account, or refuses |

## What it does for you

- **A cookie cannot be changed.** Its value and its end date are signed, so a changed or old one reads as nobody.
- **Scripts cannot read it.** The cookie is `HttpOnly`, `Secure` and `SameSite=Lax`.
- **There is no table of sessions to keep.** The server stores nothing, so any server with the key can read them.

**What is in the cookie is signed, not hidden.** Put an id in it, and not a secret.

**Signing out deletes the cookie in that browser.** A copy that somebody took before keeps working until its end date. If your app must be able to end it sooner, keep a number for each account, put it in the cookie too, and compare the two in `signed_in`.

## Use it in your app

In an app that [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) started, this is all:

```sh
python3 libs/rattle-framework/scripts/app.py add session
```

In any other, add this to `MODULE.bazel`, and `@rattle_session//:session` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_session")
local_path_override(
    module_name = "rattle_session",
    path = "../rattle-session",
)
```

Rattle has no package registry, so an app names the folder of each library it uses. It needs `rattle-base`, `rattle-http`, `rattle-json`, `rattle-crypto` and `rattle-axum` the same way.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its players stay signed in with the session cookies that move here. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this before you ship

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same goes for this library.
- **What is proved:** memory safety, and that no function here can panic, whatever it is given. The rest is tested, not proved. Rattle's [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) says what its proofs rest on.
- **Running out of memory** still ends the process.
- **No TLS.** Put a proxy such as Caddy in front, since browsers send a `Secure` cookie over `https` only.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It is built on `axum-core`, which is in [rattle-axum](https://github.com/jtrefry/rattle-axum), [rattle-crypto](https://github.com/jtrefry/rattle-crypto) and [rattle-base](https://github.com/jtrefry/rattle-base). [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md), and test with `bazel test //...` on x86-64 Linux.

The snake at the top is Moonshadow. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
