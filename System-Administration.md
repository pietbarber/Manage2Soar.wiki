# System Administration

This page is for the person who runs a Manage2Soar instance: the webmaster or system administrator. It is an index. Each section says what you need to know and points to the detailed, maintained document in the source repository.

The repository is the authority; if this page and the repository disagree, follow the repository. Many of the repository's runbooks were written for the original production deployment, so their commands contain that deployment's names. Substitute your own.

## Deployment Options

Manage2Soar is deployed with Ansible, either to a single server or to Google Kubernetes Engine (GKE). [[Installation]] compares the two and links to the procedure for each.

The project works "Infrastructure as Code first": change the Ansible inventory, variables, or templates and re-run the playbook, rather than editing a running system by hand. The [Runbooks README](https://github.com/pietbarber/Manage2Soar/blob/main/docs/runbooks/README.md) explains the approach.

## Configuration

Configuration comes from two layers:

1. **Ansible variables** — your inventory, `group_vars`, and Ansible Vault files. Ansible renders these into the application's runtime configuration.
2. **Runtime environment variables** — read by Django. On GKE they are delivered as a Kubernetes Secret and read by `manage2soar.settings`; on a single server they are written to `/opt/m2s/app/.env` and read by `manage2soar.settings_single_host`.

Do not edit generated files on a server. Change the inventory, `group_vars`, or Vault file and re-run the deployment. Secrets belong in Ansible Vault.

* [Deployment Configuration Reference](https://github.com/pietbarber/Manage2Soar/blob/main/docs/deployment-configuration-reference.md) — every variable, for both deployment paths, with a list of known traps and a validation checklist. Start here.
* [.env.example](https://github.com/pietbarber/Manage2Soar/blob/main/.env.example) — the variables used for local development.
* [Ansible Secrets Backup](https://github.com/pietbarber/Manage2Soar/blob/main/docs/runbooks/ansible-secrets-backup.md) — the files that are deliberately kept out of git but are required to run the playbooks, and how to audit and back them up.

## First-Time Site Setup

After installation, sign in with the administrator account and open the administration pages at `/admin/`.

* **Site configuration.** One Site Configuration record holds the club's name, domain name, logo, abbreviation, the titles the club uses for its roles, which roles are scheduled through the duty roster, and whether billing is switched on (it is off by default). See the [siteconfig documentation](https://github.com/pietbarber/Manage2Soar/blob/main/siteconfig/docs/README.md).
* **Membership statuses.** Statuses are stored in the database and managed at `/admin/siteconfig/membershipstatus/`. Each has a name, an active flag (whether it grants member access), pilot and passenger eligibility for flights, and a sort order. Review the eligibility flags on any status you add. See [Configurable Membership Statuses](https://github.com/pietbarber/Manage2Soar/blob/main/siteconfig/docs/membership-statuses.md).
* **Roles and permissions.** Roles are Django groups, and group permissions grant capabilities. This area is being reworked; read [Roles and permissions](https://github.com/pietbarber/Manage2Soar/blob/main/docs/roles-and-permissions-implementation-status.md) for what is currently implemented before relying on any particular behaviour.
* **Reference data.** A new club can start from supplied catalogs rather than an empty system. Runbooks cover importing the [training syllabus](https://github.com/pietbarber/Manage2Soar/blob/main/docs/runbooks/syllabus-import.md), [knowledge test bank](https://github.com/pietbarber/Manage2Soar/blob/main/docs/runbooks/knowledge-test-import.md), [club qualifications](https://github.com/pietbarber/Manage2Soar/blob/main/docs/runbooks/club-qualifications-import.md), and [badges](https://github.com/pietbarber/Manage2Soar/blob/main/docs/runbooks/badges-import.md).
* **Sign-in.** Google sign-in needs OAuth2 credentials (`SOCIAL_AUTH_GOOGLE_OAUTH2_KEY` and `SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET`). Without them, members use Django username-and-password login.

## Scheduled Jobs

Reminder e-mails, notifications, and clean-up tasks are Django management commands run on a schedule.

* On **GKE** they run as Kubernetes CronJobs. Because several application pods run at once, commands built on the project's scheduled-job framework take a lock in the PostgreSQL database so that a job runs only once; a lock left by a crashed job expires on its own.
* On a **single server** they run as `m2s-*.timer` systemd timers.
* Schedules are written in **UTC**. Most jobs that depend on the date work it out in the club's own time zone, taken from the site configuration; the architecture document lists the ones that do not yet.
* Commands built on that framework accept `--dry-run`, which shows what would be done without doing it.

[CronJob Framework Architecture](https://github.com/pietbarber/Manage2Soar/blob/main/docs/cronjob-architecture.md) explains the locking design and includes `kubectl` commands for inspecting, testing, suspending, and resuming jobs.

**Where the list of jobs is.** The jobs that are actually installed are defined in the Ansible roles, and those files are the place to check:

* GKE: [k8s-cronjobs.yml.j2](https://github.com/pietbarber/Manage2Soar/blob/main/infrastructure/ansible/roles/gke-deploy/templates/k8s-cronjobs.yml.j2). `gke_deploy_cronjobs` creates the jobs and `gke_cronjobs_suspended` suspends them without deleting them.
* Single server: `m2s_scheduled_jobs` in the [m2s-app role defaults](https://github.com/pietbarber/Manage2Soar/blob/main/infrastructure/ansible/roles/m2s-app/defaults/main.yml). `m2s_cronjobs_enabled` and `m2s_disabled_scheduled_jobs` switch all or individual jobs off; see "Scheduled Django Jobs" in [Single-Host Ansible Deployment](https://github.com/pietbarber/Manage2Soar/blob/main/docs/single-host-ansible-deployment.md).

The schedule printed in the architecture document, and the `k8s-cronjobs.yaml` file at the top of the repository, do not list exactly the same jobs as the Ansible roles. Treat the role files above as the list for an Ansible deployment.

## Management Commands

Commands are run with `manage.py` in the application's environment. The repository's own examples show the form for each deployment:

```bash
# Single server
sudo -u m2s /opt/m2s/manage.sh createsuperuser

# GKE (substitute your namespace and deployment)
kubectl exec -n <namespace> deployment/<deployment> -- \
  python manage.py check --database default
```

The descriptions below are each command's own help text. Run any command with `--help` to see its options before using it. This is a selection of the commands an administrator is most likely to need, not a complete list; legacy-data imports, one-off migrations and backfills, and development tools are left out.

### Reminders and Notifications

Not every command here is scheduled in every deployment; check the job lists named under Scheduled Jobs above.

| Command | What it does |
| :--- | :--- |
| `send_duty_preop_emails` | Send pre-op duty email showing grounded aircraft, students, and upcoming maintenance |
| `send_instructor_summary_emails` | Send 48-hour advance summary email to scheduled instructors |
| `send_maintenance_digest` | Send weekly maintenance summary to aircraft meisters |
| `notify_aging_logsheets` | Notify duty officers about logsheets that are 7+ days old and not finalized |
| `notify_pending_sprs` | Notify instructors about pending SPRs from a finalized flying day |
| `notify_late_sprs` | Notify instructors about overdue SPRs (Student Progress Reports) at 7/14/21/25/30 day intervals |
| `report_duty_delinquents` | Generate monthly report of members who are actively flying but haven't performed duty in 12 months |
| `remind_open_swap_requests` | Send periodic reminder emails for open duty swap requests |
| `send_obligation_reminders` | Send reminders for club obligations that are coming due or overdue |

### Processing and Clean-Up

| Command | What it does |
| :--- | :--- |
| `process_finalization_email_outbox` | Process finalization summary and flight split email outbox jobs |
| `process_stats_dump_outbox` | Process pending/failed stats dump export outbox jobs |
| `expire_ad_hoc_days` | Cancel unconfirmed ad-hoc ops days at the club-local 11 PM deadline |
| `expire_past_swap_requests` | Expire open duty swap requests for dates in the past and auto-decline their pending offers |
| `close_billing_periods` | Close due billing periods under the configured automatic policy. |
| `cleanup_old_notifications` | Purge notifications older than 60 days to prevent accumulation of stale notifications |
| `cleanup_login_attempts` | Delete stale django-axes AccessAttempt/AccessFailureLog/AccessLog rows (Issue #1110 cleanup). |
| `cleanup_applications_cronjob` | CronJob: Clean up membership applications approved more than 365 days ago |
| `cleanup_approved_applications` | Clean up membership applications that have been approved for more than N days (default: 365) |

### Checks and Audits

| Command | What it does |
| :--- | :--- |
| `verify_books` | Check the club books for unbalanced entries and broken invariants. |
| `sync_member_books` | List member ledger entries missing from the club books (for example, ones posted while club books were turned off). Use --post to post them. |
| `audit_member_emails` | Read-only audit of duplicate and blank member emails in one tenant database. |
| `reconcile_status_roles` | Report or apply explicit membership-status role mappings. The default is a read-only dry run. |
| `report_stats_export_direct_grants` | Report ambiguous direct stats-export grants; never changes permissions |
| `test_cronjob` | Test command to verify CronJob framework functionality |

### Maintenance

| Command | What it does |
| :--- | :--- |
| `generate_photo_thumbnails` | Generate thumbnails for existing member profile photos |
| `generate_equipment_thumbnails` | Generate thumbnails for existing equipment photos |
| `update_flight_costs` | Update flight costs for finalized logsheets after a given date, only if costs are missing or zero. |
| `export_member_photos` | Export member usernames and profile photo paths to CSV. |

Django's own commands (`migrate`, `createsuperuser`, `collectstatic`, `clearsessions`, `check`) are used as usual. `load_sample_logsheets` is development tooling and is described in the [[Developer Guide]].

## E-mail

The application sends mail through the SMTP server named by `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USE_TLS`, `EMAIL_HOST_USER`, and `EMAIL_HOST_PASSWORD`, from the address in `DEFAULT_FROM_EMAIL`. The "Email and external services" table in the [Deployment Configuration Reference](https://github.com/pietbarber/Manage2Soar/blob/main/docs/deployment-configuration-reference.md) gives the Ansible variable behind each.

### Development-Mode Redirect

`EMAIL_DEV_MODE` is a safety switch for test and staging instances. When it is `true`, outgoing e-mail is redirected to the address or addresses in `EMAIL_DEV_MODE_REDIRECT_TO`, and the subject is marked `[DEV MODE]` and shows the original recipients. If dev mode is on and no redirect address is set, sending fails with an error rather than delivering.

> [!WARNING]
> The defaults differ by deployment. On GKE the redirect is **off** unless you turn it on. In the single-server template it is **on** when `email_dev_mode` is not set. Set it explicitly — `false` for production, and only after you have tested mail safely.

On GKE the setting can be overridden per club in the tenant list. With Django's console e-mail backend (the local development default) nothing is delivered at all, so the redirect has no practical effect there.

## Backups

* **GKE:** [Database Operations](https://github.com/pietbarber/Manage2Soar/blob/main/docs/runbooks/database-operations.md) covers the daily PostgreSQL backup, verification, test restores, and full disaster recovery as set up for the original deployment, including backup encryption and a copy kept in Google Cloud Storage. Confirm in your own inventory that those two options are switched on; do not assume them.
* **Single server:** the playbook sets up daily PostgreSQL backups under `/var/backups/postgresql/`. See "Backups" and "Database Operations" in [Single-Host Ansible Deployment](https://github.com/pietbarber/Manage2Soar/blob/main/docs/single-host-ansible-deployment.md).
* **Deployment secrets** are not in git and need their own backup: [Ansible Secrets Backup](https://github.com/pietbarber/Manage2Soar/blob/main/docs/runbooks/ansible-secrets-backup.md).

## Upgrades

Manage2Soar has no version numbers or releases; deployments are built from the latest code on `main`. Upgrading means re-running the deployment playbook.

* **GKE:** [Deployment & Updates](https://github.com/pietbarber/Manage2Soar/blob/main/docs/runbooks/deployment-updates.md) covers routine deployments, hotfixes, rollbacks, and post-deployment checks. The [Ansible Playbook Guide](https://github.com/pietbarber/Manage2Soar/blob/main/docs/runbooks/ansible-playbook-guide.md) is the reference for every playbook.
* **Single server:** re-run the single-host playbook; the command is under "Updates" in [Single-Host Ansible Deployment](https://github.com/pietbarber/Manage2Soar/blob/main/docs/single-host-ansible-deployment.md).
* Before deploying a configuration change, run the validation checklist at the end of the [Deployment Configuration Reference](https://github.com/pietbarber/Manage2Soar/blob/main/docs/deployment-configuration-reference.md).

## Running Several Clubs

One GKE installation can host several clubs ("tenants"). With `gke_multi_tenant` enabled, each club gets its own namespace, database, secret, and workload; clubs share a storage bucket but each has its own directory in it.

* [Multi-Tenant Deployment](https://github.com/pietbarber/Manage2Soar/blob/main/docs/multi-tenant-deployment.md) — architecture and per-club Google sign-in credentials.
* [Tenant Lifecycle Controls](https://github.com/pietbarber/Manage2Soar/blob/main/infrastructure/ansible/docs/tenant-lifecycle.md) — the `active`, `suspended`, and `retired` states, and the guarded playbooks that suspend a club or delete its namespace. These do not delete the club's database, media, backups, Vault secrets, or mail configuration.

## When Something Goes Wrong

* **[Troubleshooting Guide](https://github.com/pietbarber/Manage2Soar/blob/main/docs/runbooks/troubleshooting.md)** — symptom, diagnosis, and fix for database connections, failing pods, scheduled jobs, static files, certificates, and slow responses, with commands for searching the logs. Written for GKE.
* **Logs on GKE** are the container logs, read with `kubectl logs`.
* **Logs on a single server:**
  * `/var/log/m2s/django.log` — the application
  * `/var/log/m2s/cron.log` — scheduled jobs
  * `/var/log/m2s/gunicorn-access.log` and `/var/log/m2s/gunicorn-error.log` — the application server
  * `/var/log/nginx/` — the web server
* **Scheduled jobs:** the "CronJob Failures" section of the Troubleshooting Guide, and the [CronJob Framework Architecture](https://github.com/pietbarber/Manage2Soar/blob/main/docs/cronjob-architecture.md).
* **Workstation problems:** [Admin Workstation Setup](https://github.com/pietbarber/Manage2Soar/blob/main/docs/admin-workstation-setup.md).
* **Still stuck:** open an issue in the [Issue Tracker](https://github.com/pietbarber/Manage2Soar/issues). Do not include passwords, keys, or member data. Report security problems as described in [SECURITY.md](https://github.com/pietbarber/Manage2Soar/blob/main/SECURITY.md).

## Related Pages

* [[Installation]] — choosing and performing an installation.
* [[Developer Guide]] — working on the code.
* [[Platform Overview]] — what the platform does.
