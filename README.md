# Nicolás Alejandro García Pasmiño

**Some software can't afford a bad day. That's the kind I like to build.**

An IV admixture center that serves hospitals used to run on Excel. I watched how each person worked, then built their module alone and from scratch. They have used it in production since November 2026, and [this is how it went](https://nicolas-garcia-pasmino.vercel.app/en/casos/cfarma).

I work on backend architecture, cloud and DevSecOps. Security goes in with the first commit, and every important decision is written down, so nobody has to guess later.

[Portfolio](https://nicolas-garcia-pasmino.vercel.app/en) · [LinkedIn](https://www.linkedin.com/in/nicolas-garcia-pasmino) · [nicolas.garcia.pasmino@gmail.com](mailto:nicolas.garcia.pasmino@gmail.com)

<a href="https://github.com/Nicolas-12000/matias"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/hero-matias-dark.png"><img src="assets/hero-matias-light.png" width="100%" alt="M.A.T.I.A.S., a strength training app. Mid-workout and without signal, it already knows your next weight. Java on AWS, around 800 tests, 16 ADRs and a budget of 0 dollars."></picture></a>

I kept forgetting what I lifted last week, in a gym where the signal always fails. So the phone works on its own and syncs later, and the API takes retries without saving a set twice. Syncing a set went from five queries to two, and a test counts them. It turns itself off before it can cost a dollar. **Java 21 and Spring Boot on AWS Lambda and Aurora DSQL.**

[Case study](https://nicolas-garcia-pasmino.vercel.app/en/casos/matias) · [Code](https://github.com/Nicolas-12000/matias) · [Decisions](https://github.com/Nicolas-12000/matias/tree/main/docs/adr) · [Measurements](https://github.com/Nicolas-12000/matias/blob/main/docs/architecture.md)

<a href="https://github.com/Nicolas-12000/PITAYA"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/hero-pitaya-dark.png"><img src="assets/hero-pitaya-light.png" width="100%" alt="PITAYA, which compares three Facebook Ads campaigns to show where the next dollar should go. FastAPI, scikit-learn and CRISP-DM."></picture></a>

Clicks and spend don't tell you which campaign deserves more money. PITAYA compares five models, before launch and while the ads run. In that second case, logistic regression won with a test ROC-AUC of 0.64 against 0.54 for the baseline. I left out the variable that gave the model the answer, even though the score would have looked better. **Python, FastAPI and scikit-learn.** Built by a team of two, where I did the backend and the base of the frontend.

[Open the app](https://pitaya-nine.vercel.app) · [Code](https://github.com/Nicolas-12000/PITAYA) · [Methodology](https://github.com/Nicolas-12000/PITAYA/tree/main/docs/crisp-dm)

### How I work, with proof

| | What I do | Check it |
|---|---|---|
| **Architecture** | One deployment split into modules, and a test that fails when one reaches into another | [The test](https://github.com/Nicolas-12000/matias/blob/main/api/src/test/java/com/matias/ArchitectureTest.java) and the [diagrams](https://github.com/Nicolas-12000/matias/blob/main/docs/architecture.md) of M.A.T.I.A.S. |
| **Security** | The threats first, then a control and a test for each risk | [Threat model](https://github.com/Nicolas-12000/Nitida/blob/main/docs/amenazas.md) and [OWASP map](https://github.com/Nicolas-12000/Nitida/blob/main/docs/owasp-top10.md) of Nítida |
| **DevSecOps** | Automated checks on every change, and an API that is attacked on purpose every day | [Nítida's pipeline](https://github.com/Nicolas-12000/Nitida/blob/main/.github/workflows/ci.yml) and [M.A.T.I.A.S.' daily scan](https://github.com/Nicolas-12000/matias/blob/main/.github/workflows/api-security.yml) |
| **Cloud and DevOps** | Infrastructure as code, deployed without stored keys | [PILO's Terraform](https://github.com/Nicolas-12000/Pilo/tree/main/infra/terraform) and [deployment with OIDC](https://github.com/Nicolas-12000/Pilo/blob/main/.github/workflows/deploy-aws.yml) |

<sub>Java · Spring Boot · Python · FastAPI · NestJS · TypeScript · PostgreSQL · MySQL · AWS · Terraform · Docker · GitHub Actions</sub>

### Does this sound familiar?

Maybe your team loses hours on work a system should do, or the system you have fails when you need it most. Maybe you're looking for someone to join your team and take care of both. [Tell me what's going on](mailto:nicolas.garcia.pasmino@gmail.com), and I'll tell you honestly if I can help. I work remotely from Colombia (UTC-5), in Spanish (native) and English (B2).
