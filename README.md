# parmana-community

The public rules, templates and aggregate reporting for the Parmana contributor community. This repository holds no personal data. Where personal data lives is in [docs/data-handling.md](docs/data-handling.md).

The rules that govern this repository are in [docs/dev/CONTRIBUTOR-PROGRAM.md](https://github.com/pavancharak/parmana-core/blob/main/docs/dev/CONTRIBUTOR-PROGRAM.md) in `parmana-core`, especially "Data we hold" and "Tracking contributions". Read them before adding anything here.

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

## Contributors list

`CONTRIBUTORS.md` is generated, never edited by hand. The generator reads an opted-in list kept outside this repository, and publishes only handles that have `public_recognition` set to true, with links to each person's own public work:

    node scripts/build-contributors.mjs /path/outside/repo/opted-in.json CONTRIBUTORS.md

## Join

To be recognised for your contributions, or to ask for a reference, use the join form: https://forms.gle/RDzTVSQ8sdu8QNqMA

Responses go to the owner's Google Sheet, which only the owner can see. See [docs/data-handling.md](docs/data-handling.md).

## Contact

Recognition, endorsement and withdrawal requests: founder@parmanasystems.com
