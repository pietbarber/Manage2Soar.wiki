Read , lines 60 to 70

When that day comes, the sequence is:

**1. First, flip the lifecycle status** in `group_vars/gcp_app/vars.yml` — the playbook hard-requires this and will refuse to run otherwise:

```yaml
- prefix: "svs"
  name: "Shenandoah Valley Soaring"
  status: "retired"        # was "suspended"
  cronjobs_enabled: false
```

**2. Then run:**

```bash
cd infrastructure/ansible
source ../../.venv/bin/activate
ansible-playbook -i inventory/gcp_app.yml \
  playbooks/retire-tenant-namespace.yml \
  --vault-password-file ~/.ansible_vault_pass \
  -e retire_tenant_prefix=svs \
  -e retire_confirmation=DELETE_KUBERNETES_NAMESPACE
```

I'd recommend a `--check` dry-run first, same as we did for suspension, to confirm the guards pass before it deletes `tenant-svs`.

**Reminder of what this does and doesn't do:** it deletes only the `tenant-svs` Kubernetes namespace (the already-suspended deployment, its 9 CronJobs, secrets, and service). It does **not** touch the PostgreSQL database (`m2s_svs` stays `NOLOGIN` but intact), the backup archive, or Vault credentials.

**Not covered by this playbook** — since your "domain removal" language suggests DNS/TLS/mail are in scope for that day too, these are separate manual/IaC steps from the runbook's final retirement phase, not part of `retire-tenant-namespace.yml`:
- Rotate the TLS cert to exclude `svs` domains (`update-ssl-cert.yml`, since `svs` will no longer be in `gke_active_tenants` once retired)
- Remove SVS from mail sync, accepted domains, sender authorization, DKIM/SMTP2Go
- Remove or park SVS DNS records

