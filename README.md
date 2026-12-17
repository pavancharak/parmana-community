# parmana-community

The public rules, templates and aggregate reporting for the Parmana contributor community. This repository holds no personal data. Where personal data lives is in [docs/data-handling.md](docs/data-handling.md).

The rules that govern this community are in [docs/CONTRIBUTOR-PROGRAM.md](docs/CONTRIBUTOR-PROGRAM.md), especially "Data we hold" and "Tracking contributions". Read them before adding anything here.

## Rules

- Never commit personal data here. Consent records, emails and submissions stay in the owner's private store. `.gitignore` blocks the common formats as a backstop.
- Store only what a person has consented to.
- Record activity and evidence (links, dates). Never record a rating, tier, score or ranking.
- Never store attendance, email-open or newsletter-engagement data.
- Withdrawal means the person's private record is deleted within 10 working days.
- Endorsements are written and sent by the owner only.

## Contents

- `docs/data-handling.md`: where personal data lives and what is public.
- `templates/consent-record.md`: the fields kept for one person's consent. Used in the private store only.
- `templates/join-form-spec.md`: what the join form asks, and why.

## New developers: getting started

A new developer can start with these steps. The full detail is in [CONTRIBUTING.md](https://github.com/pavancharak/parmana-core/blob/main/CONTRIBUTING.md), and this is kept to the essentials.

1. **Read first**
   - [README.md](https://github.com/pavancharak/parmana-core/blob/main/README.md) for what Parmana does.
   - [CONTRIBUTING.md](https://github.com/pavancharak/parmana-core/blob/main/CONTRIBUTING.md) for the process.
   - [docs/dev/RUNNING.md](https://github.com/pavancharak/parmana-core/blob/main/docs/dev/RUNNING.md) for running it locally.
   - [CODE_OF_CONDUCT.md](https://github.com/pavancharak/parmana-core/blob/main/CODE_OF_CONDUCT.md) and [SECURITY.md](https://github.com/pavancharak/parmana-core/blob/main/SECURITY.md).

2. **Set up the machine**
   - Install **Node.js 24**. Node 22 builds, but the tests fail.
   - Install **gitleaks** or **Docker**. A pre-commit hook scans for secrets and refuses the commit without one of them.

3. **Get the code running**

   ```bash
   git clone https://github.com/pavancharak/parmana-core
   cd parmana-core
   npm ci
   ```

   `npm ci` also installs the git hooks.

4. **Start the database for the tests**

   ```bash
   docker compose up -d postgres
   docker compose run --rm migrate
   ```

   The steps for a local PostgreSQL without Docker are in CONTRIBUTING.md. Test runs reset this database, so don't point it at anything you care about.

5. **Check it works**

   ```bash
   npm run build:packages
   npm test
   ```

6. **Make a change**
   - Open an issue or Discussion first for anything larger than a small fix.
   - Branch from an up-to-date `main`, and name the branch for its purpose, for example `fix/policy-refusal-message`. Nothing is pushed to `main` directly.
   - Sign off every commit with `git commit -s`. The DCO check fails without it.
   - Also sign commits with a GPG key. `main` accepts only signed commits. [SIGNING-COMMITS.md](https://github.com/pavancharak/parmana-core/blob/main/docs/internal/runbooks/SIGNING-COMMITS.md) explains how to set one up.
   - The pre-commit hook runs gitleaks, typecheck, lint, format, every test, the build and the examples, so the first commit is slow. If it reports stale build output, run `npm run build` and commit again.
   - Run `npm run format:check` before you push. CI fails on formatting.
   - Open a pull request, and fill in the template. Code owners review changes, so a PR needs one approval before it can merge.

7. **Security:** report vulnerabilities privately, through the Security tab. Don't open a public issue.

8. **Community (optional):** if you'd like your contributions recognised, or a written reference from the owner later, use the [join form](https://forms.gle/RDzTVSQ8sdu8QNqMA). Joining is optional, and it doesn't affect how your PRs are reviewed.

## Contributors list

`CONTRIBUTORS.md` is generated, never edited by hand. The generator reads an opted-in list kept outside this repository, and publishes only handles that have `public_recognition` set to true, with links to each person's own public work:

    node scripts/build-contributors.mjs /path/outside/repo/opted-in.json CONTRIBUTORS.md

## Join

To be recognised for your contributions, or to ask for a reference, use the join form: https://forms.gle/RDzTVSQ8sdu8QNqMA

Responses go to the owner's Google Sheet, which only the owner can see. See [docs/data-handling.md](docs/data-handling.md).

## Contact

Recognition, endorsement and withdrawal requests: founder@parmanasystems.com
