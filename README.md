# Ansible Tutorials and Examples

This repository is a set of small, independent Ansible lessons. It demonstrates
how playbooks, inventories, roles, tasks, variables, handlers, templates,
conditionals, error handling, deployment groups, and Ansible Vault fit together.
It is a learning repository, not a single application or a production-ready
deployment system.

Each lesson is self-contained in its own directory. Run its playbook from that
directory, using the inventory stored alongside it. The examples are primarily
written for Debian/Ubuntu hosts and several make changes to remote machines.

## How Ansible is used here

```text
Operator
   |
   | ansible-playbook -i <inventory> <playbook>
   v
Playbook ----------------------> Inventory
   |                             hosts, groups,
   |                             SSH connection details
   v
Roles and tasks
   |-- variables
   |-- templates
   `-- handlers
   |
   | SSH
   v
Managed Linux hosts
```

The inventory describes which machines and groups Ansible can target. A
playbook selects hosts and composes tasks or roles. Tasks perform the work on
the managed hosts; templates can generate files from variables, and handlers
can respond to changes (for example, by restarting a service).

## Repository map

| Directory | Subject and contents |
|---|---|
| [`part-1-and-part-4-ansible-first-demo/`](part-1-and-part-4-ansible-first-demo/) | First playbook and role: install Python tooling and Apache on a remote host. |
| [`part-3-ansible-gcp-vm/`](part-3-ansible-gcp-vm/) | A GCP-labelled VM example that installs packages, checks out a sample application, and attempts to run it. |
| [`part-6-ansible-handlers/`](part-6-ansible-handlers/) | Install Nginx, deploy HTML, and notify a handler to restart the service. |
| [`part-7-ansible-variables/`](part-7-ansible-variables/) | Playbook, role, file, nested, registered, and command-line variables; lists, dictionaries, and Jinja filters. |
| [`part-8-ansible-environment-variable/`](part-8-ansible-environment-variable/) | Environment variables defined for a play and for an individual task. |
| [`part-9-ansible-conditionals/`](part-9-ansible-conditionals/) | Conditions based on a variable, gathered facts, a command result, and loop items. |
| [`part-10-ansible-imports-roles/`](part-10-ansible-imports-roles/) | Split role tasks with `import_tasks`, install packages, write a message, and start services. |
| [`part-11-ansible-jinja2-template/`](part-11-ansible-jinja2-template/) | Configure Lighttpd from a Jinja2 template with a variable-driven port. |
| [`part-12-ansible-deployment-strategy/`](part-12-ansible-deployment-strategy/) | Inventory groups named `blue` and `green`, plus targeting a subset with `--limit`. |
| [`part-13-ansible-error-handling/`](part-13-ansible-error-handling/) | Examples of `ignore_errors`, `failed_when`, registered results, and `changed_when`. |
| [`part-14-ansible-vault/`](part-14-ansible-vault/) | Encrypted variable files and examples of supplying a Vault password. |
| [`ansible-clone-private-repo-on-remote-machine/`](ansible-clone-private-repo-on-remote-machine/) | Clone a private Git repository onto a managed host using SSH authentication. |
| [`ansible-aws-ec2/`](ansible-aws-ec2/) | A single EC2-labelled playbook stub; it currently refers to a role not included in this repository. |
| [`bash-script/`](bash-script/) | A shell-script counterpart for installing Python and Apache without Ansible. |

The lesson numbering has gaps; this repository does not include every lesson
from the original sequence.

## Prerequisites

- Ansible installed on the **control machine**. The examples use
  `ansible-playbook`, `ansible-inventory`, and `ansible-vault`.
- SSH access from the control machine to any managed host you choose to use.
- A compatible remote Linux host. Most tasks use `apt` and assume a
  Debian/Ubuntu-like system.
- A remote login account and, for privileged package/service/file operations,
  permission to use `sudo` (the playbook typically requests this with
  `become: yes`).
- For cloud-hosted examples, already-created cloud instances, reachable
  addresses, and valid SSH credentials. These playbooks configure hosts; they
  do not provision cloud infrastructure.

There is no shared `ansible.cfg`, requirements file, dependency lockfile, or
test suite at the repository root. Most examples use Ansible built-in modules
and do not install third-party Ansible collections.

## Prepare an example before running it

The checked-in inventories are historical examples. Some contain old host
addresses and absolute private-key paths from another machine. They are not
portable and may no longer be reachable. Before running any playbook:

1. Choose a lesson directory and inspect its playbook, role tasks, and inventory.
2. Replace the sample inventory entries with hosts you own or are authorized
   to administer. Set the correct SSH user and a private-key path that exists
   on your control machine. Do not copy private keys into this repository.
3. Check that the selected playbook's `remote_user`, privilege escalation,
   target group, operating-system assumptions, and tasks match your host.
4. Review the effects of the tasks. Package installation, service restarts,
   file replacement, repository cloning, and running an application can change
   the managed host.
5. Validate the inventory and playbook before applying changes.

For example, from the variables lesson directory:

```bash
cd part-7-ansible-variables

# Confirm the inventory can be parsed and see the hosts it defines.
ansible-inventory -i inventory/ansible-variable-playbook/hosts --list
ansible-playbook -i inventory/ansible-variable-playbook/hosts \
  ansible-variables-playbook.yml --list-hosts

# Check playbook syntax, then preview where supported by the modules.
ansible-playbook -i inventory/ansible-variable-playbook/hosts \
  ansible-variables-playbook.yml --syntax-check
ansible-playbook -i inventory/ansible-variable-playbook/hosts \
  ansible-variables-playbook.yml --check --diff

# Apply the playbook after reviewing the target and proposed changes.
ansible-playbook -i inventory/ansible-variable-playbook/hosts \
  ansible-variables-playbook.yml
```

`--check` is a preview, not a guarantee: some modules or commands cannot fully
predict their effects in check mode. Review the playbook and inventory even
when check mode is used.

## Running the lessons

Run commands from the corresponding lesson directory so relative inventory,
role, template, and variable-file paths resolve as intended. The general form
is:

```bash
cd <lesson-directory>
ansible-playbook -i <path-to-that-lesson's-inventory> <playbook.yml>
```

The main playbooks and inventory paths are:

| Lesson | Playbook | Inventory |
|---|---|---|
| First demo | `vm-setup-playbook.yml` | `inventory/vm-setup-playbook/hosts` |
| GCP VM | `vm-setup-playbook.yml` | `inventory/vm-setup-playbook/hosts` |
| Handlers | `ansible-handlers-playbook.yml` | `inventory/vm-setup-playbook/hosts` |
| Variables | `ansible-variables-playbook.yml` | `inventory/ansible-variable-playbook/hosts` |
| Environment variables | `ansible-env-variable-playbook.yml` | `inventory/ansible-env-variable-playbook/hosts` |
| Conditionals | `ansible-conditionals-playbook.yml` | `inventory/ansible-conditionals-playbook/hosts` |
| Imports and roles | `ansible-import-roles-playbook.yml` | `inventory/ansible-import-roles-playbook/hosts` |
| Jinja2 template | `ansible-jinja2-template-playbook.yml` | `inventory/ansible-jinja2-template-playbook/hosts` |
| Deployment groups | `ansible-deployment-strategy.yml` | `inventory/ansible-deployment-strategy/hosts` |
| Error handling | `ansible-error-handling-playbook.yml` | `inventory/ansible-error-handling-playbook/hosts` |
| Vault | `ansible-vault-playbook.yml` | `inventory/ansible-vault/hosts` |
| Private repository clone | `ansible-clone-private-repo-playbook.yml` | `inventory/ansible-clone-private-repo-playbook/hosts` |

For the variables example, extra variables can be supplied on the command line
or from a YAML file:

```bash
ansible-playbook -i inventory/ansible-variable-playbook/hosts \
  ansible-variables-playbook.yml \
  --extra-vars '{"version":"1.0","other_variable":"foo-world"}'

ansible-playbook -i inventory/ansible-variable-playbook/hosts \
  ansible-variables-playbook.yml --extra-vars "@my-vars.yml"
```

The variables playbook already loads `my-vars.yml` using `vars_files`; the
second command demonstrates passing a file as extra variables instead.

The deployment-groups inventory defines `blue` and `green` groups. To target
only one group from that lesson directory:

```bash
ansible-playbook -i inventory/ansible-deployment-strategy/hosts \
  ansible-deployment-strategy.yml --limit blue
```

The current playbook uses `hosts: all`, so `--limit` is what restricts this
invocation to the selected group.

## What each example demonstrates

### First demo and GCP VM

[`part-1-and-part-4-ansible-first-demo/`](part-1-and-part-4-ansible-first-demo/)
uses a `python` role to install `python3-pip`, create a directory, and install
Apache. The similarly named
[`part-3-ansible-gcp-vm/`](part-3-ansible-gcp-vm/) installs `python3-pip` and
Git, clones a sample repository, runs a local `pwd` command on the controller,
and then attempts to start a Python application on the managed host. The latter
example includes a hard-coded application path and a command that runs in the
background; review and adapt it before use.

### Handlers

[`part-6-ansible-handlers/`](part-6-ansible-handlers/) installs Nginx, deploys
HTML files, and notifies a playbook handler to restart Nginx. It introduces
event-driven service actions: a notified handler runs when the notifying task
reports a change. The example uses the distribution-specific
`/usr/share/nginx/html` document root. Its HTML sources are stored under the
role's `tasks/` directory rather than the conventional `templates/` directory;
check template lookup before running it.

### Variables and environment

[`part-7-ansible-variables/`](part-7-ansible-variables/) contains examples of
string, boolean, list, dictionary, and nested variables; accesses a registered
command result; applies Jinja filters; and reads variables from `my-vars.yml`
and command-line extra vars.

[`part-8-ansible-environment-variable/`](part-8-ansible-environment-variable/)
shows environment values configured for a whole play and for one task. These
values are passed to commands executed on the managed host; they are not a
general-purpose secure secret store.

### Conditions, task imports, and templates

[`part-9-ansible-conditionals/`](part-9-ansible-conditionals/) demonstrates
`when` expressions using a role variable, Ansible facts, a registered command
result, and loop items. Its example variable currently makes the conditional
Apache task remove the package rather than install it; inspect the task and
variable before applying it.

[`part-10-ansible-imports-roles/`](part-10-ansible-imports-roles/) splits a role
into imported task files, installs Nginx/Git/cURL, writes a message to the web
root, and starts Nginx. A second role named `install-apache` actually installs
and configures Lighttpd on port `9090`; the role name and task descriptions do
not always match the service being managed.

[`part-11-ansible-jinja2-template/`](part-11-ansible-jinja2-template/) installs
Lighttpd and renders its configuration with a `server_port` variable set to
`9090`. The template file is currently stored under the role's `tasks/`
directory; check Ansible's role template lookup or move it to the conventional
`templates/` directory if the task cannot locate it.

### Deployment and failure handling

[`part-12-ansible-deployment-strategy/`](part-12-ansible-deployment-strategy/)
provides `blue` and `green` inventory groups and illustrates selecting a subset
with `--limit`. Despite its directory name, the current playbook/role does not
implement a complete blue-green deployment; the role installs `python3-pip`.

[`part-13-ansible-error-handling/`](part-13-ansible-error-handling/) shows
`ignore_errors`, `failed_when`, registered results, and `changed_when`. The
role refers to an `index.html` template that is not present in the tracked
files, so this is a behavior example that needs that template or a corrected
source path before it can run as written.

### Vault and private Git access

[`part-14-ansible-vault/`](part-14-ansible-vault/) contains two encrypted
variable examples and commands for creating, viewing, and using Vault files.
The playbook expects a variable named `my_secret_from_base64_pass_file`, so
ensure the supplied encrypted variables define the variable expected by the
role.

The repository also currently tracks a Vault password file under
`part-14-ansible-vault/pass_file/`. A password file stored beside encrypted
Vault data defeats the protection Vault is meant to provide. Do not use the
checked-in password file for real secrets. Keep any real Vault password outside
the repository, restrict its file permissions, and avoid committing passwords
or other credentials. Use Ansible Vault's interactive password prompt or a
locally managed password file:

```bash
ansible-vault view group_vars/my_vault.yml --ask-vault-pass

ansible-playbook -i inventory/ansible-vault/hosts \
  ansible-vault-playbook.yml \
  --extra-vars "@group_vars/my_vault.yml" --ask-vault-pass
```

[`ansible-clone-private-repo-on-remote-machine/`](ansible-clone-private-repo-on-remote-machine/)
uses Ansible's Git module to clone a private repository onto the managed
machine. It assumes that the remote account has a usable SSH key and access to
that repository. Replace the example repository and key path with values
appropriate to your environment; never put a private key or access token in a
playbook.

## Other files and current limitations

- [`bash-script/install-python-apache.sh`](bash-script/install-python-apache.sh)
  is a shell-based comparison to the first Ansible setup. It runs `apt`/`sudo`
  commands, starts and enables Apache, and writes a page to Apache's document
  root. Run it only on a compatible host you intend to modify.
- [`ansible-aws-ec2/ec2-setup-playbook.yml`](ansible-aws-ec2/ec2-setup-playbook.yml)
  refers to a `jhooq` role, but that role and a matching inventory are not
  included. It is not runnable without completing those pieces.
- Some lesson-local READMEs contain old connection examples. Prefer the
  inventory paths in this guide, and replace stale hosts and paths before use.
- The examples are teaching material rather than verified production
  automation. They may use older Ansible syntax, assume particular remote
  users or filesystem layouts, and overwrite system configuration or content.
  Run syntax checks and review each task against the current Ansible version and
  target host.

## Contributing or extending an example

Keep each exercise self-contained: its playbook, inventory, and role should
remain together under the lesson directory. Use an inventory with hosts you
control, keep credentials out of version control, and document any additional
prerequisites or destructive effects next to the relevant example.
