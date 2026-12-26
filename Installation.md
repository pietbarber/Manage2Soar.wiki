Manage2Soar is a Django application backed by PostgreSQL. How you install it depends on what you want it for: trying it out or developing on your own machine, running it for one club on a single server, or running it on Google Cloud for a larger club or several clubs.

This page helps you pick the right path and points to the detailed, maintained instructions in the source repository. The repository is the authority; if this page and the repository disagree, follow the repository.

## Which Installation Do I Need?

| I want to… | Use | Detailed instructions |
| :--- | :--- | :--- |
| Try Manage2Soar, or work on the code | **Local development** on your own computer | [README: Local Development](https://github.com/pietbarber/Manage2Soar#local-development) |
| Run it for one club on a server we control | **Single-host deployment** with Ansible | [Single-Host Ansible Deployment](https://github.com/pietbarber/Manage2Soar/blob/main/docs/single-host-ansible-deployment.md) |
| Run it on Google Cloud, for a larger club or several clubs | **GKE (Kubernetes) deployment** with Ansible | [GKE Deployment Guide](https://github.com/pietbarber/Manage2Soar/blob/main/infrastructure/ansible/docs/gke-deployment-guide.md) |

| | Single-Host | GKE (Kubernetes) |
| :--- | :--- | :--- |
| Best for | Small clubs | Larger or multi-tenant deployments |
| Infrastructure | A single virtual machine | Google Kubernetes Engine |
| Database | PostgreSQL on the same server | Cloud SQL (PostgreSQL) |
| Scaling | A bigger server | More application pods |
| Availability | Basic | High (two or more pods) |

---

## Local Development

Use this to explore the application or to test a change before proposing it.

### What You Need

* Python 3.12 or later
* PostgreSQL 17 or later (the recommended baseline)
* Git

### Steps

1. **Get the code.**

   ```bash
   git clone https://github.com/pietbarber/Manage2Soar.git
   cd Manage2Soar
   ```

2. **Create a virtual environment and install the dependencies.**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. **Create your local settings file.**

   ```bash
   cp .env.example .env
   ```

   At minimum, set `DJANGO_SECRET_KEY` and `DB_PASSWORD` in `.env`.

4. **Create the database and its user.** The README gives the exact SQL; the password you choose must match `DB_PASSWORD` in `.env`.

5. **Build the database tables and create an administrator account.**

   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```

6. **Start the development server.**

   ```bash
   python manage.py runserver 127.0.0.1:8001
   ```

   Then open <http://127.0.0.1:8001> for the site and <http://127.0.0.1:8001/admin> for the administration pages.

> [!TIP]
> **Shortcut:** once `.env` and the database exist, `./infrastructure/scripts/setup-dev.sh` performs steps 2 and 5 (apart from creating the administrator account) for you. It does not create the database or its user.

### If Something Goes Wrong

* **Database login errors:** check that `.env` exists and contains `DB_PASSWORD`, and that PostgreSQL is running.
* **"Command not found":** activate the virtual environment first with `source .venv/bin/activate`.
* **Port problems:** use `127.0.0.1:8001` for local development.

---

## Single-Host Deployment

A single Linux server runs everything: PostgreSQL, the NGINX web server, and the application itself. One Ansible playbook installs and configures the whole stack, including daily database backups and optional Let's Encrypt certificates.

```bash
cd infrastructure/ansible
cp inventory/single_host.yml.example inventory/single_host.yml
ansible-playbook -i inventory/single_host.yml playbooks/single-host.yml
```

Edit the inventory file for your server before running the playbook. See [Single-Host Ansible Deployment](https://github.com/pietbarber/Manage2Soar/blob/main/docs/single-host-ansible-deployment.md) for the full procedure and the [Deployment Configuration Reference](https://github.com/pietbarber/Manage2Soar/blob/main/docs/deployment-configuration-reference.md) for every setting.

---

## Google Cloud (GKE) Deployment

For larger or multi-club installations, Manage2Soar runs on Google Kubernetes Engine with a Cloud SQL database. This path is also driven by Ansible, and it requires a prepared administrator workstation (Google Cloud CLI, `kubectl`, Docker, and Ansible).

* [Admin Workstation Setup](https://github.com/pietbarber/Manage2Soar/blob/main/docs/admin-workstation-setup.md) — tools to install first.
* [Ansible README](https://github.com/pietbarber/Manage2Soar/blob/main/infrastructure/ansible/README.md) and [GKE Deployment Guide](https://github.com/pietbarber/Manage2Soar/blob/main/infrastructure/ansible/docs/gke-deployment-guide.md) — the deployment itself.
* [Multi-Tenant Deployment](https://github.com/pietbarber/Manage2Soar/blob/main/docs/multi-tenant-deployment.md) — hosting more than one club.

---

## After Installation

* Sign in with the administrator account and work through the site configuration in the administration pages (club name, logo, membership statuses) before inviting members.
* [[Getting Started]] explains how members sign in and find their way around.
* [[Platform Overview]] describes what each part of Manage2Soar does.
