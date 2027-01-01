# Nicolás García Pasmiño

**Some software can't afford a bad day. That's the kind I like to build.**

An IV admixture center that serves hospitals used to run on Excel. I watched how each person worked, then built their module alone and from scratch. They have used it in production since November 2026, and [this is how it went](https://nicolas-garcia-pasmino.vercel.app/en/casos/cfarma).

I work on backend, cloud and data, and I write down why I build things the way I do, so nobody has to guess later.

[Portfolio](https://nicolas-garcia-pasmino.vercel.app/en) · [LinkedIn](https://www.linkedin.com/in/nicolas-garcia-pasmino) · [nicolas.garcia.pasmino@gmail.com](mailto:nicolas.garcia.pasmino@gmail.com)

<a href="https://github.com/Nicolas-12000/matias"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/hero-matias-dark.png"><img src="assets/hero-matias-light.png" width="100%" alt="M.A.T.I.A.S., a strength training app. Mid-workout and without signal, it already knows your next weight. Java on AWS, around 800 tests, 16 ADRs and a budget of 0 dollars."></picture></a>

I kept forgetting what I lifted last week, in a gym where the signal always fails. So the phone works on its own and syncs later, and the API takes retries without saving a set twice. Syncing a set went from five queries to two, and a test counts them. It turns itself off before it can cost a dollar. **Java 21 and Spring Boot on AWS Lambda and Aurora DSQL.**

[Case study](https://nicolas-garcia-pasmino.vercel.app/en/casos/matias) · [Code](https://github.com/Nicolas-12000/matias) · [Decisions](https://github.com/Nicolas-12000/matias/tree/main/docs/adr) · [Measurements](https://github.com/Nicolas-12000/matias/blob/main/docs/architecture.md)

<a href="https://github.com/Nicolas-12000/PITAYA"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/hero-pitaya-dark.png"><img src="assets/hero-pitaya-light.png" width="100%" alt="PITAYA, which compares three Facebook Ads campaigns to show where the next dollar should go. FastAPI, scikit-learn and CRISP-DM."></picture></a>

Clicks and spend don't tell you which campaign deserves more money. PITAYA compares five models, before launch and while the ads run. In that second case, logistic regression won with a test ROC-AUC of 0.64 against 0.54 for the baseline. I left out the variable that gave the model the answer, even though the score would have looked better. **Python, FastAPI and scikit-learn.** Built by a team of two, where I did the backend and the base of the frontend.

[Open the app](https://pitaya-nine.vercel.app) · [Code](https://github.com/Nicolas-12000/PITAYA) · [Methodology](https://github.com/Nicolas-12000/PITAYA/tree/main/docs/crisp-dm)

### More to read

| Project | Start here |
|---|---|
| **Nítida**, a service history nobody can alter unnoticed | [Threat model](https://github.com/Nicolas-12000/Nitida/blob/main/docs/amenazas.md) and [OWASP map](https://github.com/Nicolas-12000/Nitida/blob/main/docs/owasp-top10.md) |
| **DSCOPS**, a compiler with 10 security rules for infrastructure | [Rules](https://github.com/Jonar519/DSCOPS/blob/main/docs/rules.md) and [app](https://dscops.vercel.app) |
| **PILO**, where AI suggests and server rules decide | [Deployment with OIDC](https://github.com/Nicolas-12000/Pilo/blob/main/.github/workflows/deploy-aws.yml) |
| **RedSalud Andina**, a rural health backend with audited reads | [Audit report](https://github.com/Nicolas-12000/RedSalud-Andina/blob/main/docs/audit/who-read-report.json) |

### Tools

Java, Spring Boot, Python, FastAPI, NestJS, TypeScript and SQL. PostgreSQL, MySQL, pandas and scikit-learn. AWS, Terraform, Docker and GitHub Actions.

### Does this sound like what you need?

If you have a process still living in Excel, or a system that has to hold up on its worst day, [write to me](mailto:nicolas.garcia.pasmino@gmail.com). I work remotely from Pasto, Colombia (UTC-5), in Spanish and English (B2).
