# Christian Hernández Escamilla

I lead teams and still write code. I build systems that move money and don't lose any of it when something breaks. Technical
lead in payments, cloud and DevOps, based in Mexico City (UTC−6).

**[My site](https://christianhernandez.vercel.app/en) opens with a cash machine: cut its power halfway through a withdrawal.**
It takes ten seconds. Then come the problems I can take off your hands, a sample of the report I would give you, and more
things to try to break in your browser.

From July 2024 to October 2026 I was a consultant at a leading Latin American airline. I designed the AWS architecture of
its seven financial systems, took them to production and, from April 2026, led four developers. That code is private.
Everything here is my own and runs on made-up data.

| | What it shows | Built with |
|---|---|---|
| **[Courier](https://github.com/christianescamilla15-cell/acuse/blob/main/README.en.md)** | A bank saying yes doesn't mean it has the payment. A lab breaks the service eight ways while payments come in, and every ledger still agrees to the cent. What it would need from AWS is there too, with its cost | Kubernetes, Terraform, Helm, PostgreSQL, Prometheus, Python |
| **[Till](https://github.com/christianescamilla15-cell/till/blob/main/README.en.md)** | A cash machine that never charges without paying out, whenever the power fails | Python, FastAPI, ISO 8583 |
| **[Keyhole](https://github.com/christianescamilla15-cell/keyhole)** | If a key to the personal data is stolen, you already know how many people you lose | TypeScript, PostgreSQL, Kubernetes |
| **[Firebreak](https://github.com/christianescamilla15-cell/firebreak)** | Switching off a stolen AWS key isn't enough: it notices the theft and cuts everything that key opened. Twelve attacks, and what each one still gets away with | Python, AWS CDK, Sigma |
| **[Loom](https://github.com/christianescamilla15-cell/loom)** | A process with AI steps can crash at any point without paying twice. Killed at 3,029 combinations of moments; when it can't know whether it paid, it asks a person | Python, PostgreSQL |
| **[Decant](https://github.com/christianescamilla15-cell/decant/blob/main/README.en.md)** | How to retire an old system: the new one has to give the same numbers first. 13.7 million cells compared, none different beyond the documented corrections. Stage 2 of 4 | .NET, SQL Server, PostgreSQL |
| **[Tollgate](https://github.com/christianescamilla15-cell/agentguard)** | An AI agent can be wrong without emptying the till: eight rules, and nothing it writes changes them | Python, no dependencies |
| **[Switchboard](https://github.com/christianescamilla15-cell/callforge)** | Measure the search before you trust the answer: a support assistant whose RAG evaluation can block a change | Python, Whisper, LangGraph |
| **[Perito](https://github.com/christianescamilla15-cell/perito/blob/main/README.en.md)** | The assistant proposes, the rules decide and a person signs. It finds the right clause in 98% of 43 claims told in everyday words; word search alone, in 33% | .NET, Semantic Kernel |

Each of them runs its tests, CodeQL, Semgrep, Trivy and Gitleaks on every change. Most of the documentation is in Spanish.

[Site](https://christianhernandez.vercel.app/en) · [Sitio en español](https://christianhernandez.vercel.app) ·
[Profile and résumé](https://christianhernandez.vercel.app/en/profile) ·
[LinkedIn](https://www.linkedin.com/in/christian-hernandez-830952273) · christianescamilla15@gmail.com
