<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-framework-session: Remember who is signed in, with a cookie nobody can forge. The picture is of Moonshadow, a silver rattlesnake by a lake under the full moon.">
</p>

<h1 align="center">rattle-framework-session</h1>

<p align="center">
  <b>Sessions for <a href="https://github.com/anthropics/rattle">Rattle</a> apps: signed cookies that remember who is signed in.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-session/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-session/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#the-design">The design</a> · <a href="#an-example">Example</a> · <a href="#what-is-included">What is included</a> · <a href="#how-do-i-add-this-library-to-my-app">How do I add this library to my app?</a> · <a href="https://github.com/jtrefry/rattle-framework">All libraries</a>
</p>

## The design

When someone signs in, the server sends their browser a cookie that holds a short value, such as an account ID. The cookie is signed with a secret key that only your server has. On each request, this library checks the signature and tells your code who is calling.

The server does not store anything about sessions.

**Building an app?** Start with a framework: [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) for websites, or [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api) for JSON APIs. You can add this library to either one.

## Why it is built this way

A signed cookie cannot be changed or forged without the key, so the server can trust it without looking anything up. There is no table of sessions to maintain or clean up, and any server that has the key can check a cookie.

Checking who is calling should also be impossible to forget. In our frameworks, a route that is not marked `public` must take a signed-in caller as its first argument, or the app does not compile. `SignedIn` is that argument.

## An example

This program signs every visitor in as "guest" and then welcomes them back. A real app would first check who they are, for example with [rattle-framework-passkey](https://github.com/jtrefry/rattle-framework-passkey).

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

`GET /` is not marked `public`, so removing `SignedIn` from its handler would stop the build. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is included

| Name | What it does |
|---|---|
| `Sessions::new(key)` | Creates and checks cookies that are signed with your key. The key must be at least 32 bytes |
| `start`, `end`, `read` | Signs someone in, signs them out, and reads who is signed in |
| `cookie_name`, `lifetime` | Changes the cookie's name (`session` by default) and how long it lasts (seven days by default) |
| `SignedIn<Account>` | The signed-in caller, as the first argument of a handler |
| `Accounts` | The trait your app implements to turn the value in the cookie into an account |

## What you should know

- **Scripts in the browser cannot read the cookie.** It is always set as `HttpOnly`, `Secure` and `SameSite=Lax`.
- **The value in the cookie is signed, but it is not encrypted.** The person who has the cookie can read it. Store an ID in it, never a secret.
- **The signature covers the cookie's name too.** If your app has two kinds of sessions with different cookie names, the value of one is refused in the other, even if both use the same key.
- **Signing out only deletes the cookie from that browser.** If someone copied the cookie earlier, their copy works until it expires. If your app needs to end sessions early, store a number with each account and put the same number in the cookie. Compare the two in `signed_in`, and change the account's number to end its sessions.

## How do I add this library to my app?

You can add this library with the rattle-framework script, or by hand.

### How do I add it with the script?

If you created your app with [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md), the script adds this library and any other libraries that it needs. Run this command in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add session
```

### How do I add it by hand?

If you set up your app by hand, clone this library next to the other libraries. The Bazel module name is `rattle_framework_session`. Add this to `MODULE.bazel`, and add `@rattle_framework_session//:session` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_session")
local_path_override(
    module_name = "rattle_framework_session",
    path = "../rattle-framework-session",
)
```

This library also needs `rattle-framework-base`, `rattle-framework-http`, `rattle-framework-json`, `rattle-framework-crypto`, and `rattle-framework-axum`. [Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) explains how to clone those libraries, and how to get a listed library from the unofficial community registry.

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its players stay signed in with this library's session cookies. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Before you use it in production

- **Rattle is a research preview.** Anthropic says that it has not been security audited and should not be used in production. The same is true of this library.
- **Know what the proof covers.** The compiler proves that this library is memory safe and can never panic. It also proves when a session is accepted: only if the signature was right, the session has not expired, and the value is well formed. And it proves that a key with fewer than 32 bytes is always refused, and that each setting changes only itself. It does not prove the signature check itself, the clock, or how the cookie is found in the request. We use tests for those. [Rattle's threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains what the proofs assume.
- **Running out of memory** still stops the program.

## More

This is one of the small libraries that make up [rattle-framework](https://github.com/jtrefry/rattle-framework). Its documentation explains [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md).

To work on this library, start with [AGENTS.md](AGENTS.md). Run the tests with `bazel test //...` on x86-64 Linux.

The snake at the top is Moonshadow. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
