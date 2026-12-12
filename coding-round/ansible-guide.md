# Ansible: Plan and Write Production Playbooks, From Basic to Advanced

A practical guide for engineers who must **design**, **write** and **explain** Ansible, including in a coding round for an Ansible / Automation / Platform engineer role. Every code block is followed by a table that explains each key, keyword and design choice, so the *why* sticks along with the *what*.

> **Assumptions:** `ansible-core` 2.16 or newer, Linux managed nodes (Debian/Ubuntu and RHEL family), SSH access. All modules use **fully qualified collection names (FQCN)**, such as `ansible.builtin.copy`, which is the standard in product teams and what `ansible-lint` expects. Replace hostnames, domains and names such as `acme` with your own.
>
> **One running project:** deploying a web application (`nginx` plus an app service) to a fleet. It grows from a one-line ad hoc command into a tested, rolling, multi-environment automation project.

---

## Table of Contents

1. [Plan before you write](#1-plan-before-you-write)
2. [The mental model: how Ansible really works](#2-the-mental-model-how-ansible-really-works)
3. [Level 1: Inventory, configuration, ad hoc commands, first playbook](#3-level-1-inventory-configuration-ad-hoc-commands-first-playbook)
4. [Level 2: Variables, facts, conditionals, loops, handlers, templates](#4-level-2-variables-facts-conditionals-loops-handlers-templates)
5. [Level 3: Roles and collections](#5-level-3-roles-and-collections)
6. [Level 4: Control flow, error handling and rolling deployments](#6-level-4-control-flow-error-handling-and-rolling-deployments)
7. [Level 5: Secrets, dynamic inventory, lookups and Jinja2 power tools](#7-level-5-secrets-dynamic-inventory-lookups-and-jinja2-power-tools)
8. [Level 6: Advanced techniques](#8-level-6-advanced-techniques)
9. [Project layout for multiple environments](#9-project-layout-for-multiple-environments)
10. [Quality, testing and CI/CD](#10-quality-testing-and-cicd)
11. [Interview preparation](#11-interview-preparation)
12. [Troubleshooting and cheatsheet](#12-troubleshooting-and-cheatsheet)

---

## 1. Plan before you write

A playbook is production code. It changes live servers, often hundreds at a time. Planning decides whether a mistake touches one host or the whole fleet.

### 1.1 The planning workflow

| Step | Question to answer | Output |
|---|---|---|
| 1. Goal | What **end state** must each host be in? (packages, files, services, users, kernel settings) | A list of desired states, not a list of commands |
| 2. Inventory | Which hosts exist, how are they grouped, and where do they come from (static file, cloud API)? | Groups such as `web`, `db`, `prod`, `staging` |
| 3. Variables | What differs between hosts and environments? | A variable table with defaults and owners |
| 4. Structure | What is reusable? What runs in which order? | Roles (units of reuse) and playbooks (orchestration) |
| 5. Safety | What if it fails halfway? Can it be re-run? How do we limit the blast radius? | Idempotent tasks, `serial`, `--check`, health checks, rollback plan |
| 6. Secrets | Which values are sensitive and where do they live? | Ansible Vault or an external secret manager |
| 7. Testing | How do we prove it works before production? | Lint, syntax check, Molecule, staging run |
| 8. Delivery | Who runs it, from where, with what permissions and audit trail? | CI job or AWX/AAP job template, least-privilege credentials |

### 1.2 Design rules that senior engineers follow

| Rule | Why |
|---|---|
| Describe **desired state**, not steps | Re-running must be safe. "Ensure package present" is safe, "run apt-get install" is not necessarily. |
| **Idempotency is a requirement** | A second run should report `changed=0`. This is also how you detect drift. |
| Prefer **modules** over `command` / `shell` | Modules understand state and support `--check` and `--diff`. Shell does not. |
| Roles for **reuse**, playbooks for **orchestration** | A role configures one thing. A playbook decides which roles run on which hosts in what order. |
| Keep **data out of logic** | Values live in `defaults` and `group_vars`. Tasks and templates only reference them. |
| One source of truth per value | Do not define the same setting in four places. |
| Name everything | Every play and task has a `name:`. The names are your log output and your documentation. |
| Test on **staging first**, then roll out in **batches** | A bad change should hit one host, not all of them. |
| Secrets never in plain text | Vault or an external store, and `no_log: true` on tasks that handle them. |

### 1.3 A one-page design template

Write this before writing YAML:

```text
Automation:   webapp deployment
Goal:         nginx reverse proxy + app service on every web host, rolling upgrades
Hosts:        web (6), db (2); environments: staging, production
Inventory:    static YAML per environment (dynamic aws_ec2 later)
Roles:        common (baseline), nginx, app
Playbooks:    site.yml (full config), deploy.yml (rolling release), patch.yml (OS updates)
Variables:    app_version, app_port, nginx_vhosts, env (per-environment in group_vars)
Secrets:      db_password, api_token -> Ansible Vault (vault id per environment)
Safety:       serial 1 then 25%, health check after each batch, max_fail_percentage 20
Testing:      ansible-lint, --syntax-check, Molecule (docker), staging run with --check --diff
Delivery:     GitHub Actions for lint/test, AWX job template for production runs
Risks:        lock-out by SSH/firewall change, restarting all nodes at once, secret leaks in logs
```

### 1.4 Naming and style conventions

| Convention | Example | Why |
|---|---|---|
| Play and task names start with a capital letter, describe the result | `Install nginx` | Readable run output |
| Variables are `snake_case` and **prefixed with the role name** | `nginx_port`, `app_version` | Variables share one global namespace, so prefixes prevent collisions |
| Internal role variables get a leading underscore | `_nginx_conf_path` | Signals "not part of the public interface" |
| Booleans are `true` / `false` | `become: true` | `yes`/`no` work but are YAML 1.1 relics. `ansible-lint` prefers `true`/`false`. |
| File modes are quoted strings | `mode: "0644"` | Unquoted `0644` or `644` can be misparsed |
| 2-space indentation, YAML files start with `---` | | Consistent diffs |
| Use FQCN | `ansible.builtin.template` | Unambiguous, and works when collections define modules with the same short name |

---

## 2. The mental model: how Ansible really works

```text
 ┌──────────────────────┐        SSH (or WinRM)        ┌──────────────────┐
 │    Control node      │ ───────────────────────────► │  Managed node    │
 │  ansible-playbook    │   1. copy module (Python)    │  needs: SSH,     │
 │  inventory, roles,   │   2. run it                  │  Python 3        │
 │  vars, vault         │   3. read JSON result        │  (no agent)      │
 └──────────────────────┘   4. delete the module       └──────────────────┘
```

| Concept | Technical explanation |
|---|---|
| **Agentless** | Nothing is installed permanently on managed nodes. The control node connects over SSH (Linux) or WinRM/SSH (Windows). |
| **Push model** | The control node starts the run. (`ansible-pull` inverts this, see section 8.) |
| **Control node** | The machine that runs Ansible: Linux or macOS (Windows through WSL). Needs `ansible-core` and Python. |
| **Managed node** | The target. Needs SSH and Python (most modules are Python programs). Raw or network modules are exceptions. |
| **Module** | A small program that does one job and returns JSON (`changed`, `failed`, `msg`, ...). Ansible copies it to `~/.ansible/tmp` on the target, runs it, then removes it. |
| **Task** | One call of a module with arguments. |
| **Play** | Maps a group of hosts (`hosts:`) to a list of tasks and roles. |
| **Playbook** | A YAML file containing one or more plays. |
| **Inventory** | The list of hosts and groups, plus variables attached to them. |
| **Idempotency** | Modules check the current state and act only if it differs. The result is `ok` (already correct) or `changed`. |
| **Facts** | System information (OS, IP addresses, memory) collected by the `setup` module at the start of each play. Available as `ansible_facts` and `ansible_*` variables. |
| **Collection** | The distribution unit for modules, plugins and roles (`ansible.builtin`, `amazon.aws`, `kubernetes.core`). Installed with `ansible-galaxy`. |
| **Plugin** | Extends Ansible itself on the control node: connection, inventory, lookup, filter, callback, strategy. |

### 2.1 What happens when you run a playbook

1. Parse the playbook, inventory, variables and roles. Resolve the host list for each play.
2. For each play: **gather facts** from all hosts (unless `gather_facts: false`).
3. Run tasks using the **strategy**. The default `linear` strategy runs **task 1 on all hosts, waits for all, then task 2 on all hosts**, with up to `forks` hosts in parallel (default 5).
4. Each task: build a module package, transfer it, execute it, collect the JSON result.
5. If a task reports `changed` and has `notify`, the handler is **queued**.
6. At the **end of the play** (or at `meta: flush_handlers`), queued handlers run **once each**.
7. A failed host is removed from the rest of the play. Others continue.
8. The `PLAY RECAP` summarises per-host counts.

### 2.2 Task result states

| State | Meaning |
|---|---|
| `ok` | Ran, and the system was already in the desired state |
| `changed` | Ran, and it modified something |
| `failed` | Ran, and it errored (the host is dropped from the play) |
| `skipped` | `when` condition was false |
| `unreachable` | Could not connect (SSH failure) |
| `rescued` / `ignored` | Failure handled by `rescue` or `ignore_errors` |

### 2.3 The workflow commands

```bash
ansible-inventory -i inventory/production --graph     # show groups and hosts
ansible all -i inventory/production -m ansible.builtin.ping
ansible-playbook playbooks/site.yml --syntax-check
ansible-lint playbooks/ roles/
ansible-playbook playbooks/site.yml --check --diff    # dry run: what WOULD change
ansible-playbook playbooks/site.yml --limit web --tags nginx
ansible-playbook playbooks/site.yml -e app_version=1.4.2 -v
ansible-doc ansible.builtin.template                   # offline module documentation
```

| Command or flag | Notes |
|---|---|
| `--check` | **Check mode**: modules report what they would change, but change nothing. `command` and `shell` are skipped unless `check_mode: false`. |
| `--diff` | Shows before/after for files and templates. Pair it with `--check` in code review. |
| `--limit` | Restricts the run to a host pattern (`web`, `web:&staging`, `host1,host2`). The safest way to test on one host first. |
| `--tags` / `--skip-tags` | Run or skip tasks by tag. |
| `-e` | Extra variables. They have the **highest precedence**. |
| `-v` to `-vvvv` | Verbosity. `-vvv` shows the SSH commands, `-vvvv` shows connection debugging. |
| `--start-at-task` | Resume from a named task. |
| `--step` | Confirm each task interactively. |
| `ansible-doc` | The best reference during a coding round, because it needs no internet. |

---

## 3. Level 1: Inventory, configuration, ad hoc commands, first playbook

### 3.1 `ansible.cfg`

```ini
# ansible.cfg
[defaults]
inventory = inventory/staging
roles_path = roles
collections_path = collections
remote_user = ubuntu
host_key_checking = True
forks = 20
gathering = smart
fact_caching = jsonfile
fact_caching_connection = .cache/facts
fact_caching_timeout = 3600
retry_files_enabled = False
callback_result_format = yaml
interpreter_python = auto_silent

[privilege_escalation]
become = False
become_method = sudo

[ssh_connection]
pipelining = True
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
```

| Setting | Technical explanation |
|---|---|
| File lookup order | `ANSIBLE_CONFIG` env var, then `./ansible.cfg`, then `~/.ansible.cfg`, then `/etc/ansible/ansible.cfg`. The first one found is used. Keep one in the project root so everyone runs with the same settings. |
| `inventory` | Default inventory. Pointing it at the **safe** environment (staging) is a good guard. Production is always passed explicitly with `-i`. |
| `roles_path`, `collections_path` | Where Ansible searches for roles and collections. |
| `remote_user` | The SSH user, unless overridden by `ansible_user`. |
| `host_key_checking = True` | Verifies SSH host keys. Disabling it makes man-in-the-middle attacks possible. Never disable it in production. |
| `forks` | The number of hosts handled in parallel. Raise it for large fleets, bounded by CPU and memory on the control node. |
| `gathering = smart` with `fact_caching` | Facts are cached, so repeated runs skip re-gathering within the timeout. |
| `callback_result_format = yaml` | Readable, multi-line task output instead of one-line JSON. |
| `interpreter_python = auto_silent` | Discovers the Python interpreter on each target without printing warnings. |
| `become = False` | Privilege escalation is requested **per play or task**, not globally. This follows least privilege. |
| `pipelining = True` | Runs modules over the existing SSH session, with fewer round trips and a large speedup. It requires that `requiretty` is not set in `sudoers`. |
| `ControlMaster` / `ControlPersist` | SSH connection reuse: one TCP and auth handshake for many tasks. |

Check the effective configuration with `ansible-config dump --only-changed`.

### 3.2 Inventory (YAML format)

```yaml
# inventory/staging/hosts.yml
---
all:
  children:
    web:
      hosts:
        web1.staging.example.com:
        web2.staging.example.com:
          ansible_port: 2222
    db:
      hosts:
        db1.staging.example.com:
          ansible_host: 10.0.2.15
    staging:
      children:
        web:
        db:
  vars:
    ansible_user: ubuntu
```

The same thing in INI format (also common):

```ini
# inventory/staging/hosts.ini
[web]
web1.staging.example.com
web2.staging.example.com ansible_port=2222

[db]
db1.staging.example.com ansible_host=10.0.2.15

[staging:children]
web
db

[staging:vars]
ansible_user=ubuntu

[web:vars]
app_port=8080
```

| Element | Technical explanation |
|---|---|
| `all` | The implicit top group that contains every host. |
| `children` | Nests groups. A host that belongs to `web` is also in `staging` through the child relationship. |
| `hosts` | Hostnames or inventory aliases. The key is the **inventory name** (`inventory_hostname`). |
| `ansible_host` | The real address to connect to. It lets you use friendly aliases such as `db1` while connecting to an IP. |
| `ansible_port`, `ansible_user` | Connection variables set per host or per group. |
| `[group:children]` (INI) | Defines a group of groups. |
| `[group:vars]` (INI) | Variables for every host in that group. |
| Implicit groups | `all` and `ungrouped` always exist. |
| Patterns | `web:db` (union), `web:&staging` (intersection), `all:!db` (exclusion), `web[0]` (first host), `~web\d+` (regex). Used in `hosts:` and `--limit`. |
| Special variables | `inventory_hostname`, `groups` (all groups and members), `group_names` (groups of this host), `hostvars` (variables of any host), `play_hosts`. |
| Do not put variables in the inventory file for large setups | Use `group_vars/` and `host_vars/` directories next to it (section 4.2). |

Inspect it: `ansible-inventory -i inventory/staging --graph` and `--list`.

### 3.3 Ad hoc commands

```bash
ansible web -m ansible.builtin.ping
ansible web -m ansible.builtin.setup -a "filter=ansible_distribution*"
ansible web -b -m ansible.builtin.package -a "name=htop state=present"
ansible web -m ansible.builtin.command -a "uptime"
ansible web -b -m ansible.builtin.service -a "name=nginx state=restarted" --limit web1.staging.example.com
ansible db -m ansible.builtin.copy -a "src=./motd dest=/etc/motd" -b --check --diff
```

| Part | Technical explanation |
|---|---|
| `ansible <pattern>` | One module run against a host pattern. |
| `-m` | The module. `-a` passes its arguments as `key=value` pairs. |
| `-b` | `become`: run with privilege escalation (sudo). |
| `ping` module | Not an ICMP ping. It tests SSH connectivity and a working Python interpreter, and returns `pong`. |
| `setup` | Gathers facts. `filter=` narrows the output. |
| When to use ad hoc | Quick checks and one-off operations (is a host reachable, what is the uptime). Anything repeatable belongs in a playbook. |

### 3.4 Your first playbook

```yaml
# playbooks/first.yml
---
- name: Install and start nginx on web servers
  hosts: web
  become: true

  tasks:
    - name: Install nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Deploy a landing page
      ansible.builtin.copy:
        content: "Hello from {{ inventory_hostname }}\n"
        dest: /var/www/html/index.html
        owner: root
        group: root
        mode: "0644"

    - name: Ensure nginx is enabled and running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

| Part | Technical explanation |
|---|---|
| `---` | YAML document start marker. |
| `- name:` (play level) | A play is a **list item** in the playbook. Its name shows in the output. |
| `hosts: web` | Inventory pattern selecting the target hosts. |
| `become: true` | Escalate privileges (sudo) for all tasks in this play. Set it as narrowly as possible. |
| `tasks:` | An ordered list. Tasks run top to bottom on each host. |
| `ansible.builtin.package` | The FQCN of the generic package module, which picks apt, dnf or yum from the OS. For distro-specific options, use `ansible.builtin.apt` or `ansible.builtin.dnf`. |
| `state: present` | Desired state. Package modules support `present`, `absent`, `latest`. Prefer `present` for reproducibility. `latest` upgrades on every run. |
| `ansible.builtin.copy` | Copies a file or writes literal `content`. Compares checksums, so it reports `changed` only when the content, owner, group or mode differs. |
| `"Hello from {{ inventory_hostname }}"` | **Jinja2** expression, evaluated on the control node before the task runs. |
| `mode: "0644"` | A quoted string. An unquoted `0644` or `644` can be read as the wrong number. |
| `ansible.builtin.service` | Manages services. `state: started` means "running". `enabled: true` means "start at boot". |

Run it:

```bash
ansible-playbook playbooks/first.yml --syntax-check
ansible-playbook playbooks/first.yml --check --diff
ansible-playbook playbooks/first.yml
ansible-playbook playbooks/first.yml          # run it again: everything must say "ok", changed=0
```

Read the recap:

```text
PLAY RECAP *****************************************
web1 : ok=4  changed=2  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

The **second run must show `changed=0`**. If it does not, a task is not idempotent. That is the first thing to debug.

### 3.5 Playbook keywords and where they can appear

| Keyword | Level | Meaning |
|---|---|---|
| `hosts` | play | Target hosts |
| `become`, `become_user`, `become_method` | play, block, task | Privilege escalation |
| `gather_facts` | play | Collect facts first (default `true`). Set `false` when you do not use facts, to save seconds per host. |
| `vars`, `vars_files` | play, block, task | Variables |
| `environment` | play, block, task | Environment variables for the module (proxy settings, `PATH`) |
| `tags` | play, role, block, task | Selection labels |
| `when` | block, task, role (via include) | Condition |
| `serial`, `strategy`, `max_fail_percentage`, `any_errors_fatal` | play | Batching and failure policy |
| `connection`, `remote_user` | play, task | How to connect (`ssh`, `local`, `winrm`) |
| `check_mode`, `diff` | play, block, task | Force or disable check mode |
| `no_log` | task | Hide task arguments and results from output |
| `ignore_errors`, `ignore_unreachable` | task | Continue past failures |

Order inside a play: `pre_tasks`, then handlers triggered by them, then `roles`, then `tasks`, then handlers, then `post_tasks`, then handlers.

---

## 4. Level 2: Variables, facts, conditionals, loops, handlers, templates

### 4.1 Where variables come from

```yaml
# playbooks/vars-demo.yml
---
- name: Variable sources demo
  hosts: web
  gather_facts: true
  vars:
    app_name: shop
    app_ports: [8080, 8081]
    app_limits:
      cpu: 2
      memory_mb: 512
  vars_files:
    - ../vars/common.yml
  vars_prompt:
    - name: release_note
      prompt: "Release note"
      private: false
      default: "none"

  tasks:
    - name: Show different kinds of variables
      ansible.builtin.debug:
        msg:
          - "App {{ app_name }} first port {{ app_ports[0] }}"
          - "Memory {{ app_limits.memory_mb }} MB"
          - "OS {{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }}"
          - "Host {{ inventory_hostname }} in groups {{ group_names }}"

    - name: Read another host's variable
      ansible.builtin.debug:
        msg: "DB address is {{ hostvars[groups['db'][0]]['ansible_host'] }}"
      when: groups['db'] | length > 0
```

| Source | Technical explanation |
|---|---|
| `vars:` | Play-level variables. Maps and lists are allowed. Access nested values with `a.b` or `a['b']`, and list items with `a[0]`. |
| `vars_files:` | Loads variables from files. Paths are relative to the playbook. |
| `vars_prompt:` | Asks the user at start. Use `private: true` for secrets. It does not work under AWX, so use a Survey there. |
| `ansible_facts['distribution']` | **Facts**. Prefer the `ansible_facts[...]` dictionary form to the injected `ansible_distribution` form (the latter is deprecated by default in newer releases). |
| `group_names` | The groups the current host belongs to. |
| `hostvars[...]` | Variables (and cached facts) of **other hosts**. Useful for wiring, such as a web host reading the DB host address. The other host must have been gathered or cached. |
| `groups['db']` | The list of hosts in a group. |
| `debug` with `msg:` list | Prints values. A list prints each item on its own line. |
| `-e` / `--extra-vars` | Highest precedence. Use for run-time overrides such as `-e app_version=1.4.2`, or `-e @vars.json`. |

### 4.2 `group_vars` and `host_vars`

```text
inventory/staging/
├── hosts.yml
├── group_vars/
│   ├── all.yml           # every host
│   ├── web.yml           # hosts in group web
│   └── db/               # a directory: all files inside are loaded
│       ├── main.yml
│       └── vault.yml     # encrypted secrets (section 7.1)
└── host_vars/
    └── web1.staging.example.com.yml     # one host
```

```yaml
# inventory/staging/group_vars/all.yml
---
env: staging
ntp_servers:
  - 0.pool.ntp.org
  - 1.pool.ntp.org
```

```yaml
# inventory/staging/group_vars/web.yml
---
app_port: 8080
app_version: "1.4.2"
nginx_vhosts:
  - name: shop
    server_name: shop.staging.example.com
    upstream_port: "{{ app_port }}"
```

| Item | Technical explanation |
|---|---|
| Automatic loading | Files in `group_vars/<group>` and `host_vars/<host>` next to the inventory (or next to the playbook) are loaded with **no `vars_files` needed**. |
| File or directory | `web.yml` or a `web/` directory with several files. A directory keeps secrets in a separate encrypted file. |
| `all.yml` | Variables for every host. |
| Child overrides parent | A host in `web` and `staging` gets both. If both groups set the same variable, the one from the group **later in alphabetical order wins**, unless you set `ansible_group_priority`. |
| Variables referencing variables | `"{{ app_port }}"` is resolved lazily when used. Always quote a value that **starts with** `{{`, otherwise YAML thinks it is a mapping. |
| Per-environment values | The inventory directory is the environment. Switch environment with `-i inventory/production` and **nothing else changes**. |

### 4.3 Variable precedence (lowest to highest)

When the same variable is defined in several places, the **later** one in this list wins:

| # | Source |
|---|---|
| 1 | Command-line values that are not `-e` (such as `-u`) |
| 2 | **Role `defaults/main.yml`** (the lowest, meant to be overridden) |
| 3–7 | Inventory file or script group vars, then `group_vars/all`, then `group_vars/<group>` (inventory first, then playbook) |
| 8–10 | Inventory host vars, `host_vars/<host>` |
| 11 | Host facts and cached `set_fact` |
| 12–14 | Play `vars`, `vars_prompt`, `vars_files` |
| 15 | **Role `vars/main.yml`** |
| 16 | Block `vars` |
| 17 | Task `vars` |
| 18 | `include_vars` |
| 19 | `set_fact` and `register` |
| 20–21 | Role parameters and `include_role` / `include_tasks` parameters |
| 22 | **Extra vars `-e`** (always wins) |

Practical rules:

- Put **public, overridable settings** in a role's `defaults/main.yml`. Put **internal constants** in `vars/main.yml`.
- Environment values go in `group_vars`. Per-run overrides use `-e`.
- Debug confusion with `ansible -m ansible.builtin.debug -a "var=app_port" web1`, or `ansible-inventory --host web1`.

### 4.4 Conditionals

```yaml
- name: Install the Debian family package
  ansible.builtin.apt:
    name: apache2
    state: present
    update_cache: true
    cache_valid_time: 3600
  when: ansible_facts['os_family'] == "Debian"

- name: Install the RedHat family package
  ansible.builtin.dnf:
    name: httpd
    state: present
  when: ansible_facts['os_family'] == "RedHat"

- name: Restart only in production, on the first web host, when memory is large
  ansible.builtin.service:
    name: nginx
    state: restarted
  when:
    - env == "production"
    - inventory_hostname == groups['web'][0]
    - ansible_facts['memtotal_mb'] | int >= 2048
    - app_feature_flag is defined
    - result is changed

- name: Ask for a value only if not provided
  ansible.builtin.set_fact:
    app_port: 8080
  when: app_port is not defined
```

| Part | Technical explanation |
|---|---|
| `when:` | A raw **Jinja2 expression**. Do **not** wrap it in `{{ }}`. It is evaluated per host. |
| A list under `when` | Items are combined with **AND**. Use `or` inside a single expression for OR. |
| `| int` | Facts and registered values are often **strings**. Convert before numeric comparison. |
| Tests: `is defined`, `is not defined`, `is changed`, `is failed`, `is skipped`, `is succeeded` | Jinja2 tests. `result is changed` checks a registered task result. |
| Operators | `==`, `!=`, `in`, `not in`, `and`, `or`, `not`, `is match('regex')`, `is version('2.0', '>=')`. |
| `os_family` | Groups distributions (`Debian`, `RedHat`). Better than comparing distribution names one by one. |
| A skipped task | Shows `skipping`. Use `when` on `block` to apply a condition to many tasks. |

### 4.5 Loops

```yaml
- name: Install several packages in ONE call
  ansible.builtin.package:
    name:
      - git
      - curl
      - jq
    state: present

- name: Create users from a list of dicts
  ansible.builtin.user:
    name: "{{ item.name }}"
    groups: "{{ item.groups | default(omit) }}"
    shell: "{{ item.shell | default('/bin/bash') }}"
    state: present
  loop:
    - { name: alice, groups: sudo }
    - { name: bob }
    - { name: carol, shell: /usr/sbin/nologin }
  loop_control:
    label: "{{ item.name }}"

- name: Loop over a dictionary
  ansible.builtin.debug:
    msg: "{{ item.key }} -> {{ item.value }}"
  loop: "{{ app_limits | dict2items }}"

- name: Nested loop (every user x every directory)
  ansible.builtin.file:
    path: "/data/{{ item.0 }}/{{ item.1 }}"
    state: directory
    mode: "0750"
  loop: "{{ ['alice', 'bob'] | product(['inbox', 'archive']) | list }}"

- name: Retry until a condition is true
  ansible.builtin.uri:
    url: "http://localhost:{{ app_port }}/health"
    status_code: 200
  register: health
  until: health.status == 200
  retries: 10
  delay: 3
```

| Part | Technical explanation |
|---|---|
| Pass a **list** to `name:` | One package manager transaction instead of a loop of three. Much faster. Do this whenever the module accepts a list. |
| `loop:` | The modern loop keyword. The current element is `item`. (`with_items` and `with_*` are legacy.) |
| List of dictionaries | The most common shape. Access fields with `item.name`. |
| `default(omit)` | If the value is undefined, **omit the parameter entirely** instead of passing an empty value. This is how you make module arguments optional. |
| `loop_control.label` | Prints a short label instead of the whole dict in the output. It keeps logs readable and **hides sensitive fields**. Other options: `loop_var` (rename `item`, needed in nested includes), `index_var`, `pause`. |
| `dict2items` | Turns a dictionary into a list of `{key, value}`, so you can loop over it. `items2dict` does the reverse. |
| `product` | Cartesian product filter, for nested loops. |
| `until` / `retries` / `delay` | A **retry loop** for tasks that need time (health checks, cluster joins). The task repeats until `until` is true or retries run out. |
| `register` | Saves the result in a variable. With `loop`, the registered variable has a `results` list. |

### 4.6 `register`, `changed_when`, `failed_when` (making `command` behave)

```yaml
- name: Check the application version
  ansible.builtin.command: /opt/app/bin/app --version
  register: app_ver
  changed_when: false

- name: Initialise the database only once
  ansible.builtin.command: /opt/app/bin/app db-init
  args:
    creates: /opt/app/.db-initialised
  register: dbinit

- name: Run a script that signals state with its exit code
  ansible.builtin.shell: |
    set -o pipefail
    /opt/app/bin/check-config | grep -q "OK"
  args:
    executable: /bin/bash
  register: cfg
  failed_when: cfg.rc not in [0, 1]
  changed_when: cfg.rc == 1

- name: Use the result
  ansible.builtin.debug:
    msg: "Running {{ app_ver.stdout }}"
  when: app_ver.rc == 0
```

| Part | Technical explanation |
|---|---|
| `command` vs `shell` | `command` runs a program **without a shell** (no pipes, no redirects, no `$VAR`). It is safer. `shell` uses `/bin/sh -c`, so use it only when you need pipes or redirects. Prefer a dedicated module when one exists. |
| Always `changed` | `command` and `shell` always report `changed`. Fix it with `changed_when`, `creates:` / `removes:`, or a prior `stat`. |
| `changed_when: false` | For read-only checks. They then never break the "second run is `changed=0`" rule. |
| `creates:` | The task is **skipped** if that path exists. A cheap way to make a command idempotent. |
| `failed_when` | Redefines failure, for example treating certain exit codes as success. |
| `register` fields | `rc` (exit code), `stdout`, `stdout_lines`, `stderr`, `changed`, `failed`, `skipped`. |
| `set -o pipefail` | In a `shell` pipeline, an error in the first command would otherwise be hidden. Needs `executable: /bin/bash`. |
| Check mode | `command` and `shell` are skipped in `--check` unless `check_mode: false` is set (for read-only commands that you want to run). |

### 4.7 Handlers

```yaml
- name: Configure nginx
  hosts: web
  become: true

  tasks:
    - name: Deploy nginx config
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        mode: "0644"
        validate: nginx -t -c %s
      notify:
        - Reload nginx

    - name: Deploy a vhost
      ansible.builtin.template:
        src: vhost.conf.j2
        dest: /etc/nginx/conf.d/shop.conf
        mode: "0644"
      notify: Reload nginx

    - name: Apply pending handlers now, before the health check
      ansible.builtin.meta: flush_handlers

    - name: Verify nginx answers
      ansible.builtin.uri:
        url: http://localhost/
        status_code: [200, 301]

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded

    - name: Restart nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
      listen: "restart web stack"
```

| Part | Technical explanation |
|---|---|
| Handler | A task that runs **only when notified** by a task that reported `changed`. It is how you restart or reload a service only when its config really changed. |
| `notify:` | A handler name, or a list of names. Matching is by exact **name** (or by `listen` topic). |
| **Runs once** | Even if five tasks notify the same handler, it runs **once**, at the end of the play. |
| Order | Handlers run in the order they are **defined** in the `handlers:` section, not the order of notification. |
| `meta: flush_handlers` | Runs queued handlers immediately. Use it when a later task depends on the service already being reloaded. |
| `listen:` | A topic name. Several handlers can listen to one topic, so one `notify` triggers a group. |
| `validate:` | Runs a command on the **rendered temp file** before it replaces the destination (`%s` is the temp path). A bad config never reaches the live path. |
| Failure | If a play fails **before** the handlers run, notified handlers are skipped. Use `force_handlers: true` on the play to run them anyway. |
| Reload vs restart | `reloaded` applies config without dropping connections. Prefer it when the service supports it. |
| Idempotency tie-in | Config unchanged means no `changed`, so the handler does not fire and there is no unnecessary restart. |

### 4.8 Templates (Jinja2)

`templates/nginx.conf.j2`:

```jinja
{# Managed by Ansible. Manual changes will be overwritten. #}
user www-data;
worker_processes {{ nginx_worker_processes | default('auto') }};

events {
    worker_connections {{ nginx_worker_connections | default(1024) }};
}

http {
    access_log /var/log/nginx/access.log;
{% for vhost in nginx_vhosts %}
    upstream {{ vhost.name }}_app {
{% for host in groups['app'] | default([]) %}
        server {{ hostvars[host]['ansible_host'] | default(host) }}:{{ vhost.upstream_port }};
{% endfor %}
    }
{% endfor %}
    include /etc/nginx/conf.d/*.conf;
}
```

`templates/vhost.conf.j2`:

```jinja
server {
    listen {{ nginx_port | default(80) }};
    server_name {{ item.server_name }};

{% if item.tls | default(false) %}
    listen 443 ssl;
    ssl_certificate     {{ item.cert_path }};
    ssl_certificate_key {{ item.key_path }};
{% endif %}

    location / {
        proxy_pass http://{{ item.name }}_app;
        proxy_set_header Host $host;
    }
}
```

| Syntax | Technical explanation |
|---|---|
| `{{ expr }}` | Prints an expression, with optional filters (`{{ x \| default(1) }}`). |
| `{% ... %}` | A statement: `for`, `if`, `set`, `include`, `macro`. It prints nothing itself. |
| `{# ... #}` | A comment that is not copied to the output. |
| `{% for ... %}` | Loop. Inside: `loop.index`, `loop.first`, `loop.last`. |
| `{% if ... %}` | Conditional output. |
| Rendering location | Templates are rendered on the **control node**, using the variables and facts of the target host, then copied to the target. |
| `template` vs `copy` | `copy` sends a file as is. `template` renders Jinja2 first. `template` supports `validate`, `backup`, and `trim_blocks` (enabled by default in Ansible, so the line after a `{% %}` tag is not left blank). |
| `{{ ansible_managed }}` | A built-in banner variable that is often put at the top of generated files. |
| Whitespace control | `{%-` and `-%}` strip surrounding whitespace. |
| `\| default(x)` | Fallback for undefined variables. `default(x, true)` also replaces **empty** values. |
| `\| mandatory` | Fails with a clear error if the variable is undefined. Use it for required inputs. |
| Keep logic small | Complex logic belongs in variables, filters or `set_fact`, not in templates. |

Preview a rendered template without touching the host:

```bash
ansible web1 -m ansible.builtin.template -a "src=templates/nginx.conf.j2 dest=/tmp/out.conf" --check --diff
```

### 4.9 Frequently used modules

| Area | Modules |
|---|---|
| Packages | `ansible.builtin.package`, `apt`, `dnf`, `yum`, `pip`, `apt_repository`, `rpm_key` |
| Files | `copy`, `template`, `file`, `lineinfile`, `blockinfile`, `replace`, `stat`, `find`, `fetch`, `unarchive`, `get_url`, `synchronize` |
| Services | `service`, `systemd_service` (use `daemon_reload`), `cron`, `reboot`, `wait_for`, `wait_for_connection` |
| Users and access | `user`, `group`, `authorized_key` (`ansible.posix`), `sudoers`-style files with `template` and `validate: visudo -cf %s` |
| Commands | `command`, `shell`, `script`, `raw` (no Python needed) |
| Network and APIs | `uri`, `get_url`, `ansible.posix.firewalld`, `community.general.ufw` |
| Source control | `git` |
| Flow and data | `debug`, `assert`, `fail`, `set_fact`, `include_vars`, `include_tasks`, `import_tasks`, `include_role`, `import_role`, `meta`, `pause`, `add_host`, `group_by` |
| System | `ansible.posix.sysctl`, `ansible.posix.mount`, `ansible.builtin.hostname`, `ansible.builtin.timezone` (`community.general`) |
| Cloud and platforms | `amazon.aws.*`, `azure.azcollection.*`, `google.cloud.*`, `kubernetes.core.k8s`, `community.docker.*`, `community.mysql.*`, `community.postgresql.*` |

Learn the key idempotent file-editing modules well:

```yaml
- name: Ensure one line is present (regex finds the line to replace)
  ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?PermitRootLogin'
    line: 'PermitRootLogin no'
    validate: sshd -t -f %s
  notify: Restart sshd

- name: Manage a block of text between markers
  ansible.builtin.blockinfile:
    path: /etc/hosts
    marker: "# {mark} ANSIBLE MANAGED: app hosts"
    block: |
      10.0.2.15 db1
      10.0.2.16 db2

- name: Check that a path exists
  ansible.builtin.stat:
    path: /etc/app/config.yml
  register: cfg_stat

- name: Fail with a clear message if it does not
  ansible.builtin.assert:
    that:
      - cfg_stat.stat.exists
      - cfg_stat.stat.mode == "0640"
    fail_msg: "/etc/app/config.yml is missing or has the wrong mode"
    success_msg: "Config file looks right"
```

| Part | Technical explanation |
|---|---|
| `lineinfile` | Ensures **one line**. `regexp` finds the existing line to replace. If no line matches, `line` is appended. Without `regexp`, it only checks that the exact line exists. |
| `validate` on sshd | Prevents locking yourself out with a broken `sshd_config`. |
| `blockinfile` | Manages a **multi-line block** between marker comments. Re-running updates the block in place. |
| `stat` | Reads file metadata (`exists`, `mode`, `isdir`, `checksum`) without changing anything. A building block for conditions. |
| `assert` | Validates conditions and **fails early** with a readable message. Use it to check inputs at the start of a play. |

---

## 5. Level 3: Roles and collections

### 5.1 What a role is

A **role** is a directory with a fixed layout that bundles tasks, defaults, templates, files and handlers into a reusable unit. Ansible loads each part from a known path, so you write no `include` lines.

```text
roles/nginx/
├── defaults/main.yml        # public variables, LOWEST precedence (meant to be overridden)
├── vars/main.yml            # internal constants, HIGH precedence
├── tasks/main.yml           # entry point (can include_tasks other files)
├── handlers/main.yml
├── templates/               # *.j2, found by name with template: src=
├── files/                   # static files, found by name with copy: src=
├── meta/
│   ├── main.yml             # metadata and dependencies
│   └── argument_specs.yml   # validates the role's inputs (ansible-core 2.11+)
├── molecule/default/        # tests
└── README.md
```

Create the skeleton: `ansible-galaxy role init roles/nginx`.

### 5.2 A complete role: `nginx`

```yaml
# roles/nginx/defaults/main.yml
---
nginx_port: 80
nginx_worker_processes: auto
nginx_worker_connections: 1024
nginx_vhosts:
  - name: default
    server_name: _
    upstream_port: 8080
nginx_remove_default_site: true
```

```yaml
# roles/nginx/vars/main.yml
---
_nginx_package_names:
  Debian: nginx
  RedHat: nginx
_nginx_conf_dir: /etc/nginx
```

```yaml
# roles/nginx/tasks/main.yml
---
- name: Install nginx
  ansible.builtin.package:
    name: "{{ _nginx_package_names[ansible_facts['os_family']] }}"
    state: present
  tags: [nginx, packages]

- name: Render the main nginx configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: "{{ _nginx_conf_dir }}/nginx.conf"
    owner: root
    group: root
    mode: "0644"
    validate: nginx -t -c %s
  notify: Reload nginx
  tags: [nginx, config]

- name: Render one configuration file per vhost
  ansible.builtin.template:
    src: vhost.conf.j2
    dest: "{{ _nginx_conf_dir }}/conf.d/{{ item.name }}.conf"
    owner: root
    group: root
    mode: "0644"
  loop: "{{ nginx_vhosts }}"
  loop_control:
    label: "{{ item.name }}"
  notify: Reload nginx
  tags: [nginx, config]

- name: Remove the default site
  ansible.builtin.file:
    path: /etc/nginx/sites-enabled/default
    state: absent
  when: nginx_remove_default_site | bool
  notify: Reload nginx
  tags: [nginx, config]

- name: Ensure nginx is enabled and running
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
  tags: [nginx, service]
```

```yaml
# roles/nginx/handlers/main.yml
---
- name: Reload nginx
  ansible.builtin.service:
    name: nginx
    state: reloaded

- name: Restart nginx
  ansible.builtin.service:
    name: nginx
    state: restarted
```

```yaml
# roles/nginx/meta/main.yml
---
galaxy_info:
  author: platform-team
  description: Install and configure nginx as a reverse proxy
  license: MIT
  min_ansible_version: "2.16"
  platforms:
    - name: Ubuntu
      versions: [jammy, noble]
    - name: EL
      versions: ["8", "9"]
dependencies: []
```

```yaml
# roles/nginx/meta/argument_specs.yml
---
argument_specs:
  main:
    short_description: nginx reverse proxy
    options:
      nginx_port:
        type: int
        default: 80
        description: Port that nginx listens on.
      nginx_vhosts:
        type: list
        elements: dict
        required: true
        description: Virtual hosts to render.
        options:
          name:
            type: str
            required: true
          server_name:
            type: str
            required: true
          upstream_port:
            type: int
            required: true
          tls:
            type: bool
            default: false
      nginx_remove_default_site:
        type: bool
        default: true
        description: Delete the distribution's default site.
```

| Part | Technical explanation |
|---|---|
| `defaults/main.yml` | The role's **public interface**. Lowest precedence, so any inventory, play or `-e` variable overrides it. Every tunable value belongs here, with a sane default. |
| `vars/main.yml` | **Internal constants** of the role. Precedence is high, so users cannot override them accidentally. Prefix with `_` to mark them private. |
| Lookup by OS family | `_nginx_package_names[ansible_facts['os_family']]` is a dictionary-based OS switch. It is cleaner than many `when` clauses. |
| `tasks/main.yml` | The entry point. Split big roles into several files and call them with `ansible.builtin.include_tasks`. |
| Names and tags | Each task has a name and tags (`nginx`, `config`, `service`), so `--tags config` re-applies configuration only. |
| `loop` + `template` | Renders one file per vhost from a data list. Adding a site is a **data change**, with no new task. |
| `when: ... \| bool` | Converts strings such as `"true"` and `"yes"` to a real boolean, which matters for values coming from `-e`. |
| `notify` on every config task | Config changes trigger **one** reload at the end. |
| `handlers/main.yml` | Handlers are **global to the play**: the name must be unique across roles, so prefix them if needed. |
| `meta/main.yml` | Galaxy metadata and **role dependencies** (a role listed under `dependencies` runs first). Use dependencies sparingly. They run implicitly and can surprise people. |
| `meta/argument_specs.yml` | **Input validation** for the role: types, required options and defaults are checked before any task runs. A wrong type or a missing `nginx_vhosts` fails immediately with a clear message. |
| Templates and files | `template: src=nginx.conf.j2` resolves to `roles/nginx/templates/nginx.conf.j2` automatically. |

### 5.3 Using roles in a playbook

```yaml
# playbooks/site.yml
---
- name: Baseline for all hosts
  hosts: all
  become: true
  roles:
    - role: common
      tags: [common]

- name: Web tier
  hosts: web
  become: true
  roles:
    - role: nginx
      vars:
        nginx_port: 8080
      tags: [nginx]
    - role: app
      tags: [app]

- name: Database tier
  hosts: db
  become: true
  roles:
    - role: postgresql
      when: env != "development"
```

```yaml
# playbooks/dynamic-role.yml (roles as tasks, chosen at runtime)
---
- name: Include a role conditionally
  hosts: web
  become: true
  tasks:
    - name: Apply the TLS role only when certificates are defined
      ansible.builtin.include_role:
        name: tls
        apply:
          tags: [tls]
      vars:
        tls_domain: "{{ item }}"
      loop: "{{ tls_domains | default([]) }}"
      tags: [tls]
```

| Part | Technical explanation |
|---|---|
| `roles:` | Static list. Roles run before `tasks:` and after `pre_tasks:`. |
| `role:` with `vars:` | **Role parameters**. They have precedence 20, so they beat inventory values. Use for a specific play, not for environment configuration. |
| `tags` on a role | Applies the tag to **every task** inside the role. |
| `when` on a role | Applied to every task in the role. |
| `include_role` | **Dynamic**: processed at run time, so it supports loops, `when` on the include itself, and variable role names. |
| `import_role` | **Static**: processed at parse time, so tags and `--list-tasks` see everything. |
| `apply: tags:` | Tags on `include_*` apply only to the include task. Use `apply` to push them to the included tasks. |

### 5.4 `include_*` versus `import_*`

| | `import_tasks` / `import_role` (static) | `include_tasks` / `include_role` (dynamic) |
|---|---|---|
| Processed | At **playbook parse time** | At **run time**, when reached |
| Loops on the statement | Not allowed | Allowed |
| `when` | Copied to **every** inner task | Evaluated **once** for the include |
| Tags | Apply to all inner tasks | Apply only to the include (use `apply:`) |
| `--list-tasks`, `--start-at-task` | Sees the inner tasks | Does not see them |
| File name from a variable | Not allowed | Allowed |
| Typical use | Fixed structure, splitting a big file | Per-OS files, loops, runtime decisions |

A common pattern, loading OS-specific tasks:

```yaml
- name: Load OS-specific tasks
  ansible.builtin.include_tasks: "{{ ansible_facts['os_family'] | lower }}.yml"
```

### 5.5 Collections

Collections package modules, plugins and roles. Declare them in a file, so the whole team installs the same set.

```yaml
# requirements.yml
---
collections:
  - name: ansible.posix
    version: ">=1.5.4"
  - name: community.general
    version: ">=8.0.0"
  - name: amazon.aws
    version: ">=7.0.0"
  - name: kubernetes.core
    version: ">=3.0.0"
roles:
  - name: geerlingguy.docker
    version: "7.4.1"
```

```bash
ansible-galaxy collection install -r requirements.yml -p collections
ansible-galaxy role install -r requirements.yml -p roles
ansible-galaxy collection list
```

| Part | Technical explanation |
|---|---|
| FQCN `namespace.collection.module` | `amazon.aws.ec2_instance` is the `ec2_instance` module in the `aws` collection of the `amazon` namespace. |
| `ansible-core` vs the `ansible` package | `ansible-core` ships only `ansible.builtin`. The `ansible` community package bundles many collections. Product teams usually install `ansible-core` and pin the exact collections they need in `requirements.yml`. |
| Version pinning | Pin versions, so a collection update never changes behaviour unexpectedly. |
| `-p collections` | Installs into the project, matching `collections_path` in `ansible.cfg`. |
| Playbook-level `collections:` keyword | Lets you use short names. Avoid it. FQCN is clearer and lint-friendly. |
| Private content | Use a private Automation Hub or Git sources (`type: git`) for your internal collections. |

---

## 6. Level 4: Control flow, error handling and rolling deployments

### 6.1 `block`, `rescue`, `always`

```yaml
- name: Upgrade the application with automatic rollback
  hosts: web
  become: true
  tasks:
    - name: Release with rollback on failure
      block:
        - name: Remember the current release
          ansible.builtin.command: readlink -f /opt/app/current
          register: previous_release
          changed_when: false

        - name: Switch to the new release
          ansible.builtin.file:
            src: "/opt/app/releases/{{ app_version }}"
            dest: /opt/app/current
            state: link

        - name: Restart the application
          ansible.builtin.service:
            name: app
            state: restarted

        - name: Verify health
          ansible.builtin.uri:
            url: "http://localhost:{{ app_port }}/health"
            status_code: 200
          register: health
          until: health.status == 200
          retries: 10
          delay: 3

      rescue:
        - name: Roll back to the previous release
          ansible.builtin.file:
            src: "{{ previous_release.stdout }}"
            dest: /opt/app/current
            state: link
          when: previous_release.stdout is defined

        - name: Restart the previous version
          ansible.builtin.service:
            name: app
            state: restarted

        - name: Fail the host so the play records it
          ansible.builtin.fail:
            msg: "Release {{ app_version }} failed; rolled back to {{ previous_release.stdout | default('unknown') }}"

      always:
        - name: Record the attempt
          ansible.builtin.lineinfile:
            path: /var/log/app-deploys.log
            line: "{{ ansible_date_time.iso8601 }} {{ app_version }} attempted on {{ inventory_hostname }}"
            create: true
            mode: "0644"
```

| Part | Technical explanation |
|---|---|
| `block:` | Groups tasks so they share keywords (`when`, `become`, `tags`) and error handling. |
| `rescue:` | Runs **only if a task in the block failed**. Equivalent to `catch`. After a successful rescue the host continues and counts as `rescued`, not failed. |
| `always:` | Runs **no matter what**, like `finally`. Use it for cleanup and audit records. |
| Re-failing in `rescue` | A successful rescue hides the failure. If the deployment must still be reported as failed, call `ansible.builtin.fail` at the end of `rescue` (and use `max_fail_percentage`). |
| `previous_release` guard | If the very first task failed, the variable would not exist. Guard with `is defined`. |
| Idempotency | Rollback by switching a **symlink** is atomic and cheap. See the release layout in section 8.6. |

### 6.2 Failure policy and error keywords

```yaml
- name: Tolerate a failing optional task
  ansible.builtin.command: /opt/app/bin/warm-cache
  register: warm
  ignore_errors: true
  changed_when: false

- name: Make a task fail based on its output
  ansible.builtin.command: /opt/app/bin/status
  register: status
  failed_when: "'DEGRADED' in status.stdout"
  changed_when: false

- name: Continue even if a host is unreachable
  ansible.builtin.ping:
  ignore_unreachable: true

- name: Stop the entire play on the first failure on any host
  hosts: db
  any_errors_fatal: true
  tasks: []
```

| Keyword | Technical explanation |
|---|---|
| `ignore_errors: true` | Task failure does not stop the host. It still shows as failed in output. Prefer `failed_when` for a precise rule. |
| `failed_when` / `changed_when` | Override result evaluation with a condition on the registered variable. A list is ANDed. |
| `ignore_unreachable` | Continues when the SSH connection fails, instead of dropping the host. |
| `any_errors_fatal: true` | If one host fails, **all hosts** stop after the current task. Use for cluster-wide, all-or-nothing operations such as a schema migration. |
| `max_fail_percentage` | Abort the play if more than this share of hosts in a batch fails. Works with `serial`. |
| `force_handlers: true` | Run notified handlers even when the play fails. |
| `meta: clear_host_errors`, `meta: end_host`, `meta: end_play` | Fine-grained control over play execution. |

### 6.3 Rolling deployments: `serial`, `delegate_to`, `run_once`

```yaml
# playbooks/deploy.yml
---
- name: Rolling release of the web application
  hosts: web
  become: true
  serial:
    - 1
    - "25%"
    - "100%"
  max_fail_percentage: 20
  any_errors_fatal: false

  vars:
    lb_api: https://lb.example.com/api/pools/web

  pre_tasks:
    - name: Take the host out of the load balancer
      ansible.builtin.uri:
        url: "{{ lb_api }}/members/{{ inventory_hostname }}/drain"
        method: POST
        headers:
          Authorization: "Bearer {{ lb_token }}"
        status_code: [200, 204]
      delegate_to: localhost
      become: false
      no_log: true

    - name: Wait for connections to drain
      ansible.builtin.wait_for:
        timeout: 15

  roles:
    - role: app

  post_tasks:
    - name: Wait until the app answers its health check
      ansible.builtin.uri:
        url: "http://{{ ansible_host | default(inventory_hostname) }}:{{ app_port }}/health"
        status_code: 200
      register: health
      until: health.status == 200
      retries: 20
      delay: 5
      delegate_to: localhost
      become: false

    - name: Put the host back into the load balancer
      ansible.builtin.uri:
        url: "{{ lb_api }}/members/{{ inventory_hostname }}/enable"
        method: POST
        headers:
          Authorization: "Bearer {{ lb_token }}"
        status_code: [200, 204]
      delegate_to: localhost
      become: false
      no_log: true

    - name: Send one notification for the whole batch
      ansible.builtin.debug:
        msg: "Batch finished: {{ ansible_play_batch | join(', ') }}"
      run_once: true
```

| Part | Technical explanation |
|---|---|
| `serial:` | Processes hosts in **batches**. The full play (pre_tasks, roles, tasks, post_tasks, handlers) completes for one batch before the next batch starts. A list means **growing batches**: first one host (a canary), then 25 percent, then everything left. |
| Canary | The first batch of 1 acts as a smoke test. If it fails, the rest never run. |
| `max_fail_percentage: 20` | If more than 20 percent of a batch fails, the whole play aborts. Without this, `serial` alone keeps going. |
| `pre_tasks` / `post_tasks` | Run before and after roles, in the same batch. Handlers notified by them run right after. |
| `delegate_to: localhost` | Runs the task on **another host** (here the control node) but with the variables of the **current** host. Used for load balancer APIs, DNS and health checks. |
| `become: false` on delegated tasks | The privilege escalation of the play would otherwise try to sudo on the control node. |
| `no_log: true` | Hides arguments and results (the bearer token would otherwise appear in logs). Also hides useful errors, so use it only where needed. |
| `until` / `retries` | The health check retries for about 100 seconds before the host is failed. |
| `run_once: true` | Runs the task on **one host only** (the first in the batch). Good for notifications, DB migrations, and registering a cluster. |
| `ansible_play_batch` | The hosts of the current batch. `ansible_play_hosts` is every host still in the play. |
| Why this is safe | A broken release affects one host. The LB never sees an unhealthy host. The run stops by itself when failures cross a threshold. |

### 6.4 Strategies, throttle and order

```yaml
- name: Collect information as fast as possible
  hosts: all
  strategy: free            # hosts proceed independently; do not wait for each task on others
  gather_facts: false
  tasks:
    - name: Check disk usage
      ansible.builtin.command: df -P /
      register: df
      changed_when: false

    - name: Hit a rate-limited API, at most 2 hosts at a time
      ansible.builtin.uri:
        url: https://inventory.example.com/register
        method: POST
      throttle: 2
```

| Setting | Technical explanation |
|---|---|
| `strategy: linear` (default) | All hosts finish a task before any host starts the next. Easy to reason about. |
| `strategy: free` | Each host runs ahead as fast as it can. Faster when hosts are heterogeneous. Do not use when tasks depend on other hosts' state. |
| `strategy: host_pinned` | Like free, but a host keeps its worker until the play ends for it. |
| `forks` | Total parallel workers across the play. |
| `throttle: N` | Caps concurrency for **one task** (rate-limited APIs, shared resources). |
| `order: sorted \| reverse_sorted \| shuffle \| inventory` | Order in which hosts are processed. `shuffle` spreads risk. |

### 6.5 Long-running tasks: `async` and `poll`

```yaml
- name: Start a long database backup without holding the SSH session
  ansible.builtin.command: /usr/local/bin/backup-db --full
  async: 3600           # allow up to 1 hour
  poll: 0               # do not wait; return a job id immediately
  register: backup_job
  changed_when: true

- name: Do other things meanwhile
  ansible.builtin.debug:
    msg: "Backup is running in the background"

- name: Wait for the backup to finish
  ansible.builtin.async_status:
    jid: "{{ backup_job.ansible_job_id }}"
  register: backup_result
  until: backup_result.finished
  retries: 120
  delay: 30
```

| Part | Technical explanation |
|---|---|
| `async: N` | The maximum run time in seconds. The task runs detached on the target. |
| `poll: 0` | **Fire and forget**: do not poll. Returns `ansible_job_id`. |
| `poll: N` (N > 0) | Ansible checks every N seconds and the task blocks until complete. It avoids SSH timeouts for tasks that run for minutes. |
| `async_status` | Queries the job and returns `finished`. Combine with `until` / `retries`. |
| Use case | Long package upgrades, backups, parallel operations on one host, reboots that exceed the SSH timeout. |

### 6.6 Waiting and rebooting safely

```yaml
- name: Apply OS updates and reboot only when required
  hosts: web
  become: true
  serial: 1
  tasks:
    - name: Upgrade all packages
      ansible.builtin.apt:
        upgrade: dist
        update_cache: true
      when: ansible_facts['os_family'] == "Debian"

    - name: Check whether a reboot is required
      ansible.builtin.stat:
        path: /var/run/reboot-required
      register: reboot_required

    - name: Reboot and wait for the host to return
      ansible.builtin.reboot:
        reboot_timeout: 600
        post_reboot_delay: 10
        test_command: systemctl is-system-running --wait
      when: reboot_required.stat.exists

    - name: Wait for the port
      ansible.builtin.wait_for:
        port: 22
        timeout: 120
```

| Part | Technical explanation |
|---|---|
| `serial: 1` | Reboot one host at a time. |
| `stat` + condition | Reboot only when needed. Do not reboot on every run. |
| `ansible.builtin.reboot` | Reboots, waits for SSH to come back, and runs `test_command` to confirm the system is up. It handles the connection loss for you. |
| `wait_for` | Waits for a port, a file, a string in a file, or a drained connection set. |

### 6.7 Tags, check mode, `--diff`, `--start-at-task`

```yaml
- name: Always run the safety check
  ansible.builtin.assert:
    that: env in ['staging', 'production']
  tags: [always]

- name: Dangerous cleanup
  ansible.builtin.command: /opt/app/bin/purge-old-data
  tags: [never, purge]

- name: Read-only status command that also runs in check mode
  ansible.builtin.command: /opt/app/bin/status
  check_mode: false
  changed_when: false
  register: status
```

| Setting | Technical explanation |
|---|---|
| Tag `always` | The task runs **every time**, even with `--tags` selecting others (unless `--skip-tags always`). Good for input validation. |
| Tag `never` | The task runs **only** when explicitly selected (`--tags purge`). A safe default for dangerous tasks. |
| `check_mode: false` | The task runs even under `--check` (for read-only commands whose output later tasks need). `check_mode: true` forces a dry run for one task. |
| `--list-tasks`, `--list-tags` | Preview what will run. |

---

## 7. Level 5: Secrets, dynamic inventory, lookups and Jinja2 power tools

### 7.1 Ansible Vault

```bash
# create or encrypt a file
ansible-vault create --vault-id prod@prompt inventory/production/group_vars/all/vault.yml
ansible-vault encrypt --vault-id prod@prompt inventory/production/group_vars/all/vault.yml
ansible-vault edit    --vault-id prod@~/.vault_pass_prod inventory/production/group_vars/all/vault.yml
ansible-vault view    inventory/production/group_vars/all/vault.yml
ansible-vault rekey   inventory/production/group_vars/all/vault.yml     # change the password

# encrypt just one value, to paste into a plain vars file
ansible-vault encrypt_string --vault-id prod@prompt 's3cr3t-value' --name 'vault_db_password'

# run with the password
ansible-playbook playbooks/site.yml -i inventory/production --vault-id prod@~/.vault_pass_prod
ansible-playbook playbooks/site.yml --ask-vault-pass
```

```yaml
# inventory/production/group_vars/all/vault.yml  (this file is ENCRYPTED on disk; shown decrypted)
---
vault_db_password: "s3cr3t-value"
vault_api_token: "tok_abc123"
```

```yaml
# inventory/production/group_vars/all/vars.yml  (plain text, safe to review in pull requests)
---
db_password: "{{ vault_db_password }}"
api_token: "{{ vault_api_token }}"
```

```yaml
# a task that handles a secret
- name: Create the database user
  community.postgresql.postgresql_user:
    name: app
    password: "{{ db_password }}"
    state: present
  no_log: true
```

| Part | Technical explanation |
|---|---|
| What Vault does | Encrypts files or single values with AES-256, so secrets can live in Git. Ansible decrypts them **in memory** at run time. |
| `--vault-id label@source` | A label (`prod`, `staging`) plus where the password comes from (`prompt`, a file, or an executable script that fetches it from a secret manager). Labels let you use **different passwords per environment**. |
| `encrypt_string` | Produces an inline `!vault` value for a single variable. Handy, but full-file encryption is easier to rotate and review. |
| **`vault_` prefix pattern** | Real values live in the encrypted `vault.yml` under `vault_*` names. A plain `vars.yml` maps `db_password: "{{ vault_db_password }}"`. Reviewers can still `grep` for where `db_password` is used, and see which variables are secret, without decrypting. |
| `no_log: true` | Prevents the secret from appearing in task output, `-v` output and logs. Without it, `--diff` and `-vvv` can leak it. |
| Password files | Never commit them. In CI, inject them from the CI secret store. A password-script (executable) can pull from AWS Secrets Manager or HashiCorp Vault. |
| `vault_identity_list` in `ansible.cfg` | Lists `label@source` entries, so you do not repeat `--vault-id` on every run. |
| Vault vs external secrets | Vault suits small teams. At scale, use a secret manager with lookups (`community.hashi_vault.hashi_vault`, `amazon.aws.aws_secret`, `amazon.aws.aws_ssm`), so secrets are never stored in the repository at all. |
| Rotation | `ansible-vault rekey` for the vault password. Rotate the underlying secrets separately. |

### 7.2 Dynamic inventory (AWS EC2 example)

```yaml
# inventory/aws_ec2.yml      (the file name MUST end in aws_ec2.yml)
---
plugin: amazon.aws.aws_ec2
regions:
  - ap-south-1
filters:
  instance-state-name: running
  tag:Environment: production
keyed_groups:
  - key: tags.Role
    prefix: role
  - key: placement.availability_zone
    prefix: az
hostnames:
  - tag:Name
  - private-ip-address
compose:
  ansible_host: private_ip_address
  env: tags.Environment
cache: true
cache_plugin: jsonfile
cache_connection: .cache/inventory
cache_timeout: 300
```

```bash
ansible-inventory -i inventory/aws_ec2.yml --graph
ansible role_web -i inventory/aws_ec2.yml -m ansible.builtin.ping
```

| Part | Technical explanation |
|---|---|
| Inventory plugin | Builds the inventory from an API at run time. Static files go stale in a cloud with autoscaling. |
| `plugin:` | The plugin FQCN. Requires the `amazon.aws` collection and `boto3`/`botocore` on the control node. Credentials come from the usual AWS chain (environment, profile, role). |
| `filters` | Server-side filtering using EC2 API filter names. |
| `keyed_groups` | Creates groups from instance attributes. A tag `Role=web` becomes group `role_web`, so playbooks can say `hosts: role_web`. **Tags drive the structure.** |
| `hostnames` | Which attribute becomes the inventory name. The list gives fallbacks. |
| `compose` | Sets host variables from instance data. Here, connect through the **private IP**. |
| `cache` | Avoids calling the API on every command. |
| Other sources | `azure.azcollection.azure_rm`, `google.cloud.gcp_compute`, `kubernetes.core.k8s`, `community.vmware.vmware_vm_inventory`, `netbox.netbox.nb_inventory`, or a script. |
| Mixing | You can pass several sources: `-i inventory/static -i inventory/aws_ec2.yml`, or point `-i` at a directory containing both. |

### 7.3 Lookups

```yaml
- name: Use lookups
  ansible.builtin.debug:
    msg:
      - "Home is {{ lookup('ansible.builtin.env', 'HOME') }}"
      - "Key is {{ lookup('ansible.builtin.file', 'files/id_ed25519.pub') }}"
      - "Generated: {{ lookup('ansible.builtin.password', '/tmp/db.pass length=24 chars=ascii_letters,digits') }}"
      - "From SSM: {{ lookup('amazon.aws.aws_ssm', '/prod/app/api_token', region='ap-south-1') }}"
      - "Today: {{ lookup('ansible.builtin.pipe', 'date +%F') }}"
```

| Part | Technical explanation |
|---|---|
| Lookup | A plugin that reads external data **on the control node** (not on the target). Paths are relative to the playbook or role. |
| `file`, `env`, `pipe`, `password`, `template`, `url`, `first_found` | Common built-ins. `first_found` picks the first existing file, which is useful for per-OS overrides. |
| `password` | Generates a random password and **stores it in a file**, so later runs return the same value (idempotent). |
| `query` vs `lookup` | `lookup` returns a comma-joined string. `query('...')` always returns a **list**. Use `query` with `loop`. |
| Secret-manager lookups | Fetch secrets at run time so nothing sensitive is stored in Git. Remember that the registered result lives in memory and might appear in output, so use `no_log`. |

### 7.4 Jinja2 filters you must know

```yaml
# playbooks/filters-demo.yml
---
- name: Filter demonstrations
  hosts: localhost
  gather_facts: false
  vars:
    servers:
      - { name: web1, port: 80, role: web }
      - { name: web2, port: 8080, role: web }
      - { name: db1, port: 5432, role: db }
    defaults: { timeout: 30, retries: 3 }
    overrides: { timeout: 60 }
    raw_text: "  Hello World  "
    csv_value: "a,b,c"
    ver: "1.10.2"
  tasks:
    - name: Show results
      ansible.builtin.debug:
        msg:
          - "default: {{ missing_var | default('fallback') }}"
          - "names: {{ servers | map(attribute='name') | list }}"
          - "web only: {{ servers | selectattr('role', 'equalto', 'web') | map(attribute='name') | list }}"
          - "not db: {{ servers | rejectattr('role', 'equalto', 'db') | map(attribute='name') | list }}"
          - "ports sum: {{ servers | map(attribute='port') | sum }}"
          - "max port: {{ servers | map(attribute='port') | max }}"
          - "merged: {{ defaults | combine(overrides) }}"
          - "to dict: {{ servers | items2dict(key_name='name', value_name='port') }}"
          - "grouped: {{ servers | groupby('role') | map('first') | list }}"
          - "split/join: {{ csv_value.split(',') | join(' | ') }}"
          - "regex: {{ 'web-042' | regex_replace('^web-0*', 'w') }}"
          - "upper/trim: {{ raw_text | trim | upper }}"
          - "unique: {{ [3, 1, 3, 2] | unique | sort }}"
          - "intersect: {{ [1, 2, 3] | intersect([2, 3, 4]) }}"
          - "difference: {{ [1, 2, 3] | difference([2]) }}"
          - "bool: {{ 'yes' | bool }}"
          - "int math: {{ ('8' | int) * 2 }}"
          - "version check: {{ ver is version('1.9', '>=') }}"
          - "json: {{ {'a': 1, 'b': [1, 2]} | to_json }}"
          - "yaml: {{ {'a': 1} | to_nice_yaml | trim }}"
          - "b64: {{ 'hello' | b64encode }}"
          - "hash: {{ 'hello' | hash('sha256') | truncate(12, True, '') }}"
          - "quote: {{ \"it's\" | quote }}"
          - "basename: {{ '/etc/nginx/nginx.conf' | basename }}"
          - "ternary: {{ (servers | length > 2) | ternary('large', 'small') }}"
```

| Filter or test | Technical explanation |
|---|---|
| `default(v)` / `default(v, true)` | Fallback when undefined (or also when empty/false with `true`). `omit` drops a module parameter. |
| `map(attribute='x')` | Extracts a field from each item of a list. Add `\| list` to materialise it. |
| `selectattr` / `rejectattr` | Keeps or drops items by a test on an attribute (`equalto`, `in`, `match`, `defined`). |
| `combine` | Merges dictionaries (right wins). `recursive=True` merges nested dictionaries. The standard way to layer defaults and overrides. |
| `items2dict` / `dict2items` | Convert between list-of-pairs and dictionary. |
| `groupby` | Groups a list by an attribute. |
| `regex_replace`, `regex_search`, `regex_findall` | Regular expressions on strings. |
| `unique`, `intersect`, `difference`, `union`, `product`, `flatten`, `zip` | Set and list operations. |
| `bool`, `int`, `float`, `string` | Type conversion. Registered values and `-e` values are often strings. |
| `is version(...)` | Semantic version comparison, the correct way to compare versions (string comparison is wrong: `"1.10" < "1.9"`). |
| `to_json`, `to_nice_json`, `to_yaml`, `to_nice_yaml`, `from_json`, `from_yaml` | Serialisation. Use `to_nice_yaml` to render config files from data structures. |
| `b64encode`, `hash`, `password_hash`, `quote` | Encoding, hashing, `/etc/shadow` hashes and **shell-safe quoting** (use `quote` whenever a variable goes into a `shell` command). |
| `ternary` | Inline if/else for a boolean. |
| `json_query` | JMESPath queries (needs `jmespath` on the control node). |
| `ipaddr`, `ipv4`, `ipmath` | Network address handling (`ansible.utils` collection, needs `netaddr`). |

---

## 8. Level 6: Advanced techniques

### 8.1 A custom filter plugin

Put it next to the playbook in `filter_plugins/` (or in a role, or a collection).

```python
# filter_plugins/acme_filters.py
from __future__ import annotations

from ansible.errors import AnsibleFilterError


def to_env_lines(data, prefix=""):
    """Turn {'port': 80, 'debug': True} into ['APP_PORT=80', 'APP_DEBUG=true']."""
    if not isinstance(data, dict):
        raise AnsibleFilterError(f"to_env_lines expects a dict, got {type(data).__name__}")
    lines = []
    for key in sorted(data):
        value = data[key]
        if isinstance(value, bool):
            value = str(value).lower()
        lines.append(f"{prefix}{str(key).upper()}={value}")
    return lines


class FilterModule:
    """Ansible discovers filters through this class."""

    def filters(self):
        return {"to_env_lines": to_env_lines}
```

```yaml
- name: Use the custom filter
  ansible.builtin.copy:
    content: "{{ app_settings | acme_filters.to_env_lines('APP_') | join('\n') }}\n"
    dest: /etc/app/app.env
    mode: "0640"
```

> In a standalone `filter_plugins/` directory the filter is called by its plain name: `app_settings | to_env_lines('APP_')`. The `namespace.collection.filter` form is for filters shipped in a collection.

| Part | Technical explanation |
|---|---|
| Plugins run on the control node | Filters transform data while the template is rendered. They never run on the target. |
| `FilterModule.filters()` | The discovery hook. Return a dictionary of `name: callable`. |
| `AnsibleFilterError` | Fails the task with a clean message instead of a stack trace. |
| Why write one | Complex data reshaping is unreadable in Jinja2. A tested Python function is easier to maintain. |
| Other plugin types | `lookup_plugins/`, `callback_plugins/`, `action_plugins/`, `inventory_plugins/`, `test_plugins/`. |

### 8.2 A custom module

Write a module when no existing one fits and `command` would be non-idempotent. It runs **on the target**, so it can only use what is installed there (Python plus `ansible.module_utils`).

```python
# library/kv_file.py
#!/usr/bin/python
from __future__ import annotations

DOCUMENTATION = r"""
---
module: kv_file
short_description: Manage key=value entries in a simple settings file
description:
  - Ensures that a key has the given value, or is absent, in a C(key=value) file.
options:
  path:
    description: File to manage.
    type: path
    required: true
  key:
    description: Setting name.
    type: str
    required: true
  value:
    description: Setting value (required when I(state=present)).
    type: str
  state:
    description: Whether the key should exist.
    type: str
    choices: [present, absent]
    default: present
author:
  - Platform Team
"""

EXAMPLES = r"""
- name: Set the log level
  kv_file:
    path: /etc/app/app.conf
    key: log_level
    value: info
"""

RETURN = r"""
changed_keys:
  description: Keys that were modified.
  type: list
  returned: always
"""

import os

from ansible.module_utils.basic import AnsibleModule


def read_lines(path):
    if not os.path.exists(path):
        return []
    with open(path, encoding="utf-8") as fh:
        return fh.read().splitlines()


def main():
    module = AnsibleModule(
        argument_spec=dict(
            path=dict(type="path", required=True),
            key=dict(type="str", required=True),
            value=dict(type="str"),
            state=dict(type="str", default="present", choices=["present", "absent"]),
        ),
        required_if=[("state", "present", ["value"])],
        supports_check_mode=True,
    )
    path = module.params["path"]
    key = module.params["key"]
    state = module.params["state"]

    before = read_lines(path)
    after = [line for line in before if not line.startswith(f"{key}=")]
    if state == "present":
        after.append(f"{key}={module.params['value']}")
    after.sort()
    before_sorted = sorted(before)
    changed = after != before_sorted

    if changed and not module.check_mode:
        tmp = f"{path}.tmp-ansible"
        with open(tmp, "w", encoding="utf-8") as fh:
            fh.write("\n".join(after) + ("\n" if after else ""))
        module.atomic_move(tmp, path)

    module.exit_json(
        changed=changed,
        changed_keys=[key] if changed else [],
        diff={"before": "\n".join(before_sorted) + "\n", "after": "\n".join(after) + "\n"},
    )


if __name__ == "__main__":
    main()
```

| Part | Technical explanation |
|---|---|
| `library/` directory | Modules next to the playbook (or in a role's `library/`) are found automatically. For distribution, put them in a collection. |
| `DOCUMENTATION`, `EXAMPLES`, `RETURN` | YAML strings that `ansible-doc` and `ansible-test sanity` read. Real modules **must** have them. |
| `AnsibleModule(argument_spec=...)` | Declares and **validates** parameters: types, `required`, `choices`, `default`. Bad input fails before your code runs. |
| `required_if` | Cross-parameter rules. Here, `value` is mandatory when `state=present`. Also `mutually_exclusive`, `required_together`, `required_one_of`. |
| `supports_check_mode=True` | The module promises to **make no change** when `module.check_mode` is true. You must honour it. |
| Compute `changed` first | Compare the current and desired state, and write only if different. **This is what makes a module idempotent.** |
| `module.atomic_move` | Writes the file atomically (temp file plus rename) and preserves SELinux context and permissions. |
| `module.exit_json(changed=..., ...)` | Returns JSON to Ansible. Extra keys become part of the registered result. |
| `diff=` | Shows up under `--diff`. |
| `module.fail_json(msg=...)` | Reports failure (not used here because argument errors are handled for us). Never `raise` or `sys.exit`. |

### 8.3 Reusable data-driven patterns

```yaml
# Compose a final variable from layers (data merging)
- name: Layer defaults, environment and host overrides
  ansible.builtin.set_fact:
    app_config: >-
      {{ app_defaults
         | combine(app_env_overrides | default({}), recursive=True)
         | combine(app_host_overrides | default({}), recursive=True) }}

# Build a list from facts
- name: Collect all IPv4 addresses of the web group
  ansible.builtin.set_fact:
    web_ips: "{{ groups['web'] | map('extract', hostvars, ['ansible_host']) | list }}"

# Generate a config file from a dict
- name: Render settings as YAML
  ansible.builtin.copy:
    content: "{{ app_config | to_nice_yaml(indent=2) }}"
    dest: /etc/app/config.yml
    mode: "0640"

# Create dynamic groups at runtime
- name: Group hosts by OS family
  ansible.builtin.group_by:
    key: "os_{{ ansible_facts['os_family'] }}"

# Register a new host at runtime (for example a freshly created VM)
- name: Add the new instance to the inventory
  ansible.builtin.add_host:
    name: "{{ new_ip }}"
    groups: [web, new]
    ansible_user: ubuntu
```

| Part | Technical explanation |
|---|---|
| `combine(..., recursive=True)` | Deep merge. Without `recursive`, a nested dict is replaced as a whole. |
| `>-` | YAML folded scalar that strips the trailing newline. It lets a long Jinja2 expression span lines. |
| `extract` | `map('extract', hostvars, ['ansible_host'])` looks each hostname up in `hostvars`, then reads a key. A compact way to collect an attribute from many hosts. |
| `set_fact` | Creates a variable at run time for the current host. It has **high precedence** (19) and persists for the rest of the run (and in the fact cache). |
| `group_by` | Builds groups from facts during the run. A later play can target `hosts: os_Debian`. |
| `add_host` | Adds a host to the in-memory inventory. This is how provisioning plays (create VM) hand over to configuration plays (configure VM). |

### 8.4 Cloud and Kubernetes automation

```yaml
- name: Provision EC2 instances (idempotent through exact_count and tags)
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Ensure three web instances exist
      amazon.aws.ec2_instance:
        name: "web-{{ item }}"
        region: ap-south-1
        instance_type: t3.small
        image_id: "{{ ami_id }}"
        vpc_subnet_id: "{{ subnet_id }}"
        security_group: web-sg
        tags:
          Role: web
          Environment: "{{ env }}"
        wait: true
        state: running
      loop: [1, 2, 3]
      register: created

- name: Deploy to Kubernetes
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Apply a deployment from a template
      kubernetes.core.k8s:
        state: present
        template: deployment.yml.j2
        namespace: shop
        wait: true
        wait_timeout: 300

    - name: Read pods
      kubernetes.core.k8s_info:
        kind: Pod
        namespace: shop
        label_selectors:
          - app=shop
      register: pods
```

| Part | Technical explanation |
|---|---|
| Cloud modules | Run on **localhost** (they call the cloud API), with `gather_facts: false` because there is nothing to gather. |
| Identity by name or tag | `ec2_instance` finds an existing instance by `name`, so a re-run creates nothing. **Idempotency depends on a stable identity.** |
| `wait: true` | The module waits until the state is reached. |
| `kubernetes.core.k8s` | Applies manifests declaratively (like `kubectl apply`) and is idempotent. `template:` renders Jinja2 first. `wait` waits for rollout. |
| `k8s_info` | Reads resources with no changes. |
| Ansible vs Terraform | Terraform is best for **creating and tracking infrastructure** (state file, plan). Ansible is best for **configuring what runs on it** and for orchestration. They are often combined: Terraform provisions, then Ansible configures from a dynamic inventory. |
| Ansible vs Helm/Kubernetes operators | For application config inside the cluster, native Kubernetes tools are usually better. Use Ansible for cluster bootstrap and glue. |

### 8.5 Idempotency patterns for awkward tasks

| Problem | Pattern |
|---|---|
| A script has no "already done" check | `args: creates: /path/marker`, and let the script create the marker |
| Output decides `changed` | `register` then `changed_when: "'created' in out.stdout"` |
| Read-only query | `changed_when: false` and `check_mode: false` |
| Download only when the version changed | `get_url` with `checksum:`, which skips an identical file |
| Edit a config with a shell `sed` | Use `lineinfile`, `replace`, `blockinfile`, or better a `template` of the whole file |
| Run once per cluster | `run_once: true`, plus a marker or an API check |
| Different result on each run (timestamps) | Remove them from templates. They cause permanent `changed`. |
| Mutable `latest` | Pin versions (`name: nginx=1.24.*` or a variable) and upgrade through a reviewed change |

### 8.6 Release layout with atomic switch and rollback

```text
/opt/app/
├── releases/
│   ├── 1.4.1/
│   └── 1.4.2/
├── shared/            # persistent config, uploads
└── current -> releases/1.4.2      # a symlink; switching it is atomic
```

```yaml
# roles/app/tasks/main.yml
---
- name: Validate inputs
  ansible.builtin.assert:
    that:
      - app_version is defined
      - app_artifact_sha256 | length == 64
    fail_msg: "Set app_version and app_artifact_sha256"
  tags: [always]

- name: Create the service account
  ansible.builtin.user:
    name: "{{ app_user }}"
    system: true
    shell: /usr/sbin/nologin
    create_home: false

- name: Create the release directories
  ansible.builtin.file:
    path: "{{ item }}"
    state: directory
    owner: "{{ app_user }}"
    group: "{{ app_user }}"
    mode: "0755"
  loop:
    - "{{ app_home }}"
    - "{{ app_home }}/releases"
    - "{{ app_home }}/releases/{{ app_version }}"

- name: Download the release artifact (verified by checksum)
  ansible.builtin.get_url:
    url: "{{ app_artifact_url }}/app-{{ app_version }}.tar.gz"
    dest: "/tmp/app-{{ app_version }}.tar.gz"
    checksum: "sha256:{{ app_artifact_sha256 }}"
    mode: "0644"

- name: Unpack the release
  ansible.builtin.unarchive:
    src: "/tmp/app-{{ app_version }}.tar.gz"
    dest: "{{ app_home }}/releases/{{ app_version }}"
    remote_src: true
    owner: "{{ app_user }}"
    group: "{{ app_user }}"
    creates: "{{ app_home }}/releases/{{ app_version }}/bin"

- name: Render the service unit
  ansible.builtin.template:
    src: app.service.j2
    dest: /etc/systemd/system/app.service
    mode: "0644"
  notify:
    - Reload systemd
    - Restart app

- name: Point current at the new release
  ansible.builtin.file:
    src: "{{ app_home }}/releases/{{ app_version }}"
    dest: "{{ app_home }}/current"
    state: link
  notify: Restart app

- name: Keep only the five newest releases
  ansible.builtin.shell: |
    set -o pipefail
    ls -1dt {{ app_home | quote }}/releases/* | tail -n +6 | xargs -r rm -rf
  args:
    executable: /bin/bash
  register: prune
  changed_when: false

- name: Make sure the service is enabled and running
  ansible.builtin.systemd_service:
    name: app
    enabled: true
    state: started
```

```yaml
# roles/app/handlers/main.yml
---
- name: Reload systemd
  ansible.builtin.systemd_service:
    daemon_reload: true

- name: Restart app
  ansible.builtin.systemd_service:
    name: app
    state: restarted
```

| Part | Technical explanation |
|---|---|
| Release directories plus symlink | Each version has its own directory. Switching `current` is **atomic**, and rollback is "point the link back". Disk keeps a few old releases for instant rollback. |
| `assert` with `always` tag | Validates inputs **first**, even with `--tags`, so mistakes fail early. |
| `get_url` with `checksum` | Verifies integrity. A matching file is not downloaded again, so the task is idempotent. This is also a **supply-chain control**. |
| `unarchive` with `remote_src: true` and `creates` | The archive is already on the target (downloaded there). `creates` makes it a no-op once unpacked. |
| Two handlers notified in order | `Reload systemd` is defined before `Restart app`, so the unit file is loaded before the restart. |
| `systemd_service` | The modern systemd module (`ansible.builtin.systemd` is the older alias). `daemon_reload` re-reads unit files. |
| Pruning with `shell` | A deliberate exception: no module does this. `quote` protects the path, `pipefail` catches errors, `changed_when: false` keeps the run clean. |

### 8.7 Testing roles with Molecule

```yaml
# roles/nginx/molecule/default/molecule.yml
---
driver:
  name: docker
platforms:
  - name: ubuntu2204
    image: geerlingguy/docker-ubuntu2204-ansible:latest
    pre_build_image: true
    privileged: true
    command: ""
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:rw
    cgroupns_mode: host
provisioner:
  name: ansible
  inventory:
    group_vars:
      all:
        nginx_vhosts:
          - name: test
            server_name: test.local
            upstream_port: 9000
verifier:
  name: ansible
```

```yaml
# roles/nginx/molecule/default/converge.yml
---
- name: Converge
  hosts: all
  become: true
  roles:
    - role: nginx
```

```yaml
# roles/nginx/molecule/default/verify.yml
---
- name: Verify
  hosts: all
  gather_facts: false
  tasks:
    - name: Check the service is running
      ansible.builtin.service_facts:

    - name: Assert nginx is running
      ansible.builtin.assert:
        that: ansible_facts.services['nginx.service'].state == 'running'

    - name: Check that the site answers
      ansible.builtin.uri:
        url: http://localhost/
        status_code: [200, 404, 502]
```

```bash
pip install molecule molecule-plugins[docker] ansible-lint
cd roles/nginx
molecule test            # create, converge, idempotence, verify, destroy
molecule converge        # fast loop while developing
molecule login           # shell into the test instance
```

| Part | Technical explanation |
|---|---|
| Molecule | The standard framework to test roles against disposable instances (Docker, Podman, cloud). |
| Scenario | A folder (`default`) containing `molecule.yml`, `converge.yml` (applies the role) and `verify.yml` (asserts the result). |
| **Idempotence check** | `molecule test` runs the role **twice** and fails if the second run reports any change. This automatically enforces the most important rule. |
| `privileged` + systemd image | Needed so services can start inside the container. |
| `provisioner.inventory.group_vars` | Test-specific variables. |
| `verify.yml` | Plain Ansible tasks with `assert`. Test the **result** (a port listening, a file's content), not the implementation. |
| Matrix | Add several `platforms` (Ubuntu, Rocky) to test every OS you support. |

### 8.8 Execution environments, AWX and Automation Platform

```yaml
# execution-environment.yml  (for ansible-builder)
---
version: 3
images:
  base_image:
    name: quay.io/ansible/community-ee-base:latest
dependencies:
  galaxy: requirements.yml
  python: requirements.txt
  system: bindep.txt
```

```bash
ansible-builder build -t registry.example.com/acme/ee:1.0 .
ansible-navigator run playbooks/site.yml -i inventory/staging --eei registry.example.com/acme/ee:1.0 --mode stdout
```

| Concept | Technical explanation |
|---|---|
| **Execution Environment (EE)** | A container image holding `ansible-core`, collections and Python dependencies. The same image runs on a laptop, in CI and in AWX. It ends "works on my machine". |
| `ansible-builder` | Builds an EE from a definition file. |
| `ansible-navigator` | CLI that runs playbooks inside an EE (and replaces `ansible-playbook` for EE use). |
| **AWX / Ansible Automation Platform (AAP)** | The web UI, API and RBAC layer for Ansible. |
| Core objects | **Project** (a Git repository), **Inventory** (static or dynamic source), **Credential** (SSH keys, cloud, vault, stored encrypted and never shown), **Job Template** (playbook plus inventory plus credentials plus options), **Workflow** (chain of templates with approvals and branching), **Schedule**. |
| Why teams use it | Centralised credentials, role-based access ("developers can run the deploy template on staging only"), audit logs, scheduling, surveys (input forms), notifications, and a REST API for integration. |
| `ansible-pull` | The inverse model: each host periodically pulls a Git repository and applies the playbook locally. Used for large or disconnected fleets. |

### 8.9 Performance tuning

| Technique | Effect |
|---|---|
| `pipelining = True` | Far fewer SSH operations per task |
| `ControlPersist` | Reuses SSH connections |
| Raise `forks` | More parallel hosts (bounded by control node resources) |
| `gather_facts: false` or `gather_subset: [min]` | Saves seconds per host per play |
| Fact caching (`jsonfile`, `redis`) | Skips re-gathering across plays and runs |
| Pass lists to package modules | One transaction instead of many |
| `strategy: free` | No waiting for the slowest host |
| `async` + `poll: 0` | Overlap long tasks |
| Avoid `loop` with `command` per item | Use a module that takes a list, or a script |
| Profile | `callbacks_enabled = ansible.posix.profile_tasks, ansible.posix.timer` shows the slowest tasks |
| Smaller inventories per job | Use `--limit`, and split fleets by tag |

### 8.10 Windows and network automation (awareness)

| Area | Key points |
|---|---|
| Windows | `connection: winrm` (or SSH), `ansible.windows.*` modules (`win_feature`, `win_service`, `win_copy`, `win_package`), PowerShell instead of Python on the target. |
| Network devices | `connection: ansible.netcommon.network_cli`, collections per vendor (`cisco.ios`, `arista.eos`, `junipernetworks.junos`), `ansible_network_os`, no Python on the device. Modules run on the control node. |
| `raw` module | Runs a command with no Python needed on the target. Used to install Python itself. |

---

## 9. Project layout for multiple environments

### 9.1 Recommended structure

```text
ansible-project/
├── ansible.cfg
├── requirements.yml
├── requirements.txt            # python packages (jmespath, boto3, netaddr)
├── .ansible-lint
├── .yamllint
├── inventory/
│   ├── staging/
│   │   ├── hosts.yml           # or aws_ec2.yml for dynamic
│   │   ├── group_vars/
│   │   │   ├── all/{vars.yml,vault.yml}
│   │   │   ├── web.yml
│   │   │   └── db.yml
│   │   └── host_vars/
│   └── production/
│       ├── hosts.yml
│       └── group_vars/...
├── playbooks/
│   ├── site.yml                # imports the others
│   ├── web.yml
│   ├── db.yml
│   ├── deploy.yml              # rolling release
│   └── patch.yml
├── roles/
│   ├── common/
│   ├── nginx/
│   └── app/
├── collections/                # installed by ansible-galaxy (git-ignored)
├── filter_plugins/
├── library/
└── .github/workflows/ci.yml
```

| Point | Reason |
|---|---|
| **One inventory directory per environment** | Production and staging **cannot share variables by accident**. The environment is chosen by `-i`. |
| Variables in `group_vars` | Environment differences are data only. The same playbooks and roles run everywhere. |
| `site.yml` as an index | `- import_playbook: web.yml` and so on. One entry point for a full run, and small playbooks for targeted runs. |
| Roles are environment-agnostic | They know nothing about "production". They only read variables. |
| Roles in the same repo, or published | Shared roles go to a private Git repo or Automation Hub, and are pulled with `requirements.yml`. |
| `.gitignore` | `collections/`, `.cache/`, `*.retry`, vault password files, `__pycache__`. |

```yaml
# playbooks/site.yml
---
- import_playbook: common.yml
- import_playbook: web.yml
- import_playbook: db.yml
```

### 9.2 Safe production habits

| Habit | How |
|---|---|
| Default to the safe inventory | `inventory = inventory/staging` in `ansible.cfg` |
| Require explicit production | `-i inventory/production`, and a CI approval for production jobs |
| Guard rails in the playbook | `assert` that `env` matches the inventory; `serial`; `max_fail_percentage` |
| Dry run in review | `--check --diff` output attached to the pull request |
| Limit first | `--limit web1` before the fleet |
| Least privilege | A dedicated automation user with sudo rules limited to what is needed, SSH keys (not passwords), no root login |
| Audit | Run through AWX/CI so every run has a user, a commit and a log. Store logs. |

---

## 10. Quality, testing and CI/CD

### 10.1 Linting and static checks

```yaml
# .ansible-lint
---
profile: production        # min, basic, moderate, safety, shared, production (strictest)
exclude_paths:
  - collections/
  - .cache/
warn_list:
  - experimental
skip_list: []
```

```yaml
# .yamllint
---
extends: default
rules:
  line-length:
    max: 140
  truthy:
    allowed-values: ["true", "false"]
```

```bash
yamllint .
ansible-lint                                   # reads .ansible-lint
ansible-playbook playbooks/site.yml --syntax-check -i inventory/staging
ansible-playbook playbooks/site.yml --check --diff -i inventory/staging --limit web1
```

| Check | What it catches |
|---|---|
| `yamllint` | YAML syntax and style: indentation, trailing spaces, bad booleans |
| `ansible-lint` | Best-practice rules: missing task names, short module names (`fqcn`), `command` instead of a module, `latest` packages, risky file permissions, `no-changed-when`, `risky-shell-pipe`, deprecated syntax |
| `--syntax-check` | The playbook parses (does not check variables or modules at run time) |
| `--check --diff` | Dry run against a real host |
| `ansible-test sanity` | For collections and modules: documentation and code standards |
| Molecule | Behavioural tests with idempotence |
| Policy checks | Conftest/OPA on the playbook YAML, secret scanners (`gitleaks`, `detect-secrets`) |

### 10.2 CI pipeline (GitHub Actions)

```yaml
# .github/workflows/ci.yml
---
name: ansible-ci
on:
  pull_request:
  push:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install ansible-core ansible-lint yamllint -r requirements.txt
      - run: ansible-galaxy collection install -r requirements.yml -p collections
      - run: yamllint .
      - run: ansible-lint
      - run: ansible-playbook playbooks/site.yml -i inventory/staging --syntax-check

  molecule:
    runs-on: ubuntu-latest
    needs: lint
    strategy:
      matrix:
        role: [nginx, app]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install ansible-core molecule "molecule-plugins[docker]"
      - run: molecule test
        working-directory: roles/${{ matrix.role }}

  staging-check:
    runs-on: ubuntu-latest
    needs: molecule
    if: github.event_name == 'pull_request'
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - run: echo "Run: ansible-playbook playbooks/site.yml -i inventory/staging --check --diff via AWX job template or an SSH runner"
```

| Stage | Why |
|---|---|
| Lint first | Cheap and fast, so it fails early |
| Molecule matrix | Tests each role in isolation, in parallel, including idempotence |
| Staging check | Real hosts, in `--check --diff` mode, before anything reaches production |
| Production | A separate, approved job (AWX workflow with an approval node), never from a developer laptop |
| Secrets | Vault passwords come from the CI secret store, never from the repository |

---

## 11. Interview preparation

### 11.1 Concept questions: short, accurate answers

| Question | Answer to give |
|---|---|
| What is Ansible and how does it work? | An agentless automation tool. The control node connects over SSH, copies small Python modules to the target, runs them, collects JSON results and removes them. Playbooks in YAML describe **desired state**, and modules make it so idempotently. |
| Why agentless? What are the trade-offs? | No agent to install, patch or secure, and it works on anything with SSH and Python. The trade-offs: it is push-based (control node needs reach), slower than an agent at very large scale, and it does not continuously enforce state (it needs a schedule or AWX). |
| What is idempotency? | Running the same playbook repeatedly gives the same final state and, after the first run, reports no changes. Modules check state first. `command` and `shell` are not idempotent unless you use `creates`, `changed_when` or `when`. |
| Inventory types? | Static (INI/YAML) and dynamic (plugins such as `aws_ec2`, scripts). Variables live in `group_vars` and `host_vars`. |
| Playbook vs role vs collection? | A playbook orchestrates which roles and tasks run on which hosts. A role is a reusable unit with a standard layout. A collection is a distribution package for modules, plugins and roles. |
| `include_*` vs `import_*`? | Import is static (parse time) and applies `when` and tags to all inner tasks. Include is dynamic (run time) and supports loops and variable names. |
| What are handlers and when do they run? | Tasks triggered by `notify` when a task changes something. They run once at the end of the play (or at `flush_handlers`), in definition order. |
| Variable precedence? | Role defaults are the lowest, then inventory vars, play vars, role vars, block and task vars, `set_fact` and `register`, and finally `-e` extra vars (highest). |
| `defaults` vs `vars` in a role? | `defaults` are the public, easily overridden settings. `vars` are internal constants with high precedence. |
| `command` vs `shell` vs `raw` vs `script`? | `command`: no shell, safest. `shell`: supports pipes, redirects, env expansion. `raw`: no Python module machinery (bootstrapping, network gear). `script`: copy and run a local script on the target. |
| How do you handle secrets? | Ansible Vault (per-environment vault IDs, the `vault_` prefix pattern) or an external manager (HashiCorp Vault, AWS Secrets Manager) via lookups, plus `no_log: true`. Never commit plain secrets. |
| How do you do zero-downtime deployments? | `serial` with a canary batch, `delegate_to` for LB drain and enable, a health check with `until`/`retries`, `max_fail_percentage`, and a release-symlink rollback in a `rescue`. |
| What does `serial` do? | Splits the hosts into batches and runs the full play per batch. A list gives growing batches, such as `[1, "25%", "100%"]`. |
| What is `delegate_to`? | Runs a task on a different host while keeping the current host's variables. It is used for load balancers, DNS, monitoring and API calls from localhost. |
| `run_once`? | Executes a task on a single host of the play (first of the batch). Used for migrations and notifications. |
| What are facts? | Data gathered by `setup` (OS, IPs, memory). Access with `ansible_facts[...]`. Disable with `gather_facts: false`, or cache them. |
| How do you debug a playbook? | `-v` to `-vvvv`, `debug` with `var:`, `--start-at-task`, `--step`, `--check --diff`, `ansible-inventory --host`, `ansible-config dump`, and `register` plus `debug` on the result. |
| How do you speed up Ansible? | Pipelining, ControlPersist, more forks, fewer facts, fact caching, package lists, `strategy: free`, `async`, and a profiling callback. |
| Check mode limitations? | Modules that cannot predict results (`command`, `shell`) are skipped, and later tasks that depend on their output may behave differently. |
| How do you test roles? | `ansible-lint`, `--syntax-check`, Molecule with idempotence and verify steps, and a staging run with `--check --diff`. |
| How do you manage many environments? | One inventory directory per environment with its own `group_vars`, the same roles and playbooks for all, and per-environment Vault IDs. |
| Jinja2 gotchas? | Quote a value that starts with `{{`, filter results often need `\| list`, registered values are strings so use `\| int`, and `when` takes no braces. |
| Ansible vs Terraform? | Terraform provisions and tracks infrastructure with a state file. Ansible configures and orchestrates, and has no state file (the target is the state). They complement each other. |
| Ansible vs Puppet/Chef? | Ansible is agentless and procedural-with-declarative-modules (push). Puppet and Chef use agents and a pull model with a continuously enforced catalog. |
| What is AWX / AAP? | The UI, API and RBAC layer: projects, inventories, credentials, job templates, workflows, schedules, and audit logs. AWX is the upstream open-source project. |
| What is an Execution Environment? | A container image with ansible-core, collections and dependencies, so the runtime is identical everywhere. |
| What is `ansible-pull`? | The target pulls a Git repo and runs the playbook locally, typically by cron, for scale or disconnected hosts. |
| How do you write a custom module? | Python using `AnsibleModule`, an `argument_spec`, `supports_check_mode`, compare state then change, `exit_json(changed=...)`, and documentation blocks. |
| What are `tags` for? | Selecting tasks to run or skip. `always` and `never` are special. |
| How do you ensure a task is not always `changed`? | Use a proper module, or `changed_when`, `creates`/`removes`, and avoid timestamps in templates. |
| What is `become`? | Privilege escalation (sudo, su, doas). Scope it narrowly, and use `become_user` for another account. |
| `ansible.cfg` precedence? | `ANSIBLE_CONFIG`, then the current directory, then `~/.ansible.cfg`, then `/etc/ansible/ansible.cfg`. Environment variables override the file. |
| Two groups define the same variable. Who wins? | Higher precedence layer first. Within the same layer, groups are merged in alphabetical order (later wins), unless `ansible_group_priority` is set. |

### 11.2 Coding-round exercises, with solutions

For each exercise: **clarify the target OS and environment, state the desired end state, write idempotent tasks, add a handler where a service must react, then say how you would verify it** (`--check --diff`, second run `changed=0`).

#### Exercise 1: Install and configure nginx, then verify

> Install nginx, deploy a config from a template, ensure it runs, and reload only if the config changed.

```yaml
---
- name: Configure nginx
  hosts: web
  become: true
  vars:
    nginx_port: 8080
  tasks:
    - name: Install nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Deploy the site config
      ansible.builtin.template:
        src: site.conf.j2
        dest: /etc/nginx/conf.d/site.conf
        owner: root
        group: root
        mode: "0644"
      notify: Reload nginx

    - name: Start and enable nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Check that it answers
      ansible.builtin.uri:
        url: "http://localhost:{{ nginx_port }}/"
        status_code: 200
      register: result
      until: result.status == 200
      retries: 5
      delay: 2

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

Say aloud: modules over shell, handler so reload happens only on change, health check with retries, and the second run shows `changed=0`.

#### Exercise 2: Create users and SSH keys from data

```yaml
---
- name: Manage users
  hosts: all
  become: true
  vars:
    users:
      - { name: alice, groups: [sudo], key: "ssh-ed25519 AAAA...alice" }
      - { name: bob, groups: [], key: "ssh-ed25519 AAAA...bob" }
    removed_users: [olduser]
  tasks:
    - name: Create the users
      ansible.builtin.user:
        name: "{{ item.name }}"
        groups: "{{ item.groups | join(',') }}"
        append: true
        shell: /bin/bash
      loop: "{{ users }}"
      loop_control:
        label: "{{ item.name }}"

    - name: Install their SSH keys
      ansible.posix.authorized_key:
        user: "{{ item.name }}"
        key: "{{ item.key }}"
        exclusive: true
      loop: "{{ users }}"
      loop_control:
        label: "{{ item.name }}"

    - name: Remove former users
      ansible.builtin.user:
        name: "{{ item }}"
        state: absent
        remove: true
      loop: "{{ removed_users }}"
```

Points to mention: `append: true` so existing groups are not dropped, `exclusive: true` removes unlisted keys, `label` keeps logs clean, and data drives the loop.

#### Exercise 3: Harden SSH safely

```yaml
---
- name: Harden sshd
  hosts: all
  become: true
  tasks:
    - name: Apply hardening settings
      ansible.builtin.lineinfile:
        path: /etc/ssh/sshd_config
        regexp: "^#?{{ item.key }}\\s"
        line: "{{ item.key }} {{ item.value }}"
        validate: sshd -t -f %s
      loop:
        - { key: PermitRootLogin, value: "no" }
        - { key: PasswordAuthentication, value: "no" }
        - { key: MaxAuthTries, value: "3" }
      notify: Restart sshd

  handlers:
    - name: Restart sshd
      ansible.builtin.service:
        name: "{{ 'ssh' if ansible_facts['os_family'] == 'Debian' else 'sshd' }}"
        state: restarted
```

Points to mention: `validate` prevents a lock-out, the service name differs by OS, restart through a handler, and test with a second SSH session open.

#### Exercise 4: Rolling restart with a health check

```yaml
---
- name: Rolling restart
  hosts: web
  become: true
  serial: 1
  max_fail_percentage: 0
  tasks:
    - name: Restart the application
      ansible.builtin.service:
        name: app
        state: restarted

    - name: Wait for the port
      ansible.builtin.wait_for:
        port: 8080
        delay: 2
        timeout: 60

    - name: Check health
      ansible.builtin.uri:
        url: http://localhost:8080/health
        status_code: 200
      register: health
      until: health.status == 200
      retries: 10
      delay: 3
```

`serial: 1` with `max_fail_percentage: 0` stops at the first failure, so a bad restart never spreads.

#### Exercise 5: Make a script idempotent

> `./install.sh` installs an agent. Run it only once.

```yaml
- name: Install the monitoring agent
  ansible.builtin.command: /tmp/install-agent.sh --token {{ agent_token }}
  args:
    creates: /opt/agent/bin/agent
  no_log: true
```

Alternative when the check is complex: `stat` the file, then `when: not agent_stat.stat.exists`. Mention `no_log` for the token.

#### Exercise 6: Template with a loop and a condition

> Generate an `/etc/hosts` fragment from the `db` group and add a line only for production.

```jinja
{# templates/hosts.j2 #}
# Managed by Ansible
{% for host in groups['db'] %}
{{ hostvars[host]['ansible_host'] }} {{ host }}
{% endfor %}
{% if env == 'production' %}
10.0.9.9 monitoring.internal
{% endif %}
```

```yaml
- name: Render hosts fragment
  ansible.builtin.template:
    src: hosts.j2
    dest: /etc/hosts.d/app
    mode: "0644"
```

#### Exercise 7: Parse command output

> Fail if disk usage of `/` is above 80 percent.

```yaml
- name: Read the disk usage of /
  ansible.builtin.command: df --output=pcent /
  register: df
  changed_when: false

- name: Fail when the disk is too full
  ansible.builtin.assert:
    that: (df.stdout_lines[1] | trim | replace('%', '') | int) <= 80
    fail_msg: "Root filesystem is {{ df.stdout_lines[1] | trim }} full on {{ inventory_hostname }}"
```

Better answer, with no parsing: use facts.

```yaml
- name: Check mount usage from facts
  ansible.builtin.assert:
    that: >-
      (item.size_total - item.size_available) / item.size_total < 0.8
    fail_msg: "{{ item.mount }} is over 80% full"
  loop: "{{ ansible_facts['mounts'] }}"
  loop_control:
    label: "{{ item.mount }}"
  when: item.mount == "/"
```

#### Exercise 8: Convert a shell script into a playbook

```bash
apt-get update && apt-get install -y nginx
mkdir -p /var/www/app
echo "hello" > /var/www/app/index.html
systemctl enable --now nginx
```

```yaml
---
- name: Equivalent playbook
  hosts: web
  become: true
  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Create the web root
      ansible.builtin.file:
        path: /var/www/app
        state: directory
        mode: "0755"

    - name: Write the index page
      ansible.builtin.copy:
        content: "hello\n"
        dest: /var/www/app/index.html
        mode: "0644"

    - name: Enable and start nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Explain: each shell line mapped to a **state-describing module**, the playbook is safe to re-run, supports `--check`, and reports exactly what changed.

#### Exercise 9: Write a small role with argument validation

Skeleton: `defaults/main.yml` (`motd_message`, `motd_owner`), `tasks/main.yml` (template to `/etc/motd`), `meta/argument_specs.yml` (types and required), `templates/motd.j2`, `molecule/default` (converge, verify). Explain the layout and the public (`defaults`) versus internal (`vars`) split.

#### Exercise 10: Debug a failing run

| Symptom | Likely cause | How to find and fix |
|---|---|---|
| `UNREACHABLE! Failed to connect` | Wrong user, key, port, firewall, host key | `ssh -vvv` manually, `-vvvv`, check `ansible_user`, `ansible_host`, `ansible_port` |
| `MODULE FAILURE ... /usr/bin/python: not found` | No Python on the target | Set `ansible_python_interpreter`, or bootstrap Python with the `raw` module |
| `'foo' is undefined` | Variable not defined for this host or wrong precedence | `ansible-inventory --host`, `debug var=`, check `group_vars` file location and group names |
| `Missing sudo password` | `become` needs a password | `--ask-become-pass`, or configure NOPASSWD for the automation user |
| `The task includes an option with an undefined variable` in a loop | Dict missing a key | `item.key \| default(omit)` or validate with `assert` |
| Task is `changed` on every run | `command`/`shell` or a template with changing content | `changed_when`, `creates`, remove timestamps |
| Handler did not run | The task did not change, or the play failed first | Check `changed`, use `meta: flush_handlers`, or `force_handlers: true` |
| `mapping values are not allowed here` | YAML syntax: unquoted colon, or a bad indent | Quote the string, run `yamllint` |
| Template error `unexpected '}'` | Bad Jinja2 | Render with `ansible -m template ... --check --diff` or `-vvv` |
| `A worker was found in a dead state` | Memory limits or fork issues on macOS | Set `OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES` or lower `forks` |
| Wrong value used | Precedence surprise | List where it is defined, remember `-e` and `set_fact` win |

### 11.3 Common gotchas worth mentioning

1. A value that **starts with** `{{` must be quoted in YAML, otherwise it parses as a mapping.
2. `when:` uses a raw expression. `when: "{{ x }}"` works with a warning but is wrong style.
3. `yes`/`no`/`on`/`off` are booleans in YAML 1.1. Use `true` and `false`, and quote strings such as `"no"` (the country code Norway) and `"1.10"`.
4. File modes must be quoted strings: `mode: "0644"`. A bare `644` is read as decimal.
5. `command` and `shell` always report `changed`, and they are skipped in check mode.
6. `state: latest` is not reproducible. Pin versions for production.
7. **Handlers run at the end of the play**, once, and are skipped if the play fails earlier.
8. `register` inside a `loop` produces a `results` list, not a single result.
9. `set_fact` has high precedence and **persists**, so it can mask `group_vars` later in the run.
10. Variables in role `vars/` override inventory values, which surprises people. Use `defaults/` for anything a user should change.
11. `loop` with `include_tasks` needs `loop_var` to avoid clashing `item` variables.
12. Facts are strings or nested structures, so convert with `| int` before comparing.
13. `ignore_errors` hides real failures. Prefer `failed_when`.
14. `no_log: true` also hides the reason for a failure. Test the task without it first (on non-secret data).
15. `become` applies to **delegated** tasks too. Set `become: false` for tasks delegated to localhost.
16. Idempotent does not mean "no change ever". It means "no change when already correct".
17. `lineinfile` edits one line, so use `template` or `blockinfile` for structured files.
18. A role's handlers share a **global** namespace. Prefix handler names to avoid collisions.

### 11.4 How to behave in a live coding round

| Do | Why |
|---|---|
| Ask: which OS, how many hosts, which environment, any existing inventory? | Shows planning before typing |
| State the desired end state first | Ansible is declarative, and this frames your solution |
| Name every play and task, and use FQCN | Signals production habits |
| Use modules, not `shell`, and explain any exception | Shows you know idempotency |
| Add handlers for service reactions, `validate` on risky configs | Shows operational safety |
| Mention `--check --diff`, `--limit`, and the second run with `changed=0` | Shows verification discipline |
| Mention secrets (`vault`, `no_log`) and `serial` for rollouts without being asked | Differentiates seniors |
| Use `ansible-doc <module>` if you forget an argument | Real engineers do, and it is offline |
| Discuss trade-offs (role vs playbook, template vs lineinfile, Ansible vs Terraform) | Seniors reason about trade-offs |

---

## 12. Troubleshooting and cheatsheet

### 12.1 Debugging toolkit

```bash
ansible-playbook site.yml -vvv                         # task args, SSH commands
ansible-playbook site.yml --start-at-task "Render the main nginx configuration"
ansible-playbook site.yml --step                       # confirm each task
ansible-playbook site.yml --list-tasks --list-tags --list-hosts
ansible-inventory -i inventory/production --host web1  # all variables of one host
ansible web1 -m ansible.builtin.debug -a "var=hostvars[inventory_hostname]"
ansible web1 -m ansible.builtin.setup | less           # all facts
ansible-config dump --only-changed                     # effective configuration
ANSIBLE_DEBUG=1 ANSIBLE_KEEP_REMOTE_FILES=1 ansible-playbook site.yml   # keep module files on target
```

```yaml
- name: Print a variable and its type while debugging
  ansible.builtin.debug:
    msg: "{{ my_var }} is a {{ my_var | type_debug }}"
```

### 12.2 Command cheatsheet

| Task | Command |
|---|---|
| Ad hoc ping | `ansible all -m ansible.builtin.ping` |
| Syntax check | `ansible-playbook p.yml --syntax-check` |
| Dry run with diff | `ansible-playbook p.yml --check --diff` |
| Limit hosts | `--limit web1,web2` or `--limit 'web:&staging'` |
| Run by tag | `--tags nginx` or `--skip-tags slow` |
| Extra vars | `-e app_version=1.4.2` or `-e @vars.yml` |
| Ask passwords | `--ask-become-pass`, `--ask-vault-pass` |
| Module docs | `ansible-doc ansible.builtin.template`, `ansible-doc -l`, `ansible-doc -s <module>` |
| Show inventory | `ansible-inventory --graph`, `--list`, `--host h` |
| Vault | `ansible-vault create / edit / view / encrypt / decrypt / rekey / encrypt_string` |
| Galaxy | `ansible-galaxy collection install -r requirements.yml`, `ansible-galaxy role init name` |
| Lint | `ansible-lint`, `yamllint .` |
| Role tests | `molecule test` |

### 12.3 Keyword cheatsheet

| Keyword | Purpose |
|---|---|
| `hosts`, `become`, `gather_facts`, `vars` | Play basics |
| `pre_tasks`, `roles`, `tasks`, `post_tasks`, `handlers` | Play sections and their order |
| `when`, `loop`, `register`, `until` | Conditions, iteration, results, retries |
| `notify`, `listen`, `meta: flush_handlers` | Handlers |
| `block`, `rescue`, `always` | Error handling |
| `changed_when`, `failed_when`, `ignore_errors` | Result control |
| `serial`, `max_fail_percentage`, `any_errors_fatal`, `strategy`, `throttle` | Rollout and concurrency |
| `delegate_to`, `run_once`, `delegate_facts` | Where a task runs |
| `tags` (`always`, `never`) | Selection |
| `no_log`, `check_mode`, `diff`, `environment` | Safety and visibility |
| `async`, `poll` | Long-running tasks |

### 12.4 Study plan for the interview

| Day | Focus | Practice |
|---|---|---|
| 1 | Mental model, inventory, `ansible.cfg`, ad hoc commands | Write an inventory with nested groups, run `ping` and `setup` |
| 2 | Playbooks, modules, `register`, `command` vs modules | Re-type section 3.4 from memory, then make it idempotent |
| 3 | Variables, precedence, facts, `group_vars` | Predict the winner for 5 precedence puzzles, then verify with `debug` |
| 4 | Conditionals, loops, handlers, templates | Exercises 1, 2, 6 without looking |
| 5 | Roles, `argument_specs`, collections, include vs import | Build the `nginx` role skeleton from scratch |
| 6 | Error handling, `serial`, `delegate_to`, rolling deploy | Exercise 4 and the section 6.3 playbook |
| 7 | Vault, dynamic inventory, lookups, filters | Encrypt a variable, run with `--vault-id`, write 10 filter expressions |
| 8 | Custom modules and filters, Molecule | Write `kv_file` and a Molecule scenario |
| 9 | AWX/AAP, EEs, performance, CI | Sketch a pipeline and an AWX workflow on paper |
| 10 | Mock interview | Exercises 3, 5, 7, 8 aloud, then review section 11.1 |

---

### Final mental checklist before you write any playbook

1. **What is the desired end state** of each host, and is each task idempotent?
2. **Which hosts, in which batches** (`serial`), and what stops the run if it goes wrong?
3. **Where does each value live** (`defaults`, `group_vars`, Vault), and who can override it?
4. **What reacts to a change** (handlers), and will a bad config be validated before it goes live?
5. **Where are the secrets**, and can they leak into logs (`no_log`, `-v`, `--diff`)?
6. **How do I verify it** (`--check --diff`, a second run with `changed=0`, Molecule, health checks)?
7. **Can I roll back** (release symlink, `rescue`, Git revert and re-run)?



