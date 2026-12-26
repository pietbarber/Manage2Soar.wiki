# Developer Guide

Manage2Soar is open source, and contributions are welcome. This page orients a new contributor: what the project is built with, how the code is organised, how to run and test it, and what the project expects of a change before it is merged.

The source repository is the authority. Where this page and the repository disagree, follow the repository.

## What It Is Built With

* **Django 5.2** on **Python 3.12 or later**, backed by **PostgreSQL** (17 or later is the recommended baseline).
* **Google OAuth2** sign-in, with Django's own username-and-password login as a fallback.
* **TinyMCE** for rich-text content, and offline (PWA) support for key flight-logging pages.
* **pytest** with pytest-django for tests, and **Playwright** for browser tests.
* **Ansible** for deployment, to either a single server or Google Kubernetes Engine.

Exact dependency versions are pinned in [requirements.txt](https://github.com/pietbarber/Manage2Soar/blob/main/requirements.txt). The project is licensed under the GNU General Public License, version 3 ([LICENSE](https://github.com/pietbarber/Manage2Soar/blob/main/LICENSE)).

## How the Code Is Organised

Each area of the platform is a Django app in its own top-level directory:

| App | Purpose |
| :--- | :--- |
| `members` | Member profiles, roles, badges, and qualifications |
| `logsheet` | Flight logging and operational records |
| `duty_roster` | Scheduling, swaps, and ad-hoc operations workflows |
| `instructors` | Training records, syllabus, and instruction reports |
| `analytics` | Read-only metrics and charts |
| `cms` | Homepage and content management for public and member audiences |
| `knowledgetest` | Quiz and written test management |
| `notifications` | Automated and ad-hoc email workflows |
| `siteconfig` | Club and site configuration |
| `billing` | Immutable financial ledgers, billing periods, flight charges drawn from logsheets, and manual charges and payments |
| `utils` | Shared utilities, including the distributed locking used by scheduled jobs |

The project package is `manage2soar/` (settings, URLs). Browser tests live in `e2e_tests/`, seed fixtures in `loaddata/`, and deployment code in `infrastructure/`.

## Getting a Local Development Instance

Follow [[Installation]] (the "Local Development" section), or the [README](https://github.com/pietbarber/Manage2Soar#local-development) it is drawn from. In short: clone, create a virtual environment, install `requirements.txt`, copy `.env.example` to `.env`, create the PostgreSQL database and user, migrate, and run the server on port 8001.

```bash
python manage.py runserver 127.0.0.1:8001
```

Activate the virtual environment (`source .venv/bin/activate`) in every new terminal before running Python tooling.

### Starting Data

* **Reference data** — groups and permissions, badges, qualification types, the training syllabus, and a written-test question bank — ships as fixtures in [loaddata/](https://github.com/pietbarber/Manage2Soar/tree/main/loaddata). [loaddata.sh](https://github.com/pietbarber/Manage2Soar/blob/main/loaddata/loaddata.sh) loads them in order.
* **Sample logsheets** — once members, an airfield, and a towplane exist, `python manage.py load_sample_logsheets` creates logsheets for the previous ten days. Its help text is "Load sample logsheets for testing purposes."

## Running the Tests

```bash
source .venv/bin/activate
pytest
```

* Tests use the `manage2soar.settings` module ([pytest.ini](https://github.com/pietbarber/Manage2Soar/blob/main/pytest.ini)), whose only database engine is PostgreSQL. You need a running PostgreSQL server and the `DB_*` values in `.env`; the database user must be allowed to create databases, which the README's setup SQL grants (`CREATEDB`).
* Browser tests are in `e2e_tests/e2e/` and use Playwright. They must run sequentially, never in parallel:

  ```bash
  pytest e2e_tests/e2e/ -v
  ```

  See the [E2E test README](https://github.com/pietbarber/Manage2Soar/blob/main/e2e_tests/README.md) for the reason and for how to write one.
* When you change a page with non-trivial JavaScript, the project strongly recommends adding or updating a Playwright test.
* [Testing management commands](https://github.com/pietbarber/Manage2Soar/blob/main/docs/testing-management-commands.md) covers patterns for testing scheduled jobs and other commands.

## Code Quality Checks

### On Every Commit (pre-commit)

Install the hooks once per clone:

```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

The hooks configured in [.pre-commit-config.yaml](https://github.com/pietbarber/Manage2Soar/blob/main/.pre-commit-config.yaml) are:

* **audit-ansible-secrets** — checks that no deployment secret file is tracked by git.
* **bandit** — Python security scan at medium severity and above (tests and migrations excluded).
* **pre-commit-hooks** — merge-conflict markers; YAML, JSON, TOML, and XML syntax; private keys and AWS credentials; trailing whitespace; end-of-file newlines; files over 1000 KB; line endings; Python syntax; leftover debug statements; test file naming.
* **django-upgrade** — rewrites code for Django 5.2.
* **isort** and **black** — import ordering and formatting, both at 88 characters.
* **python-safety-dependencies-check** — known vulnerabilities in `requirements.txt`.

The project's guidance is to run `isort .` and then `black .` (in that order) before `git add`. If a hook modifies a file, add it again and re-commit.

### On GitHub (CI)

One workflow exists: [Security Scan](https://github.com/pietbarber/Manage2Soar/blob/main/.github/workflows/security.yml). It runs on pushes and pull requests to `main` or `develop`, and weekly.

* It runs **Bandit** and **pip-audit**, uploads both reports, and comments a summary on the pull request.
* A pull request **fails** if Bandit reports any high-severity finding.
* It does **not** run the test suite, formatting checks, or migration checks. The project asks contributors to run pre-commit and the relevant tests before opening a pull request.

## Git Workflow

* **Never commit directly to `main`.** All changes go through a feature branch and a pull request.
* Name branches `feature/issue-NNN-description` or `bugfix/description`.
* Open an issue first for major changes, so the approach can be discussed.
* Run pre-commit and the relevant tests before opening the pull request.
* Do not use `git push --force`.

[CONTRIBUTING.md](https://github.com/pietbarber/Manage2Soar/blob/main/CONTRIBUTING.md) gives the full contribution process, and the project has a [Code of Conduct](https://github.com/pietbarber/Manage2Soar/blob/main/CODE_OF_CONDUCT.md).

Changes that touch shared settings need extra care: the Kubernetes deployment uses `manage2soar/settings.py` and the single-server deployment uses `manage2soar/settings_single_host.py`, and the two must be updated together. [AGENTS.md](https://github.com/pietbarber/Manage2Soar/blob/main/AGENTS.md) ("Deployment drift prevention") lists the files involved.

## Documentation Conventions

The Python documentation conventions are set out in [CLAUDE.md](https://github.com/pietbarber/Manage2Soar/blob/main/CLAUDE.md). In brief:

* Use module, class, and function docstrings for purpose and non-obvious behaviour; use inline comments for implementation decisions and rationale.
* For a Django model, the substantive description goes **inside the class docstring**. A three-line, name-only banner stays above the class so the file can be scanned.
* Document constraints, side effects, validation behaviour, and exceptions to the normal rule. Do not repeat field definitions or narrate obvious code.
* When behaviour changes, update the affected docstrings in the same change, and verify them against the implementation.
* Apply this to new code and code you materially change; do not rewrite unrelated documentation.

## Where the Documentation Lives

* **Per-app technical documentation** — each app's own `docs/` directory, for example [members/docs/](https://github.com/pietbarber/Manage2Soar/tree/main/members/docs) or [logsheet/docs/](https://github.com/pietbarber/Manage2Soar/tree/main/logsheet/docs). Most contain a `README.md` and a `models.md`.
* **Business-process workflows** — [docs/workflows/](https://github.com/pietbarber/Manage2Soar/blob/main/docs/workflows/README.md). Read the relevant workflow before changing how a process behaves.
* **Scheduled jobs** — [docs/cronjob-architecture.md](https://github.com/pietbarber/Manage2Soar/blob/main/docs/cronjob-architecture.md). New scheduled commands build on `BaseCronJobCommand`.
* **Roadmap and contribution opportunities** — [roadmap.md](https://github.com/pietbarber/Manage2Soar/blob/main/roadmap.md).
* **Operations** — see [[System Administration]].

## Reporting Bugs and Security Issues

* **Bugs and feature requests:** open an issue in the [Issue Tracker](https://github.com/pietbarber/Manage2Soar/issues).
* **Security vulnerabilities:** follow [SECURITY.md](https://github.com/pietbarber/Manage2Soar/blob/main/SECURITY.md). Do not put vulnerability details in a public issue; contact the maintainer, [pietbarber](https://github.com/pietbarber), privately through GitHub, with enough detail to reproduce the problem. The policy promises a response within 7 days. Manage2Soar has no version numbers or releases; security updates are applied to the latest code on `main` only.

## AI-Assisted Review Tooling

The repository carries instructions for AI coding assistants. They show how changes are reviewed.

* [.github/copilot-instructions.md](https://github.com/pietbarber/Manage2Soar/blob/main/.github/copilot-instructions.md) — project conventions for GitHub Copilot, including testing expectations and the review-comment loop.
* [.claude/agents/llm-review.md](https://github.com/pietbarber/Manage2Soar/blob/main/.claude/agents/llm-review.md) — a review agent that looks for defects, regressions, and security problems in a change. It does not edit, commit, or push; when run against a pull request it can post its review there. A matching Copilot agent is in [.github/agents/](https://github.com/pietbarber/Manage2Soar/tree/main/.github/agents).
* [.claude/skills/review-loop/SKILL.md](https://github.com/pietbarber/Manage2Soar/blob/main/.claude/skills/review-loop/SKILL.md) — runs that review agent repeatedly (at most five rounds), fixing confirmed findings between rounds, without committing or pushing.
* [.github/skills/](https://github.com/pietbarber/Manage2Soar/tree/main/.github/skills) — Copilot skills for requesting a review, working through review comments, and generating and executing a review work order.
* [AGENTS.md](https://github.com/pietbarber/Manage2Soar/blob/main/AGENTS.md) — rules for all agents, including: always confirm the branch, diff, and target repository with a person before opening a pull request.

## Where to Go Next

* [[Installation]] — set up a local instance.
* [[System Administration]] — configuration, scheduled jobs, and operations.
* [[Platform Overview]] — what the platform does, from a club's point of view.
