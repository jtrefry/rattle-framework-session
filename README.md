<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-framework-session: Remember who is signed in, with a cookie nobody can forge. The picture is of Moonshadow, a silver rattlesnake by a lake under the full moon.">
</p>

<h1 align="center">rattle-framework-session</h1>

<p align="center">
  <b>This library gives <a href="https://github.com/anthropics/rattle">Rattle</a> apps signed cookies that remember who is signed in.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-session/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-session/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#how-does-a-session-work">How a session works</a> · <a href="#what-does-a-signed-in-route-look-like">Example</a> · <a href="#what-does-this-library-include">What is included</a> · <a href="#how-do-i-add-it-to-an-app">Add it to your app</a> · <a href="https://github.com/jtrefry/rattle-framework">All libraries</a>
</p>

## How does a session work?

When someone signs in, the server sends their browser a cookie. The cookie holds a short value, such as an account ID. The server signs that cookie with a secret key that only the server has. On each later request, this library checks the signature and tells your code who is calling.

The server does not store a session record. The signed cookie is enough for the next request.

If you are building an app, start with a framework. Use [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) for websites, or [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api) for JSON APIs. You can add this library to either one.

## Why is the session kept in a signed cookie?

A signed cookie cannot be changed or forged without the key, so the server can trust it without looking anything up. There is no table of sessions to maintain or clean up. Any server that has the key can check a cookie.

The app should also be unable to forget the sign-in check. In our frameworks, a route that is not marked `public` must take a signed-in caller as its first argument, or the app does not compile. `SignedIn` is that argument.

## What does a signed-in route look like?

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

## What does this library include?

| Name | What it does |
|---|---|
| `Sessions::new(key)` | Creates a session helper that signs and checks cookies with your key. The key must be at least 32 bytes. |
| `start`, `end`, `read` | Signs someone in, signs them out, and reads who is signed in. |
| `cookie_name`, `lifetime` | Changes the cookie name, which is `session` by default, and how long the cookie lasts, which is seven days by default. |
| `SignedIn<Account>` | Gives a handler the signed-in caller as its first argument. |
| `Accounts` | Lets your app turn the value in the cookie into an account. |

## What should I know about the cookie?

Scripts in the browser cannot read the cookie. The library always sets it as `HttpOnly`, `Secure`, and `SameSite=Lax`.

The value in the cookie is signed, but it is not encrypted. The person who has the cookie can read it. Store an ID in it, and never store a secret.

Signing out only deletes the cookie from that browser. If someone copied the cookie earlier, their copy works until it expires. If your app needs to end sessions early, store a number with each account and put the same number in the cookie. Compare the two in `signed_in`, and change the account's number to end its sessions.

## How do I add it to an app?

If you created your app with [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md), run this command in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add session
```

The script also adds any other libraries that this one needs.

If you set up your app by hand, add this to `MODULE.bazel`, and add `@rattle_framework_session//:session` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_session")
local_path_override(
    module_name = "rattle_framework_session",
    path = "../rattle-framework-session",
)
```

Rattle does not have a package registry yet, so your app has to list the folder of every library it uses. Add entries for `rattle-framework-base`, `rattle-framework-http`, `rattle-framework-json`, `rattle-framework-crypto`, and `rattle-framework-axum` in the same way.

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its players stay signed in with this library's session cookies. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## What should I know before I use it in production?

Rattle is a research preview. Anthropic says that it has not been security audited and should not be used in production. The same is true of this library.

The compiler proves that this library is memory safe and can never panic. It also proves when a session is accepted: only if the signature was right, the session has not expired, and the value is well formed. It does not prove the signature check itself, the clock, or how the cookie is found in the request. We use tests for those. [Rattle's threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains what the proofs assume.

Running out of memory still stops the program.

## Where can I read more?

This is one of the small libraries that make up [rattle-framework](https://github.com/jtrefry/rattle-framework). Its documentation explains [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md).

To work on this library, start with [AGENTS.md](AGENTS.md). Run the tests with `bazel test //...` on x86-64 Linux.

The snake at the top is Moonshadow. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and it is not in the game yet.

This project uses the MIT License. See [LICENSE](LICENSE). It is an independent project, and it is not affiliated with Anthropic.
