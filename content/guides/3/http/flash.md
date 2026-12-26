---
title: Flash
layout: guides-3
---

Flash support, allowing you to store information across requests and expire
it immediately after a redirect, is included within Scalatra by default.

<div class="alert alert-info">
  <span class="badge badge-info"><i class="glyphicon glyphicon-flag"></i></span>
  The
  <a href="https://github.com/scalatra/scalatra-website-examples/tree/master/{{<3-scalatra_short_version>}}/http/scalatra-http-demo">scalatra-http-demo</a>
  has a working example of flash support.
</div>

### Basic usage

Flash entries are not normally available within the current request scope.
The exception is adding new flash entries into `flash.now`.

In order to enable flash support, you'll need to extend your servlet class
with `FlashMapSupport`. You can set the flash like this:

```scala
class FooServlet extends ScalatraServlet with FlashMapSupport {
 post("/articles/create") {
    // creates a session if the request has none
    flash("notice") = "article created succesfully"
    redirect("/home")
  }

  get("/home") {
    ssp("/home", "flash" -> flash)
  }
}
```

and then you can use it in your view, to let the user know what happened.
`home.ssp` might look like this:

```scala
<%@ import val flash:org.scalatra.FlashMap %>
<html>
  <body>
    <p>Here is the flash: <%= flash.get("notice") %></p>
  </body>
</html>
```

### Adding multiple entries

You can add more than one entry to the `FlashMap`, using `+=`:

```scala
flash = ("notice" -> "Hello from your application")
flash += ("error" -> "An error occurred")
flash.now += ("info" -> "redirect to see the error")
```

`flash.now` operates pretty much in the same way as `flash` does, except that
it sets a value for the current request only.  It will be removed before the
next request unless explicitly kept.

### FlashMapSupport and sessions

The flash is stored in the session. Since Scalatra 3.3.0, a request that has
no session gets one only when it writes to the flash, so reading the flash
and `flash.now` create no session (`flash.now` together with `keep()` does).
Earlier versions create a session for every request.

As with any session data, write the flash before the response is committed,
that is before `redirect` or before the body is sent. A request without a
session can't create one after that, and its entry is not kept for the next
request.
