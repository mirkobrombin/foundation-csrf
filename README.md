# csrf

Keeps other sites from sending requests in the name of the people who use a Foundation server.

- `IsFromHere` tells from the headers `Sec-Fetch-Site` and `Origin` whether a request comes from the same
  origin. `IsTrusted` takes some other origins too.
- `Token` makes a token for the forms of a session, and `IsValid` checks it. Nothing has to be stored: the
  token is signed with the keys of [seal](https://github.com/mirkobrombin/foundation-seal).

Browsers since 2023 send the headers, so the first check is enough for them. Tokens protect older ones and
links in mails. Requests with `GET`, `HEAD` and `OPTIONS` pass, so they must never change anything.

## Use

```
dependency csrf ^0.1.0 registry foundation
```

```foundation
import csrf
import std.text

fn mayChange(method String, host String, origin String, site String) bool {
    csrf.IsFromHere(csrf.Request {
        Method = text.Copy(method)
        Host = text.Copy(host)
        Origin = text.Copy(origin)
        Site = text.Copy(site)
    })
}
```

## License

MIT OR Apache-2.0.
