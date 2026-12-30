
![](https://i.imgur.com/waxVImv.png)
### [View all Roadmaps](https://github.com/nholuongut/all-roadmaps) &nbsp;&middot;&nbsp; [Best Practices](https://github.com/nholuongut/all-roadmaps/blob/main/public/best-practices/) &nbsp;&middot;&nbsp; [Questions](https://www.linkedin.com/in/nholuong/)
<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=24&pause=1000&color=F7931E&width=435&lines=Hello%2C+I'm+Nho+Luong🇻🇳🇻🇳🇻🇳🇻🇳🇻)](https://git.io/typing-svg)

# **About Me🇻**
- ✍️ Blogger
- ⚽ Football Player
- ♾️ DevOps Engineer
- ⭐ Open-source Contributor
- 😄 Pronouns: Mr. Nho Luong
- 📚 Lifelong Learner | Always exploring something new
- 📫 How to reach me: luongutnho@hotmail.com

# Ansible Server Automation

# Ansible Server Automation

## OBJECTIVE 🎯
After creating a fresh new VM/VPS/server (and adding a SSH key while doing so)
I should just be able to run one command on my PC, to have the new remote system
perfectly setup just how I like it.

Thanks to Ansible, everything is nice 'n easy, automated, repeatable and safe 😊
So all my fresh machines can be correctly configured, secured, backed up, and
actually usable and ready to go!

I've documented the playbooks, usage guide and some info about Ansible below...

---

## JOBS 👔
```text
```text
➡️ RECOMMENDED TASKS:
 ⚒️ Essentials:
  ├── ✅ Apt - Configures repositories and updates packages
  ├── ✅ Packages - Installs essential packages
  ├── ✅ User accounts - Creates user(s) and sets permissions
  ├── ✅ SSH - Configures and hardens SSH access
  ├── ✅ Timezone - Sets timezone and NTP server
  ├── ✅ Hostname - Sets hostname and configures hosts
  ├── ✅ Firewall - Sets UFW rules
  ├── ✅ Mail - Sets up Postfix (for notification sending)
  └── ✅ Updates - Enables unattended upgrades

➡️ OPTIONAL TASKS:
 ⚙️ Configs:
  ├── ☑️ Packages - Installs extra packages, for easier management
  └── ☑️ Dotfiles - Configures settings for CLI utils and apps

 💾 Backups
  └── ☑️ Backups - Sets up automated, encrypted, incremental Borg backups

 🔑 Access:
  ├── ☑️ VPN - Sets up and secures Tailscale VPN
  └── ☑️ Cockpit - Sets up Cockpit for easy management via UI

 🖥️ Apps and Services
  ├── ☑️ Docker - Installs and configures Docker (if needed)
  └── ☑️ Proxy - Sets up Caddy (only if not using Docker)

 🔒 Security:
  ├── ☑️ System hardening - Implements some DevSec security baselines
  ├── ☑️ AppArmor - Sets up profiles for process confinement
  ├── ☑️ Intrusion detection - Configures Fail2ban to block brute-force
  ├── ☑️ Integrity monitoring - Sets up and automates OSSEC
  ├── ☑️ Malware scanning - Sets up daily Maldet scans and reporting
  └── ☑️ Security audits - Enables daily Lynis audits and reporting

 📊 Monitoring:
  ├── ☑️ Log storage – Loki for ingesting and aggregating all logs
  ├── ☑️ Log shipping – Promtail, ships logs to Loki
  ├── ☑️ Metrics collection – Node Exporter, exposes metrics for Prometheus
  ├── ☑️ Metrics storage – Prometheus for storing and querying metrics
  ├── ☑️ Visualization – Grafana for dashboards from Loki and Prometheus
  ├── ☑️ Alerting – Alertmanager for triggering critical notifications
  ├── ☑️ Log rotation - Sets up logrotate for all logs, so they don't get big
  └── ☑️ Monit - Monitors services and restarts them if they fail
```
```

Note about Docker:
On servers where Docker is used for deploying services, some of the apps above
can/will be skipped. Such as Caddy, Grafana and Alertmanager
Because it's better to run them in containers instead of directly on the host.
For the Docker stacks, see my compose in: https://github.com/Lissy93/dockyard

---

## USAGE 🛠️
STEP 0: PREREQUISITES
- Ensure Python (3.8+) and Ansible are installed (2.18+) on your local system
- Fetch external roles: `ansible-galaxy install -r requirements.yml`
- Create a new remote server (if u like). And ensure you have SSH access to it

STEP 1: SERVERS
- Add servers. Create `inventories/production/hosts.yml`

STEP 2: CONFIGURATION
- Add variables to `inventories/production/group_vars/all.yml` or `all.yml` (shared)
- Keep secret variables in a SOPS-encrypted host_vars file (see below)

STEP 3: RUNNING
- Use the commands in the Makefile to execute the playbooks.
  - First run: `make first-apply`
  - Subsequent runs: `make apply`

---

## COMMANDS 💲
Basics:
- `make` - View all available commands and our man page
- `make apply` - Run all playbooks (as normal user with new SSH settings)
- `make <role>` - Run a specific role (e.g. `make ssh`)
- `make <playbook>` - Run a specific playbook (e.g. `make security`)

Setup:
- `make install-ansible` - Install Ansible (on host)
- `make requirements` - Downloads external roles from Ansible Galaxy
- `python3 scripts/scaffold_inventories.py` - Creates inventory template (for you to fill in)
- `make first-apply` - First run on a fresh server (as root)

Other:
- `make lint` - Run Ansible-lint on all playbooks and roles

Native Ansible Commands:
- Run a playbook on specific servers:
  > ansible-playbook -i inventories/production/hosts.yml playbooks/<playbook>.yml
- Run only roles with a specific tag:
  > ansible-playbook -i inventories/production/hosts.yml playbooks/<play>.yml --tags <tag>
- Run a playbook on a specific server:
  > ansible-playbook -i inventories/production/hosts.yml playbooks/<play>.yml -l <servers>
- Do a dry-run, and preview what changes will be made before applying:
  > ansible-playbook -i inventories/production/hosts.yml playbooks/<play>.yml --check --diff
- Run an ad-hoc command on servers in an inventory:
  > ansible db -i inventories/production/hosts.yml -m shell -a "<shell command>"

---

## ADDING SERVERS 🖥️
Define your list of hosts (servers to manage) in the inventory file(s).
The path which ansible looks for hosts in, is specified in ./ansible.cfg
If it's your first time, you can run `python3 scripts/scaffold_inventories.py` to create a template
Then complete the values in inventories/production/hosts.yml, like this:

```yaml
```yaml
all:
  hosts:
    my-server:
      ansible_host: 111.111.111.111
      ansible_user: bob
      ansible_python_interpreter: /usr/bin/python3
    my-other-server:
      ansible_host: 000.000.000.000
      ansible_user: alice
      ansible_port: 22
      ansible_python_interpreter: /usr/bin/python3
```
```

---

## ADDING VARIABLES 🗂️
- Defaults are defined per-role in: ./roles/<role_name>/defaults/main.yml
- But you can (and should) override in:  ./inventories/production/group_vars/all.yml
- Or, set host-specific vars, in:  ./inventories/production/host_vars/<hostname>.yml
- Secrets live in the host's vars file and are encrypted with SOPS.
  The plaintext host_vars/<host>.yml is gitignored, and the encrypted
  host_vars/<host>.sops.yml is what we commit.
  1. One-time: install sops and age, run
       age-keygen -o ~/.config/sops/age/keys.txt
     then put the public key it prints into .sops.yaml
  2. After a clone:   make decrypt   (rebuilds the plaintext host_vars)
  3. After editing:   make encrypt   (refreshes the .sops.yml to commit)
  Back up that key file, it is the only way to decrypt.

---

## WHAT'S ANSIBLE, AND WHY USE IT? ❓
Ansible is a simple, open source, agentless tool for automating anything.
Just describe how you want your system to look, and Ansible will ensure
the state is met.

10 Reasons why I love Ansible
Unlike Bash scripts or other alternatives...
1. Ansible is idempotent, so you can run it as many times as you like,
   and it will only make changes if the system is not in the desired state.
2. Ansible is agentless, there's nothing to install on any of your systems.
3. Ansible is declarative, you don't have to worry about the order of operations.
4. Ansible is reusable and x-platform. Write playbooks once, run them anywhere.
5. Ansible is scalable. Run it on a single host or thousands of servers at once.
6. Ansible is extensible. There's thousands of playbooks on Galaxy,
   or you can write your own modules in any language you want.
7. Ansible is simple. No finicky scripts, just self-documenting YAML declarations.
8. Ansible is powerful. Doing anything from simple tasks to complex orchestration.
9. Ansible is safe. Preview changes to be made (--diff), or do a dry-run (--check)
10. Ansible is configurable. Use built-in or custom 'facts' to customize playbooks.

Read the Ansible docs at:
https://docs.ansible.com/ansible/latest/getting_started/introduction.html

---

## ANSIBLE BASICS 📚
Terminology:
- Inventories = Who to configure (a list of hosts/servers)
- Playbooks = What to do (at a high level, collection of roles)
- Roles = Reusable collections of logic, made up of tasks
- Tasks = The actual code that Ansible runs (usually YAML)
- Plugins = Reusable code snippets (usually Python) that extend Ansible
- Vars = Variables used to specify values for each playbook/role/task
- ansible.cfg = The config file that tells Ansible where to find things

Structure:
Ansible projects follow a specific directory structure, as illustrated below:
The top-level directories are:
- inventories/ - Where you list the hosts/servers that changes will be applied to
- playbooks/ - The playbooks that run the roles, and define the order of execution
- roles/ - The individual roles, made up of tasks, handlers, and other files

This is the structure of my project:

```
.
├── Makefile
├── README.md
├── ansible.cfg
├── git-deploy.sh
├── inventories
│   ├── .DS_Store
│   └── production
│       ├── .DS_Store
│       ├── group_vars
│       │   └── all.yml
│       ├── host_vars
│       │   └── AS-dream.sops.yml
│       └── hosts.yml
├── playbooks
│   ├── access.yml
│   ├── all.yml
│   ├── backups.yml
│   ├── configs.yml
│   ├── essentials.yml
│   ├── monitoring.yml
│   ├── post-checks.yml
│   ├── pre-checks.yml
│   ├── security.yml
│   └── services.yml
├── plugins
│   └── pretty.py
├── requirements.yml
├── roles
│   ├── .DS_Store
│   ├── apparmor
│   ├── borg
│   ├── cockpit
│   ├── debloat
│   ├── directories
│   ├── docker
│   ├── dotfiles
│   ├── fail2ban
│   ├── firewall
│   ├── geerlingguy.docker
│   ├── geerlingguy.pip
│   ├── grafana
│   ├── hostname
│   ├── installs
│   ├── logrotate
│   ├── loki
│   ├── lynis
│   ├── maldet
│   ├── monit
│   ├── node_exporter
│   ├── prometheus
│   ├── promtail
│   ├── ssh
│   ├── system-tuning
│   ├── tailscale
│   ├── timezone
│   ├── unattended-upgrades
│   └── users
└── scripts
    ├── generate_project_data.py
    └── scaffold_inventories.py
```

---

## TROUBLESHOOTING 🫨
1. Ansible requires the locale encoding to be UTF-8; Detected None.
    - Fix: set `export LC_ALL=`
    - Or run `locale -a` to see your locales and set with `LC_ALL='en_US.UTF-8'`

2. Failed to connect to the host via ssh
    - Ensure you have run `make first-apply` before running `make apply`
    - Check the ansible_user and ansible_host variables in your inventory file
    - Check SSH access to the server. Ensure you can SSH in manually.

3. The task includes an option with an undefined variable.. '___' is undefined
    - Define that variable in `./inventories/production/group_vars/all.yml` or elsewhere

4. Unable to encrypt nor hash, passlib must be installed
    - Install passlib, with: `pip install passlib`

5. YAML syntax or Jinja2 template errors
    - Check your YAML syntax with: `yamllint <file>.yml`
    - Check your Jinja2 with: `ansible-playbook --syntax-check <playbook>.yml`

6. The role 'foo' was not found
    - Install external roles with: `ansible-galaxy install -r requirements.yml`
    - And double check the `roles_path` and `collections_paths` in ansible.cfg

7. ~/.netrc access too permissive
    - Update the permissions to owner-only
    - chmod 600 ~/.netrc

8. Help, my terminal is full of talking cows!
    - This happens because you have `cowsay` installed 🐮😉
    - Just set: `nocows=1` in your ansible.cfg file

---

## WARNING ⚠️
Should you use this? ...Probably not.
Because it's really easy to create your own Ansible playbooks,
and they will be better tailored to your specific needs.
(Also I don't much want to be responsible if something goes wrong! 🫣)

But feel free to use or copy-paste which ever parts you like into your setup 🫶

IMPORTANT: Read through the playbooks and roles before running them.
And make sure you understand what they do, to avoid any surprises!

---


![](https://i.imgur.com/waxVImv.png)
# I'm always open to your feedback🚀
# **[Contact Me🇻]**
* [Name: Nho Luong]
* [Telegram](+84983630781)
* [WhatsApp](+84983630781)
* [PayPal.Me](https://www.paypal.com/paypalme/nholuongut)
* [Linkedin](https://www.linkedin.com/in/nholuong/)

![](https://i.imgur.com/waxVImv.png)
![](Donate.png)
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/nholuong)

# License🇻
* Nho Luong (c). All Rights Reserved.🌟
