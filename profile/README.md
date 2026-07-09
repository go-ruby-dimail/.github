<p align="center">
  <img src="https://raw.githubusercontent.com/go-ruby-dimail/brand/main/social.png" alt="go-ruby-dimail" width="720">
</p>

<p align="center">
  The Ruby face of the <strong>Dimail API</strong> — the pure-Go, Ruby-runtime-independent
  core of the Ruby <code>dimail</code> gem, bound by rbgo as <code>require "dimail"</code>.
</p>

<p align="center">
  <a href="https://go-ruby-dimail.github.io/">Website</a> ·
  <a href="https://go-ruby-dimail.github.io/docs/">Documentation</a> ·
  <a href="https://github.com/go-dimail">Typed Go client (go-dimail)</a>
</p>

---

### Repositories

| Repo | What it is |
| --- | --- |
| [**dimail**](https://github.com/go-ruby-dimail/dimail) | A `Session` over [go-dimail](https://github.com/go-dimail/dimail): `Call("get_domain", …)` reflects to the Go method and returns Ruby Hashes/Arrays. All 91 operations, 100% coverage, 6 arches. |

### Principles

- **Ruby-idiomatic, verifiable.** Snake_case operations, Hash/Array results, a
  `Dimail::APIError` tree; runnable `examples/*.rb` checked against the real API.
- **No Ruby-runtime dependency.** A standalone Go library and the backend an rbgo
  `method_missing` binding drives — a sibling of `go-ruby-regexp` & co.
- **BSD-3-Clause.** Independent client; not affiliated with or endorsed by DINUM.
