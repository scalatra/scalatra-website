---
title: CSRF protection
layout: guides-3
---

<div class="alert alert-info">
  <img src="/images/glyphicons/glyphicons_023_cogwheels.png">This page describes <code>CsrfTokenSupport</code> as of Scalatra 3.3.0.
  Earlier versions create the token, and a session, before every request.
</div>

A cross-site request forgery (CSRF) is a request that another site makes the
user's browser send to your application. The browser adds the user's cookies,
so the request runs with the user's session. `CsrfTokenSupport` rejects such
requests: an unsafe request (POST, PUT, PATCH, DELETE, ...) that carries a
cookie must also carry a secret token that only your pages know.

### Basic usage

Mix in `CsrfTokenSupport` and put the token into every form that sends an
unsafe request:

```scala
class ArticlesServlet extends ScalatraServlet with CsrfTokenSupport {

  get("/articles/new") {
    <form method="post" action="/articles">
      <input type="hidden" name={csrfKey} value={csrfToken} />
      <input type="text" name="title" />
      <input type="submit" />
    </form>
  }

  post("/articles") {
    // only reached with a valid token
  }
}
```

`csrfToken` returns the token stored in the session. The first read creates
the token, and the session if there is none. Requests that never read the
token get no session, so anonymous visitors, crawlers and API clients don't
create sessions on pages without forms.

JavaScript clients send the token in the `X-CSRF-TOKEN` header instead of the
parameter, for example after reading it from a `<meta>` tag that the page
renders with `csrfToken`.

### What is checked

The check runs as a before filter on every request:

- Requests with a safe method (GET, HEAD, OPTIONS) always pass.
- Requests without credentials that a browser sends by itself pass. By
  default that is the `Cookie` header, so API clients that authenticate with
  their own header are not checked.
- All other requests must carry the session's token in the `csrfKey`
  parameter or in the `X-CSRF-TOKEN` header. A request whose session has no
  token (for example after the session expired) matches nothing.

A request that fails the check calls `handleForgery()`, which halts with
status 403. The check itself never creates a session.

### Sign-in

Call `resetCsrfToken()` when a user signs in. The next `csrfToken` creates a
new token, so a token known before the sign-in is not valid after it. Code
that doesn't mix in `CsrfTokenSupport`, for example a sign-in servlet next to
a filter with the check, calls `CsrfTokenSupport.resetToken(request)`.

### Configuration

Override these members to change the defaults:

- `csrfKey`: the name of the session attribute and of the request parameter.
- `csrfHeaderNames`: the request headers that may carry the token. Default:
  `X-CSRF-TOKEN`.
- `csrfCredentialHeaders`: the request headers that make an unsafe request
  subject to the check. Default: `Cookie`. Add `Authorization` if browsers
  send Basic authentication to your application.
- `csrfEagerToken`: `true` creates the token, and a session, before every
  request, as earlier versions did. Default: `false`.
- `handleForgery()`: what happens to a rejected request. Default: halt with
  403.

### Upgrading from earlier versions

- The session attribute exists only after the first read of `csrfToken`. Code
  that reads the attribute directly should call `csrfToken` instead.
- An unsafe request with a cookie but without a token in its session (expired
  session, session created by other code) now gets 403.
- Requests without cookies pass, as before.
- `csrfToken` is public now; it was `protected[scalatra]`.

### XsrfTokenSupport

`XsrfTokenSupport` follows the cookie convention of JavaScript frameworks such
as Angular: it sends the token in the `XSRF-TOKEN` cookie and expects it back
in the `X-XSRF-TOKEN` header. It creates the token, and a session, before
every request. Call `xsrfGuard()` to enable the check.
