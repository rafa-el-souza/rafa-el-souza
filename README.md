## Hi, I'm Rafa 👋

Full-stack developer with a strong backend core, from Belo Horizonte, Brazil. I spent 3 years building and maintaining
mission-critical Ruby on Rails + PostgreSQL software for Brazil's public health system (SUS),
used by dozens of municipalities. Before tech I was a pharmacist — I've been on both sides
of the healthcare-software counter. I work on every layer of the product:
database, API, interface, AI and deployment.

**Now:** [Balcão](https://github.com/rafa-el-souza/balcao), an AI attendant for a neighborhood
pharmacy, live at **[balcao.rafasouza.dev.br](https://balcao.rafasouza.dev.br)** and on Telegram.
Talk to it and watch, beside the chat, every model call, tool call, token and cent it took to
answer you. Rails 8.1, PostgreSQL, React, Claude. The pharmacy is fictional; the attendant works.

**Projects**

- [Balcão](https://github.com/rafa-el-souza/balcao) — the attendant above. It looks up stock, reserves products for pickup
and refuses clinical advice, a boundary held by an eval suite run against the real model and re-checked on every reply by a
 second model. Public design doc, decision records and threat model; over 2,000 RSpec examples. Ruby and TypeScript, MIT.
- [Pendulum](https://github.com/rafa-el-souza/pendulum) — a chain pendulum of 1 to 512 masses to [grab and throw in the bro
wser](https://pendulum.rafasouza.dev.br/), built on a physics paper checked equation by equation. TypeScript and hand-writt
en WebGL2, MIT.
- [sandbox-ai](https://github.com/rafa-el-souza/sandbox-ai) — zero-trust sandboxes for AI coding agents: rootless Docker +
gVisor + deny-by-default egress. Python, AGPL-3.0. CI: lint, mypy, pyright, 100% branch coverage.
- [vmlease](https://github.com/rafa-el-souza/vmlease) — throwaway cloud VMs with a declarative SSH probe battery, always to
rn down. Python, MIT. Fully hermetic suite: no provider credentials in CI.
- [vmseed](https://github.com/rafa-el-souza/vmseed) — Fedora Cloud guests on libvirt/KVM: GPG-verified images and cloud-ini
t seeds. Bash, MIT.

**Upstream**

- [rubocop#15451](https://github.com/rubocop/rubocop/pull/15451) — merged: `Style/IfUnlessModifier` now mentions the parent
heses its own autocorrect adds, so a hand-applied fix cannot silently change semantics.
- [rails#59794](https://github.com/rails/rails/pull/59794) — open: adds `config.action_cable.max_message_size`, a per-messa
ge size limit for Action Cable.

I build with AI coding agents inside a process I run: written requirements, tests and CI before merge.

**Stack:** Ruby/Rails · PostgreSQL · React · Node/TypeScript · Python · Bash · Docker · Linux

📫 rafasouza.dev@pm.me · [rafasouza.dev.br](https://rafasouza.dev.br) · [LinkedIn](https://www.linkedin.com/in/rafa-el-souz
a)
