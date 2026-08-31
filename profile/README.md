<p align="center">
  <img src="https://monit.rs/icon-512.png" width="96" height="96" alt="monit.rs" />
</p>

<h1 align="center">monit.rs</h1>

<p align="center">
  <strong>Schema-aware API monitoring that catches breaking changes before your users do.</strong>
</p>

<p align="center">
  <a href="https://monit.rs">website</a> ·
  <a href="https://monit.rs/blog">blog</a> ·
  <a href="https://monit.rs/changelog">public-API changelog</a> ·
  <a href="https://monit.rs/tools/openapi-diff">free diff tool</a> ·
  <a href="https://bsky.app/profile/monit.rs">Bluesky</a> ·
  <a href="https://infosec.exchange/@Monitrs">Mastodon</a>
</p>

---

## What we make

**[monit.rs](https://monit.rs)** — the hosted monitor. Point it at your API endpoint and it learns the response schema by example, diffs every subsequent probe against the baseline, and alerts you the moment the contract drifts. Every alert ships with an AI-generated plain-English summary of what changed. 3 endpoints free forever, full feature set, no card required.

**Open-source pieces of monit.rs live here:**

### [openapi-diff-action](https://github.com/Monitrs/openapi-diff-action)

GitHub Action that runs the same schema-aware diff engine as a step in your CI. On every PR that touches your OpenAPI spec, it comments a summary of breaking / non-breaking / info changes and fails the check when a breaking change is introduced (configurable).

```yaml
- uses: Monitrs/openapi-diff-action@v1
  with:
    spec: openapi.yaml
```

**[Available on GitHub Marketplace →](https://github.com/marketplace/actions/monit-rs-openapi-diff)**

---

## What we track publicly

- **[Live changelog of 47 public APIs](https://monit.rs/changelog)** — Stripe, GitHub, Vercel, Cloudflare, Supabase, OpenAI, and 41 more. Updated weekly. RSS available.
- **[Public regressions archive](https://monit.rs/changes)** — real detected schema drift, anonymized before publication.
- **[Blog](https://monit.rs/blog)** — data-driven writing about API stability and drift.

---

## Get in touch

- Website: [monit.rs](https://monit.rs)
- Email: hello@monit.rs
- Support: support@monit.rs
- Bluesky: [@monit.rs](https://bsky.app/profile/monit.rs)
- Mastodon: [@Monitrs@infosec.exchange](https://infosec.exchange/@Monitrs)
- Contact page: [monit.rs/contact](https://monit.rs/contact)

*Operated by Zenofex LLC.*
