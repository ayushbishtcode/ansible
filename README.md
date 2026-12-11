# Ansible DevOps Automation Project

A hands-on Ansible learning project that grew from basic server configuration into an automated AWS deployment pipeline.

The goal was to understand **how infrastructure is configured, secured, validated, and deployed repeatedly**—not just to memorize Ansible commands.

> **Project status:** Weeks 1–4 completed. The development EC2 server was successfully configured through GitHub Actions using AWS OIDC, dynamic EC2 inventory, Systems Manager (SSM), and Ansible roles. The final HTTP check returned `200 OK`.

---

## Table of Contents

- [What this project does](#what-this-project-does)
- [Architecture](#architecture)
- [Tools used](#tools-used)
- [Week 1 — Ansible fundamentals and server configuration](#week-1--ansible-fundamentals-and-server-configuration)
- [Week 2 — Ansible roles and reusable structure](#week-2--ansible-roles-and-reusable-structure)
- [Week 3 — Variables, templates, conditions, and secrets](#week-3--variables-templates-conditions-and-secrets)
- [Week 4 — AWS dynamic inventory and automated deployment](#week-4--aws-dynamic-inventory-and-automated-deployment)
- [Project structure](#project-structure)
- [How to run it locally](#how-to-run-it-locally)
- [How the GitHub Actions pipeline works](#how-the-github-actions-pipeline-works)
- [Verification](#verification)
- [Security practices](#security-practices)
- [What I learned](#what-i-learned)
- [Next steps](#next-steps)

---

## What this project does

Ansible configures a Linux EC2 server. It installs common tools, manages environment-specific settings, installs Nginx, deploys an Nginx configuration from a Jinja2 template, validates that configuration, and makes sure the Nginx service is enabled and running.

The project supports a development environment and uses AWS tags to discover the EC2 instance automatically. GitHub Actions validates the Ansible code and, on a push to `main`, authenticates to AWS using OIDC and runs the deployment through SSM.

### In simple words

- **Ansible** is the tool that tells the server what its desired configuration should be.
- **Inventory** tells Ansible which servers to manage.
- **Playbooks** describe the work to perform.
- **Roles** organize that work into reusable parts.
- **Variables and templates** let the same role create different configurations for different environments.
- **Ansible Vault** protects sensitive values.
- **GitHub Actions** runs checks and starts the deployment automatically.
- **AWS OIDC** gives GitHub Actions temporary AWS credentials without storing permanent AWS access keys.
- **AWS Systems Manager (SSM)** provides the remote connection to EC2 without requiring Ansible to SSH into the server.
- **S3** is used by the Ansible SSM connection plugin to transfer Ansible module files to and from the managed instance.

---

## Architecture

### Automated deployment flow

```text
Developer pushes a commit to GitHub
                 |
                 v
          GitHub Actions
                 |
          +------+------+
          |             |
          v             v
      ansible-lint   Syntax check
          |             |
          +------+------+
                 |
                 v
       GitHub OIDC identity token
                 |
                 v
       AWS IAM deployment role
       (temporary AWS credentials)
                 |
                 v
       Ansible AWS EC2 dynamic inventory
       (finds tagged development EC2)
                 |
                 v
       AWS Systems Manager (SSM)
                 |
          +------+------+
          |             |
          v             v
      SSM session    S3 file transfer
          |             |
          +------+------+
                 |
                 v
          Development EC2
                 |
                 v
       Ansible site.yml playbook
                 |
          +------+------+
          |             |
          v             v
      common role    nginx role
          |             |
          v             v
   Common packages   Nginx config
   and user setup    validation
                         |
                         v
                  Nginx running
                         |
                         v
                  HTTP 200 OK
```

### Why this design?

- **Security:** GitHub uses short-lived AWS credentials through OIDC rather than a permanent access key stored in GitHub.
- **Network access:** SSM avoids requiring an inbound SSH connection from the GitHub-hosted runner.
- **Automation:** Dynamic inventory discovers EC2 instances from AWS tags instead of relying on a manually maintained IP list.
- **Consistency:** Ansible roles apply the same desired configuration on every run.
- **Reliability:** Linting, syntax checks, Nginx configuration validation, and HTTP verification catch different classes of problems.

---

## Tools used

| Tool | How it is used |
|---|---|
| Ansible | Server configuration management and automation |
| Ansible Core | Runs playbooks and modules |
| Ansible Galaxy `amazon.aws` collection | AWS EC2 dynamic inventory and SSM connection plugin |
| Python, boto3, botocore | AWS SDK dependencies for Ansible AWS integrations |
| AWS EC2 | Linux server being configured |
| AWS IAM | Permissions and role-based access |
| AWS Systems Manager | Remote command/session transport |
| Amazon S3 | Temporary file transfer for the Ansible SSM plugin |
| AWS OIDC identity provider | Allows GitHub Actions to assume an AWS IAM role |
| Git and GitHub | Version control and source repository |
| GitHub Actions | Automated linting, syntax validation, and deployment |
| Nginx | Web server configured by Ansible |
| Jinja2 | Dynamic configuration templates |
| Ansible Vault | Encryption for sensitive variables |

---

## Week 1 — Ansible fundamentals and server configuration

### What I learned

I started with the basic Ansible architecture:

- **Control node:** The machine from which Ansible commands are run. In this project, it was my Mac.
- **Managed node:** The remote Linux server that Ansible configures. In this project, it was an Ubuntu EC2 instance.
- **Inventory:** A list of managed hosts and their connection details.
- **Ad-hoc command:** A quick command to perform one task without creating a playbook.
- **Playbook:** A YAML file containing one or more automation tasks.
- **Module:** A built-in Ansible unit of work, such as `apt`, `copy`, `file`, or `service`.
- **Privilege escalation:** `become: true` lets Ansible perform administrative tasks, usually through sudo.
- **Idempotency:** Re-running a playbook should not make unnecessary changes when the server is already in the desired state.
- **Handlers:** Tasks that run when notified by another task, commonly used to restart or reload a service after a configuration change.

### Inventory example

The initial development inventory used a static host entry:

```ini
[development]
dev1 ansible_host=EC2_PUBLIC_IP \
     ansible_user=ubuntu \
     ansible_ssh_private_key_file=PATH_TO_PRIVATE_KEY
```

The real inventory uses the project's own host address and private key path. Do not commit private keys to Git.

### Useful commands

```bash
# Check whether Ansible can reach the managed host
ansible development -i inventory/development.ini -m ping

# Run an ad-hoc command
ansible development -i inventory/development.ini -m command -a "whoami"

# Run a playbook
ansible-playbook -i inventory/development.ini site.yml

# Check the managed server's Nginx service
ansible development -i inventory/development.ini \
  -m ansible.builtin.service \
  -a "name=nginx state=started" \
  --become
```

### What I applied

I created playbooks and tasks to:

- Install Linux packages using the package manager.
- Copy and manage files.
- Create directories and users.
- Manage services.
- Install and configure Nginx.
- Validate the Nginx configuration before relying on it.
- Use handlers when a service needs to reload after configuration changes.

The first goal was to understand the difference between running a command manually and describing the desired server state in Ansible.

---

## Week 2 — Ansible roles and reusable structure

### What I learned

As playbooks grow, keeping every task in one large YAML file becomes difficult to maintain. Ansible roles solve this by organizing related automation into reusable directories.

A role commonly contains:

- `tasks/` — tasks to execute.
- `handlers/` — tasks triggered by notifications.
- `templates/` — Jinja2 configuration templates.
- `defaults/` — default variables that can be overridden.
- `files/` — static files copied to managed hosts.
- `vars/` — role variables.

### Role structure used in this project

```text
roles/
├── common/
│   └── tasks/
│       └── main.yml
└── nginx/
    ├── tasks/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    ├── templates/
    │   └── nginx.conf.j2
    └── defaults/
        └── main.yml
```

### Main playbook

The `site.yml` file brings the roles together:

```yaml
---
- name: Configure infrastructure
  hosts: all
  become: true
  roles:
    - common
    - nginx
```

### What I applied

**Common role**

- Installs common utilities such as `curl`, `wget`, `git`, and `unzip`.
- Creates a deployment user.
- Installs development-only diagnostic packages such as `htop`.
- Uses variables to show which environment is being configured.

**Nginx role**

- Installs Nginx.
- Deploys the Nginx site configuration from a template.
- Validates the configuration with `nginx -t`.
- Ensures the Nginx service is started and enabled.

This separation makes the project easier to read, test, reuse, and extend.

---

## Week 3 — Variables, templates, conditions, and secrets

### What I learned

Variables allow the same playbook and role to work with different environments without duplicating all the tasks.

For example, development and production can use different application settings while sharing the same common and Nginx roles.

### Development variables

Example from `group_vars/development/vars.yml`:

```yaml
---
app_environment: development
app_debug: true
app_port: 5000
nginx_port: 80
nginx_server_name: "_"
nginx_message: "Welcome to Development Server!"

common_packages:
  - curl
  - wget
  - git
  - unzip

debug_packages:
  - htop
```

### Variable organization

The project uses `group_vars` to keep environment-specific values separate:

```text
group_vars/
├── development/
│   ├── vars.yml
│   └── vault.yml
├── env_development/
│   ├── vars.yml
│   └── vault.yml
└── production/
    └── vars.yml
```

The `env_development` group is created by AWS dynamic inventory from the EC2 `Environment=development` tag. Its matching `group_vars/env_development/` directory allows variables to load for that dynamic group.

### Jinja2 templates

A `.j2` file is a template. Ansible fills in its variables when deploying the configuration.

Example:

```jinja2
server {
    listen {{ nginx_port }};
    server_name {{ nginx_server_name }};

    location / {
        default_type text/plain;
        return 200 "{{ nginx_message }}";
    }

    add_header X-App-Environment
      "{{ 'DEBUG MODE' if app_debug else 'PRODUCTION MODE' }}";
}
```

This lets the same Nginx template produce different output based on the environment variables.

### Conditions and loops

Conditions allow tasks to run only when needed:

```yaml
- name: Install development tools
  ansible.builtin.apt:
    name: "{{ debug_packages }}"
    state: present
    update_cache: true
  when: app_environment == "development"
```

Loops avoid repeating similar tasks:

```yaml
- name: Install common packages
  ansible.builtin.apt:
    name: "{{ item }}"
    state: present
  loop: "{{ common_packages }}"
```

### Ansible Vault

Vault encrypts sensitive variables such as database credentials.

Example command:

```bash
# Create an encrypted variables file
ansible-vault create group_vars/development/vault.yml

# Edit an encrypted file
ansible-vault edit group_vars/development/vault.yml

# Run a playbook using a password file stored outside the repository
ansible-playbook \
  -i inventory/development.ini \
  site.yml \
  --vault-password-file ~/.ansible/vault_pass
```

The Vault password file is local and must not be committed. In GitHub Actions, the workflow obtains the Vault password from a GitHub Actions secret and writes it to a temporary runner file for the job.

### Important concept: variable precedence

Ansible can define the same variable in more than one place. The value Ansible uses depends on variable precedence. Extra variables passed with `-e` have very high precedence:

```bash
ansible-playbook -i inventory/development.ini site.yml \
  -e "app_environment=staging"
```

---

## Week 4 — AWS dynamic inventory and automated deployment

This week connected Ansible to AWS and GitHub Actions.

### 1. AWS dynamic inventory

A static inventory needs manual updates when servers change. Dynamic inventory asks AWS for the current EC2 instances that match the configured filters.

The project uses the `amazon.aws.aws_ec2` inventory plugin.

Important settings in `inventory/aws_ec2.yml`:

```yaml
---
plugin: amazon.aws.aws_ec2

regions:
  - ap-south-1

filters:
  instance-state-name: running
  "tag:Environment": development

hostnames:
  - ip-address

compose:
  ansible_host: instance_id
  ansible_connection: "'amazon.aws.aws_ssm'"
  ansible_aws_ssm_region: "'ap-south-1'"
  ansible_aws_ssm_bucket_name: "'YOUR_SSM_TRANSFER_BUCKET'"
  ansible_python_interpreter: "'/usr/bin/python3'"

keyed_groups:
  - key: ec2_tags.Environment
    prefix: env
```

The inventory discovers running EC2 instances tagged `Environment=development`.

A useful detail: the inventory hostname can be the public IP, while `ansible_host` is composed from the EC2 instance ID. The SSM plugin needs the instance ID as its target.

The `keyed_groups` setting creates a group such as `env_development` from the EC2 tag.

Useful commands:

```bash
# Show the discovered inventory
ansible-inventory -i inventory/aws_ec2.yml --graph

# Inspect one discovered host
ansible-inventory -i inventory/aws_ec2.yml \
  --host EC2_PUBLIC_IP \
  --vault-password-file ~/.ansible/vault_pass

# Run only against the development group
ansible-playbook \
  -i inventory/aws_ec2.yml \
  site.yml \
  --limit env_development \
  --vault-password-file ~/.ansible/vault_pass
```

### 2. Check mode and diff mode

Check mode previews what Ansible would change without applying normal changes. Diff mode shows differences for supported tasks.

```bash
ansible-playbook \
  -i inventory/aws_ec2.yml \
  site.yml \
  --limit env_development \
  --check \
  --diff \
  --vault-password-file ~/.ansible/vault_pass
```

This is useful before a deployment because it helps review the expected changes.

Not every task supports check mode. For example, a command-based validation task may be skipped unless it is written to support check mode.

### 3. ansible-lint

`ansible-lint` checks Ansible files for common quality and style problems.

```bash
ansible-lint site.yml
```

The project was updated to pass lint checks:

```text
Passed: 0 failure(s), 0 warning(s)
```

### 4. GitHub Actions

The workflow is stored in:

```text
.github/workflows/ansible-ci.yml
```

It runs when code is pushed to `main` or a pull request targets `main`.

The workflow performs tasks such as:

1. Check out the repository.
2. Set up Python.
3. Install Ansible, AWS SDK dependencies, and the `amazon.aws` collection.
4. Install the AWS Session Manager plugin on the runner.
5. Run `ansible-lint`.
6. Create a temporary Ansible Vault password file from a GitHub Actions secret.
7. Run an Ansible syntax check.
8. On a push to `main`, authenticate to AWS using OIDC.
9. Run Ansible against the dynamic development inventory through SSM.

The AWS authentication and deployment steps are restricted to pushes to `main`; pull requests run validation without assuming the deployment role.

### 5. AWS OIDC authentication

Instead of storing permanent AWS access keys in GitHub Secrets, GitHub Actions uses an OIDC token to assume a specific AWS IAM role.

The role returns temporary AWS credentials for the workflow run.

The trust relationship is restricted to the intended GitHub repository and `main` branch. The repository currently uses GitHub's immutable subject format in its trust policy.

The workflow uses:

```yaml
permissions:
  contents: read
  id-token: write
```

The AWS credentials action assumes the deployment role:

```yaml
- name: Configure AWS credentials
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::YOUR_ACCOUNT_ID:role/GitHub-Ansible-Deploy-Role
    aws-region: ap-south-1
    role-session-name: GitHubActions
```

The IAM role should have only the permissions required for EC2 discovery, SSM sessions, and the S3 transfer bucket. Do not attach broad administrator permissions just to make a deployment work.

### 6. Why SSM uses S3

The AWS SSM connection plugin uses Systems Manager for the remote session, but Ansible also needs to transfer module files to the managed host. The plugin uses S3 for that file transfer.

The controller needs the required S3 permissions for the transfer bucket. The EC2 instance needs a working SSM Agent and network connectivity to the required AWS services. The SSM plugin also needs to be installed on the Ansible control machine—in this case, the GitHub Actions runner.

The project uses a private S3 bucket with public access blocked and default server-side encryption enabled. Bucket versioning was left disabled, which is appropriate for the plugin's temporary transfer files.

### 7. Deployment command used by GitHub Actions

The workflow runs:

```bash
ansible-playbook \
  -i inventory/aws_ec2.yml \
  site.yml \
  --limit env_development \
  --vault-password-file "$RUNNER_TEMP/vault_pass" \
  -v
```

This selects the AWS dynamic inventory, limits the run to development, decrypts Vault variables using the temporary password file, and runs the roles in `site.yml`.

---

## Project structure

The main project files are organized like this:

```text
ansible/
├── .github/
│   └── workflows/
│       └── ansible-ci.yml
│
├── inventory/
│   ├── development.ini
│   ├── production.ini
│   └── aws_ec2.yml
│
├── group_vars/
│   ├── development/
│   │   ├── vars.yml
│   │   └── vault.yml
│   ├── env_development/
│   │   ├── vars.yml
│   │   └── vault.yml
│   └── production/
│       └── vars.yml
│
├── host_vars/
│
├── roles/
│   ├── common/
│   │   └── tasks/
│   │       └── main.yml
│   └── nginx/
│       ├── defaults/
│       │   └── main.yml
│       ├── handlers/
│       │   └── main.yml
│       ├── tasks/
│       │   └── main.yml
│       └── templates/
│           └── nginx.conf.j2
│
├── site.yml
├── nginx.yml
└── README.md
```

Some files may be added as the project grows. Never commit `.venv/`, private keys, Vault password files, or unencrypted secrets.

---

## How to run it locally

### 1. Clone the repository

```bash
git clone https://github.com/ayushbishtcode/ansible.git
cd ansible
```

### 2. Create and activate a Python virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install ansible boto3 botocore ansible-lint

ansible-galaxy collection install amazon.aws
```

For SSM-based connections, install the AWS Session Manager plugin on the control machine as well.

### 4. Check AWS authentication

Configure AWS credentials locally using a secure method, then verify:

```bash
aws sts get-caller-identity
```

Do not paste AWS access keys into source files, README files, terminal screenshots, or chat messages.

### 5. Check inventory and syntax

```bash
ansible-inventory -i inventory/aws_ec2.yml --graph

ansible-lint site.yml

ansible-playbook \
  -i inventory/aws_ec2.yml \
  site.yml \
  --syntax-check \
  --vault-password-file ~/.ansible/vault_pass
```

### 6. Preview changes

```bash
ansible-playbook \
  -i inventory/aws_ec2.yml \
  site.yml \
  --limit env_development \
  --check \
  --diff \
  --vault-password-file ~/.ansible/vault_pass
```

### 7. Deploy to development

```bash
ansible-playbook \
  -i inventory/aws_ec2.yml \
  site.yml \
  --limit env_development \
  --vault-password-file ~/.ansible/vault_pass
```

The AWS IAM identity used locally needs the required permissions for EC2 discovery, SSM, and the S3 transfer bucket.

---

## How the GitHub Actions pipeline works

The deployment pipeline is triggered by Git activity:

```text
git add
   |
git commit
   |
git push origin main
   |
GitHub Actions starts
   |
Install dependencies
   |
ansible-lint
   |
Ansible syntax check
   |
OIDC authentication to AWS
   |
Discover EC2 from AWS tags
   |
Connect through SSM
   |
Run site.yml
   |
Configure common packages and Nginx
```

Example Git commands:

```bash
git status
git add .
git commit -m "Update Ansible configuration"
git push origin main
```

The workflow file is the source of truth for the exact CI/CD steps and conditions.

---

## Verification

### Ansible deployment result

The successful GitHub Actions deployment reported:

```text
PLAY RECAP
65.1.112.190 : ok=11 changed=0 unreachable=0 failed=0 skipped=0
```

This means:

- `ok=11`: eleven tasks completed successfully.
- `changed=0`: Ansible did not need to modify the server during this run because it was already in the desired state.
- `unreachable=0`: Ansible connected to the managed host successfully.
- `failed=0`: no task failed.
- `skipped=0`: no task was skipped.

### Nginx configuration validation

The playbook ran:

```bash
nginx -t
```

The result confirmed that the Nginx configuration syntax was OK and the configuration test was successful.

### HTTP verification

From the local machine:

```bash
curl -I http://EC2_PUBLIC_IP
```

The project returned:

```text
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Content-Type: text/plain
```

The response also included the environment header:

```text
X-App-Environment: DEBUG MODE
```

This is expected for the current development configuration. A production environment should set debug mode to `false`.

---

## Security practices

Security is part of the project, not an optional final step.

- Do not commit AWS access keys, private SSH keys, Vault passwords, or plaintext secrets.
- Use GitHub OIDC and a restricted IAM role instead of long-lived AWS keys in GitHub.
- Restrict the OIDC trust policy to the intended repository and branch.
- Give the deployment role only the permissions required by the workflow.
- Keep the S3 transfer bucket private, block public access, and enable encryption.
- Keep the Ansible Vault password outside Git.
- Avoid printing decrypted inventory or Vault variables in GitHub Actions logs.
- Rotate any credential that has accidentally appeared in a log, commit, screenshot, or chat.
- Keep development and production variables separate.
- Do not deploy to production until its inventory, permissions, secrets, and configuration have been reviewed.

---

## What I learned

By completing this project, I practiced how the pieces of a DevOps workflow work together:

1. Git tracks changes and GitHub stores the automation code.
2. GitHub Actions runs repeatable checks after a push or pull request.
3. Ansible linting catches style and quality problems before deployment.
4. Ansible syntax checking catches playbook structure errors.
5. AWS OIDC provides temporary credentials to the GitHub runner.
6. IAM controls what the runner is allowed to do in AWS.
7. Dynamic inventory discovers the correct EC2 instance using tags.
8. SSM provides a remote management channel without requiring inbound SSH for this deployment.
9. S3 transfers Ansible module files for the SSM connection.
10. Ansible roles keep server configuration organized and reusable.
11. Variables and Jinja2 templates make configuration environment-aware.
12. Ansible Vault protects sensitive values.
13. Check mode and diff mode help review changes before applying them.
14. Idempotency makes repeated configuration runs predictable.
15. Nginx configuration testing and an HTTP request verify the result.

The most important lesson: **a successful deployment is not just a command that finishes. It is a repeatable process with source control, validation, identity, permissions, connectivity, configuration management, and verification.**

---

## Next steps

The following are future improvements, not claims that they are already implemented:

- Add a dedicated production environment with a separate inventory and carefully scoped deployment permissions.
- Add automated tests for the service response and expected Nginx headers.
- Add approval gates before production deployment.
- Improve secret handling and add regular credential-rotation checks.
- Add monitoring and alerting for the EC2 instance and Nginx.
- Extend the roles to configure an application service when the application deployment is added.
- Continue the learning roadmap with Docker, then container orchestration and infrastructure as code.

---

## Repository

**GitHub:** https://github.com/ayushbishtcode/ansible

This repository documents my practical learning from Ansible fundamentals through AWS-based automated configuration management.
