# ansible-server-automation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build an Ansible server configuration repo for AWS EC2 (Nginx, PostgreSQL, app deploy, hardening) with Molecule testing, dynamic inventory, and Terraform integration.

**Architecture:** Standard Ansible project with `roles/`, `playbooks/`, `inventories/`, `molecule/`, and `.github/workflows/`. CI runs `ansible-lint` + `molecule test` on PR; triggered by `repository_dispatch` from Terraform repo on push to main. Dynamic inventory via `aws_ec2` plugin and EC2 tags.

**Tech Stack:** Ansible, community.aws, devsec.hardening, Molecule (Docker), GitHub Actions

**Location:** `/Users/dominikszabo/Projects/Szabo-Resume/ansible-server-automation/`

---
### Task 1: Scaffold project skeleton

**Files:**
- Create: `ansible.cfg`
- Create: `requirements.yml`
- Create: `README.md`
- Create: `inventories/staging/hosts.ini`
- Create: `inventories/production/ec2_inventory.aws_ec2.yml`

- [ ] **Step 1: Write `ansible.cfg`**

```ini
[defaults]
inventory = inventories/production/ec2_inventory.aws_ec2.yml
host_key_checking = False
gathering = smart
retry_files_enabled = False
stdout_callback = yaml
collections_paths = ./collections:~/.ansible/collections

[inventory]
enable_plugins = aws_ec2
```

- [ ] **Step 2: Write `requirements.yml`**

```yaml
collections:
  - name: community.aws
  - name: community.general
  - name: devsec.hardening

roles:
  - name: devsec.hardening.os_hardening
  - name: devsec.hardening.ssh_hardening
```

- [ ] **Step 3: Write `inventories/staging/hosts.ini`**

```ini
[web]
staging-web-01 ansible_host=10.0.10.50 ansible_user=ec2-user

[db]
staging-db-01 ansible_host=10.0.10.51 ansible_user=ec2-user

[all:vars]
ansible_python_interpreter=/usr/bin/python3
environment=staging
```

- [ ] **Step 4: Write `inventories/production/ec2_inventory.aws_ec2.yml`**

```yaml
---
plugin: aws_ec2
regions:
  - us-east-1
filters:
  tag:ProvisionedBy: terraform-aws-webapp
  instance-state-name: running
keyed_groups:
  - key: tags.Environment
    prefix: env
  - key: tags.Name
    prefix: name
hostnames:
  - private-dns-name
compose:
  ansible_host: private_ip_address
```

- [ ] **Step 5: Write `README.md`**

```markdown
# ansible-server-automation

Ansible server configuration for AWS EC2 instances provisioned by `terraform-aws-webapp`.

## Structure

```
├── inventories/            # Static (staging) + dynamic (production via aws_ec2)
├── roles/                  # common, nginx, postgresql, app_deploy, hardening
├── playbooks/              # site.yml, audit.yml
├── molecule/               # Docker-based testing
├── requirements.yml        # Collections + roles
└── .github/workflows/      # ci.yml, deploy.yml
```

## Usage

```bash
# Static inventory
ansible-playbook -i inventories/staging/hosts.ini playbooks/site.yml

# Dynamic inventory (AWS)
ansible-playbook playbooks/site.yml
```

## CI/CD

- PR: `ansible-lint` + `molecule test`
- Push to main: Release tag; `deploy.yml` on `repository_dispatch`
- External trigger from terraform-aws-webapp

## Terraform Integration

Three methods:
1. **aws_ec2 plugin** — filters by `ProvisionedBy=terraform-aws-webapp` tag
2. **aws_ssm plugin** — discovers instances by tag
3. **S3 state reader** — reads `terraform.tfstate` from S3

### Documented Workflow

1. `terraform-aws-webapp` provisions EC2 + RDS
2. Terraform outputs written to S3: `s3://szabo-terraform-state/terraform-aws-webapp/outputs.json`
3. `ansible-server-automation` discovers EC2 instances via `aws_ec2` plugin using tag `ProvisionedBy=terraform-aws-webapp`
4. Playbooks apply configuration (Nginx, PostgreSQL, app deploy, hardening)
```

---
### Task 2: Create common role (users, sshd, ntp, fail2ban, ufw)

**Files:**
- Create: `roles/common/tasks/main.yml`

- [ ] **Step 1: Write `roles/common/tasks/main.yml`**

```yaml
---
- name: Create admin user
  ansible.builtin.user:
    name: "{{ admin_user | default('admin') }}"
    groups: wheel
    shell: /bin/bash
    create_home: yes
    state: present

- name: Add SSH public key
  ansible.posix.authorized_key:
    user: "{{ admin_user | default('admin') }}"
    key: "{{ lookup('file', '~/.ssh/id_rsa.pub') }}"
    state: present

- name: Configure sshd
  ansible.builtin.template:
    src: sshd_config.j2
    dest: /etc/ssh/sshd_config
    owner: root
    group: root
    mode: "0600"
  notify: restart sshd

- name: Install NTP
  ansible.builtin.package:
    name: chrony
    state: present

- name: Start and enable chronyd
  ansible.builtin.service:
    name: chronyd
    state: started
    enabled: yes

- name: Install fail2ban
  ansible.builtin.package:
    name: fail2ban
    state: present

- name: Configure fail2ban
  ansible.builtin.copy:
    dest: /etc/fail2ban/jail.local
    content: |
      [DEFAULT]
      bantime = 3600
      findtime = 600
      maxretry = 5

      [sshd]
      enabled = true
      port = ssh
      logpath = %(sshd_log)s
    owner: root
    group: root
    mode: "0644"
  notify: restart fail2ban

- name: Start and enable fail2ban
  ansible.builtin.service:
    name: fail2ban
    state: started
    enabled: yes

- name: Enable UFW
  community.general.ufw:
    state: enabled
    policy: deny
    direction: incoming

- name: Allow SSH through UFW
  community.general.ufw:
    rule: allow
    port: ssh
    proto: tcp

- name: Allow HTTP through UFW
  community.general.ufw:
    rule: allow
    port: http
    proto: tcp

- name: Allow HTTPS through UFW
  community.general.ufw:
    rule: allow
    port: https
    proto: tcp

handlers:
  - name: restart sshd
    ansible.builtin.service:
      name: sshd
      state: restarted

  - name: restart fail2ban
    ansible.builtin.service:
      name: fail2ban
      state: restarted
```

---
### Task 3: Create nginx role

**Files:**
- Create: `roles/nginx/tasks/main.yml`
- Create: `roles/nginx/templates/vhost.conf.j2`

- [ ] **Step 1: Write `roles/nginx/tasks/main.yml`**

```yaml
---
- name: Install nginx
  ansible.builtin.package:
    name: nginx
    state: present

- name: Configure vhost
  ansible.builtin.template:
    src: vhost.conf.j2
    dest: /etc/nginx/conf.d/webapp.conf
    owner: root
    group: root
    mode: "0644"
  notify: reload nginx

- name: Create web root
  ansible.builtin.file:
    path: /var/www/html
    state: directory
    owner: nginx
    group: nginx
    mode: "0755"

- name: Deploy index page
  ansible.builtin.copy:
    dest: /var/www/html/index.html
    content: |
      <!DOCTYPE html>
      <html>
      <head><title>{{ environment | default('production') }}</title></head>
      <body>
        <h1>{{ environment | default('production') }} - Web App</h1>
        <p>Configured by Ansible</p>
        <p>Server: {{ ansible_hostname }}</p>
      </body>
      </html>
    owner: nginx
    group: nginx
    mode: "0644"

- name: Remove default config
  ansible.builtin.file:
    path: /etc/nginx/conf.d/default.conf
    state: absent
  notify: reload nginx

- name: Start and enable nginx
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: yes

- name: Generate self-signed TLS cert
  ansible.builtin.command:
    cmd: >
      openssl req -x509 -nodes -days 365 -newkey rsa:2048
      -keyout /etc/ssl/private/webapp.key
      -out /etc/ssl/certs/webapp.crt
      -subj "/CN=webapp.{{ environment | default('production') }}.local"
    creates: /etc/ssl/certs/webapp.crt

- name: Set cert permissions
  ansible.builtin.file:
    path: "{{ item }}"
    owner: nginx
    group: nginx
    mode: "0600"
  loop:
    - /etc/ssl/private/webapp.key
    - /etc/ssl/certs/webapp.crt

handlers:
  - name: reload nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

- [ ] **Step 2: Write `roles/nginx/templates/vhost.conf.j2`**

```nginx
server {
    listen 80;
    server_name _;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name _;

    ssl_certificate     /etc/ssl/certs/webapp.crt;
    ssl_certificate_key /etc/ssl/private/webapp.key;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location /health {
        return 200 "OK";
        add_header Content-Type text/plain;
    }
}
```

---
### Task 4: Create postgresql role

**Files:**
- Create: `roles/postgresql/tasks/main.yml`

- [ ] **Step 1: Write `roles/postgresql/tasks/main.yml`**

```yaml
---
- name: Install PostgreSQL
  ansible.builtin.package:
    name:
      - postgresql16
      - postgresql16-server
    state: present

- name: Initialize PostgreSQL
  ansible.builtin.command:
    cmd: /usr/bin/postgresql-16-setup initdb
    creates: /var/lib/pgsql/16/data/PG_VERSION

- name: Start and enable PostgreSQL
  ansible.builtin.service:
    name: postgresql-16
    state: started
    enabled: yes

- name: Configure pg_hba.conf
  ansible.builtin.copy:
    dest: /var/lib/pgsql/16/data/pg_hba.conf
    content: |
      local   all             all                                     peer
      host    all             all             127.0.0.1/32            scram-sha-256
      host    all             all             ::1/128                 scram-sha-256
      host    webapp          webapp          10.0.0.0/8              scram-sha-256
    owner: postgres
    group: postgres
    mode: "0600"
  notify: restart postgresql

- name: Configure postgresql.conf
  ansible.builtin.lineinfile:
    path: /var/lib/pgsql/16/data/postgresql.conf
    regexp: "^{{ item.param }}"
    line: "{{ item.param }} = {{ item.value }}"
  loop:
    - { param: listen_addresses, value: "'*'" }
    - { param: max_connections, value: "100" }
    - { param: shared_buffers, value: "256MB" }
    - { param: log_connections, value: "on" }
    - { param: log_disconnections, value: "on" }
  notify: restart postgresql

- name: Create application database
  community.postgresql.postgresql_db:
    name: "{{ app_db_name | default('webapp') }}"
    state: present
  become_user: postgres

- name: Create application user
  community.postgresql.postgresql_user:
    db: "{{ app_db_name | default('webapp') }}"
    name: "{{ app_db_user | default('webapp') }}"
    password: "{{ app_db_password | default('changeme') }}"
    priv: ALL
    state: present
  become_user: postgres

handlers:
  - name: restart postgresql
    ansible.builtin.service:
      name: postgresql-16
      state: restarted
```

---
### Task 5: Create app_deploy role

**Files:**
- Create: `roles/app_deploy/tasks/main.yml`
- Create: `roles/app_deploy/templates/webapp.service.j2`
- Create: `roles/app_deploy/templates/healthcheck.sh.j2`

- [ ] **Step 1: Write `roles/app_deploy/tasks/main.yml`**

```yaml
---
- name: Create application directory
  ansible.builtin.file:
    path: /opt/webapp
    state: directory
    owner: "{{ app_user | default('webapp') }}"
    group: "{{ app_user | default('webapp') }}"
    mode: "0755"

- name: Deploy application artifact
  ansible.builtin.get_url:
    url: "{{ artifact_url }}"
    dest: /opt/webapp/webapp.jar
    owner: "{{ app_user | default('webapp') }}"
    group: "{{ app_user | default('webapp') }}"
    mode: "0644"
  when: artifact_url is defined

- name: Create application user
  ansible.builtin.user:
    name: "{{ app_user | default('webapp') }}"
    system: yes
    shell: /sbin/nologin
    create_home: no
    state: present

- name: Install systemd unit
  ansible.builtin.template:
    src: webapp.service.j2
    dest: /etc/systemd/system/webapp.service
    owner: root
    group: root
    mode: "0644"
  notify: restart webapp

- name: Create healthcheck script
  ansible.builtin.template:
    src: healthcheck.sh.j2
    dest: /opt/webapp/healthcheck.sh
    owner: root
    group: root
    mode: "0755"

- name: Enable and start webapp
  ansible.builtin.service:
    name: webapp
    state: started
    enabled: yes

- name: Wait for healthcheck
  ansible.builtin.uri:
    url: http://localhost:8080/health
    status_code: 200
  register: result
  until: result.status == 200
  retries: 10
  delay: 3

handlers:
  - name: restart webapp
    ansible.builtin.service:
      name: webapp
      state: restarted
```

- [ ] **Step 2: Write `roles/app_deploy/templates/webapp.service.j2`**

```ini
[Unit]
Description=Web Application
After=network.target

[Service]
Type=simple
User={{ app_user | default('webapp') }}
WorkingDirectory=/opt/webapp
ExecStart=/usr/bin/java -jar /opt/webapp/webapp.jar
Restart=always
RestartSec=10

Environment=DATABASE_URL=jdbc:postgresql://{{ db_host | default('localhost') }}:5432/{{ app_db_name | default('webapp') }}
Environment=DATABASE_USER={{ app_db_user | default('webapp') }}
Environment=DATABASE_PASSWORD={{ app_db_password | default('changeme') }}

[Install]
WantedBy=multi-user.target
```

- [ ] **Step 3: Write `roles/app_deploy/templates/healthcheck.sh.j2`**

```bash
#!/bin/bash
# Healthcheck: returns 0 if app responds OK, 1 otherwise
status=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/health)
if [ "$status" = "200" ]; then
    exit 0
else
    echo "Healthcheck failed: HTTP $status"
    exit 1
fi
```

---
### Task 6: Create hardening role

**Files:**
- Create: `roles/hardening/tasks/main.yml`

- [ ] **Step 1: Write `roles/hardening/tasks/main.yml`**

```yaml
---
- name: Apply OS hardening
  ansible.builtin.include_role:
    name: devsec.hardening.os_hardening
  vars:
    os_hardening_desktop_enable: no
    os_hardening_auth_retries: 5
    os_hardening_auth_lockout_time: 600
    os_hardening_minimal_user: yes

- name: Apply SSH hardening
  ansible.builtin.include_role:
    name: devsec.hardening.ssh_hardening
  vars:
    ssh_hardening_permit_root_login: "no"
    ssh_hardening_password_authentication: "no"
    ssh_hardening_usedns: no
    ssh_hardening_client_alive_count_max: 3
    ssh_hardening_client_alive_interval: 300

- name: Set kernel parameters
  ansible.posix.sysctl:
    name: "{{ item.name }}"
    value: "{{ item.value }}"
    state: present
    reload: yes
  loop:
    - { name: net.ipv4.ip_forward, value: "0" }
    - { name: net.ipv4.conf.all.rp_filter, value: "1" }
    - { name: net.ipv4.conf.default.rp_filter, value: "1" }
    - { name: net.ipv4.tcp_syncookies, value: "1" }
    - { name: kernel.randomize_va_space, value: "2" }
```

---
### Task 7: Create playbooks

**Files:**
- Create: `playbooks/site.yml`
- Create: `playbooks/audit.yml`

- [ ] **Step 1: Write `playbooks/site.yml`**

```yaml
---
- name: Base system configuration
  hosts: all
  become: yes
  roles:
    - common
    - hardening

- name: Configure web servers
  hosts: tag_Name_*webapp*
  become: yes
  roles:
    - nginx
    - app_deploy

- name: Configure database servers
  hosts: tag_Name_*database*
  become: yes
  roles:
    - postgresql
```

- [ ] **Step 2: Write `playbooks/audit.yml`**

```yaml
---
- name: Compliance audit
  hosts: all
  become: yes
  tasks:
    - name: Check SELinux status
      ansible.builtin.command: getenforce
      register: selinux_status
      changed_when: no

    - name: Check firewall status
      ansible.builtin.command: ufw status verbose
      register: ufw_status
      changed_when: no

    - name: Check SSH config
      ansible.builtin.command: sshd -T
      register: sshd_config
      changed_when: no

    - name: Generate audit report
      ansible.builtin.copy:
        dest: /tmp/audit-report-{{ ansible_date_time.date }}.txt
        content: |
          Host: {{ ansible_hostname }}
          Date: {{ ansible_date_time.date }}

          SELinux: {{ selinux_status.stdout }}
          Firewall: {{ ufw_status.stdout }}

          Packages:
          {% for pkg in ansible_facts.packages %}
          - {{ pkg }}: {{ ansible_facts.packages[pkg][0].version }}
          {% endfor %}
        mode: "0644"
```

---
### Task 8: Create Molecule test

**Files:**
- Create: `molecule/default/molecule.yml`
- Create: `molecule/default/converge.yml`
- Create: `molecule/default/verify.yml`

- [ ] **Step 1: Write `molecule/default/molecule.yml`**

```yaml
---
dependency:
  name: galaxy
  options:
    requirements-file: requirements.yml
    roles-path: "${MOLECULE_EPHEMERAL_DIRECTORY}/roles"
    collections-path: "${MOLECULE_EPHEMERAL_DIRECTORY}/collections"
driver:
  name: docker
platforms:
  - name: webapp-ubuntu
    image: geerlingguy/docker-ubuntu2404-ansible:latest
    pre_build_image: true
    groups:
      - all
provisioner:
  name: ansible
  playbooks:
    converge: converge.yml
  config_options:
    defaults:
      gathering: explicit
verifier:
  name: ansible
  env:
    ANSIBLE_PYTHON_INTERPRETER: auto_silent
```

- [ ] **Step 2: Write `molecule/default/converge.yml`**

```yaml
---
- name: Converge
  hosts: all
  become: yes
  tasks:
    - name: Include common role
      ansible.builtin.include_role:
        name: common

    - name: Include nginx role
      ansible.builtin.include_role:
        name: nginx
```

- [ ] **Step 3: Write `molecule/default/verify.yml`**

```yaml
---
- name: Verify
  hosts: all
  become: yes
  tasks:
    - name: Check nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
      register: nginx_status

    - name: Assert nginx is running
      ansible.builtin.assert:
        that:
          - nginx_status.state == "started"
          - nginx_status.enabled

    - name: Check nginx is listening
      ansible.builtin.wait_for:
        port: 80
        timeout: 5

    - name: Check HTTPS is listening
      ansible.builtin.wait_for:
        port: 443
        timeout: 5

    - name: Check health endpoint
      ansible.builtin.uri:
        url: http://localhost/health
        status_code: 200
```

---
### Task 9: Create CI/CD workflows

**Files:**
- Create: `.github/workflows/ci.yml`
- Create: `.github/workflows/deploy.yml`

- [ ] **Step 1: Write `.github/workflows/ci.yml`**

```yaml
name: CI

on:
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install ansible-lint
        run: pip install ansible-lint

      - name: Run ansible-lint
        run: ansible-lint

  molecule-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: |
          pip install molecule molecule-plugins[docker] ansible
          ansible-galaxy collection install -r requirements.yml
          ansible-galaxy role install -r requirements.yml

      - name: Run molecule test
        run: molecule test
```

- [ ] **Step 2: Write `.github/workflows/deploy.yml`**

```yaml
name: Deploy

on:
  push:
    branches: [main]
  repository_dispatch:
    types: [terraform-apply-complete]

env:
  AWS_REGION: us-east-1

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Ansible
        run: |
          pip install ansible boto3 botocore
          ansible-galaxy collection install -r requirements.yml
          ansible-galaxy role install -r requirements.yml

      - name: Configure AWS
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Parse repository_dispatch payload
        if: github.event_name == 'repository_dispatch'
        run: |
          echo '${{ toJSON(github.event.client_payload) }}' > /tmp/payload.json
          echo "Targeting instances from Terraform apply"

      - name: Run playbook
        run: ansible-playbook playbooks/site.yml -v

      - name: Run audit
        run: ansible-playbook playbooks/audit.yml -v
```

---
### Task 10: Initialize git repo

- [ ] **Step 1: Init and commit**

```bash
cd /Users/dominikszabo/Projects/Szabo-Resume/ansible-server-automation
git init
git add -A
git commit -m "feat: initial commit - ansible-server-automation"
```
