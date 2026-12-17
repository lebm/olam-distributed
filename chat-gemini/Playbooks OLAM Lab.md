# **Playbooks OLAM Lab**

[https\://gemini.google.com/app/94296c7e3355e602](https://gemini.google.com/app/94296c7e3355e602)

*User prompt: Objetivo Criar um laboratório para OLAM (https\://docs.oracle.com/en/operating-systems/oracle-linux-automation-manager/index.html). Contexto Uma máquina deployer Ansible que rodará os playbooks de instalação e configuração das outras máquinas. O acesso já está configurado por chave ssh. Serão dois control nodes e dois worker nodes Um private automate hub Duas máquinas DB PostgreSQL, uma primary e outra standby fazendo replicação fisica. Todo o acesso a internet deve ser feito pelo servidor de nome proxy rodando squid As máquinas já existem e rodam Oracle Linux 9\. Entregas Playbooks para instalação do ambiente Usa grupos no inventário de nomes control, worker, db e pah (Private automation hub) Playbooks independentes por camadas: rede mesh (receptor), serviços do olam, instalação e configuração dos bancos PostgreSQL. Instalação e configuração do pah Gere os playbooks Ansible para atender a sessão Entregas acima.*

Response: Aqui está um conjunto modular de **playbooks Ansible** (um por camada) estruturado para um laboratório em **Oracle Linux 9** com os grupos control, worker, db e pah, suporte a proxy HTTP/HTTPS (proxy) e replicação física streaming entre primary e standby no PostgreSQL.

**Nota de laboratório:** Os nomes de pacotes, coleções e parâmetros exatos do **Oracle Linux Automation Manager (OLAM)** e do **Oracle Linux Private Automation Hub (OLPAH)** podem variar conforme a versão minor/release do repositório Oracle Linux 9\. Revise os nomes de pacotes/coleções do seu canal/repositório local ou espelho antes da execução em produção.

### **Estrutura sugerida no deployer**

`olam-lab/`  
`├── inventory/`  
`│   ├── hosts.yml`  
`│   └── group_vars/`  
`│       ├── all.yml`  
`│       └── db.yml`  
`├── 01_postgres_replication.yml`  
`├── 02_mesh_receptor.yml`  
`├── 03_olam_services.yml`  
`└── 04_pah_install.yml`

### **Inventário e variáveis base (inventory/hosts.yml e group\_vars/all.yml)**

`# inventory/hosts.yml`  
`all:`  
  `vars:`  
    `ansible_user: opc`  
    `ansible_become: true`  
    `proxy_host: proxy.lab.local`  
    `proxy_port: 3128`  
    `http_proxy_url: "http://{{ proxy_host }}:{{ proxy_port }}"`  
    `https_proxy_url: "http://{{ proxy_host }}:{{ proxy_port }}"`  
    `no_proxy_list: "localhost,127.0.0.1,.lab.local"`

  `children:`  
    `control:`  
      `hosts:`  
        `olam-ctrl-01.lab.local:`  
          `receptor_node_id: olam-ctrl-01.lab.local`  
          `receptor_role: control`  
        `olam-ctrl-02.lab.local:`  
          `receptor_node_id: olam-ctrl-02.lab.local`  
          `receptor_role: control`

    `worker:`  
      `hosts:`  
        `olam-wrk-01.lab.local:`  
          `receptor_node_id: olam-wrk-01.lab.local`  
          `receptor_role: execution`  
        `olam-wrk-02.lab.local:`  
          `receptor_node_id: olam-wrk-02.lab.local`  
          `receptor_role: execution`

    `db:`  
      `hosts:`  
        `pg-primary.lab.local:`  
          `pg_role: primary`  
        `pg-standby.lab.local:`  
          `pg_role: standby`

    `pah:`  
      `hosts:`  
        `olpah-01.lab.local:`

`# inventory/group_vars/all.yml`  
`---`  
`configure_system_proxy: true`

`# inventory/group_vars/db.yml`  
`---`  
`pg_version: "16"`  
`pg_data_dir: "/var/lib/pgsql/{{ pg_version }}/data"`  
`pg_bin_dir: "/usr/pgsql-{{ pg_version }}/bin"`  
`pg_service_name: "postgresql-{{ pg_version }}"`  
`pg_primary_host: "pg-primary.lab.local"`  
`pg_replicator_user: "replicator"`  
`pg_replicator_password: "ChangeMe_ReplPass_2026!"`  
`pg_olam_db_name: "olam"`  
`pg_olam_db_user: "olam"`  
`pg_olam_db_password: "ChangeMe_OlamPass_2026!"`  
`pg_pah_db_name: "automationhub"`  
`pg_pah_db_user: "pah"`  
`pg_pah_db_password: "ChangeMe_PahPass_2026!"`  
`pg_allowed_cidr: "10.0.0.0/8"`

### **1\. Playbook: Instalação e configuração do PostgreSQL (01\_postgres\_replication.yml)**

Instala o PostgreSQL no grupo db, configura parâmetros de replicação streaming no primary, cria o usuário de replicação e os bancos/usuários para OLAM e PAH, e inicializa o standby via pg\_basebackup.

`---`  
`- name: Camada 1 - Instalacao e replicacao fisica PostgreSQL`  
  `hosts: db`  
  `become: true`

  `pre_tasks:`  
    `- name: Configurar proxy no DNF e ambiente do sistema`  
      `when: configure_system_proxy | bool`  
      `block:`  
        `- name: Configurar proxy no /etc/dnf/dnf.conf`  
          `ansible.builtin.lineinfile:`  
            `path: /etc/dnf/dnf.conf`  
            `regexp: '^proxy='`  
            `line: "proxy={{ http_proxy_url }}"`

        `- name: Configurar variaveis de proxy em /etc/environment`  
          `ansible.builtin.copy:`  
            `dest: /etc/environment`  
            `mode: "0644"`  
            `content: |`  
              `http_proxy={{ http_proxy_url }}`  
              `https_proxy={{ https_proxy_url }}`  
              `HTTP_PROXY={{ http_proxy_url }}`  
              `HTTPS_PROXY={{ https_proxy_url }}`  
              `no_proxy={{ no_proxy_list }}`  
              `NO_PROXY={{ no_proxy_list }}`

  `tasks:`  
    `- name: Instalar repositorio oficial PostgreSQL para EL9`  
      `ansible.builtin.dnf:`  
        `name: "https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm"`  
        `state: present`  
        `disable_gpg_check: true`

    `- name: Desabilitar modulo postgresql padrao do EL9 se ativo`  
      `ansible.builtin.command:`  
        `cmd: dnf -qy module disable postgresql`  
      `changed_when: false`

    `- name: Instalar servidor e cliente PostgreSQL`  
      `ansible.builtin.dnf:`  
        `name:`  
          `- "postgresql{{ pg_version }}-server"`  
          `- "postgresql{{ pg_version }}-contrib"`  
          `- python3-psycopg2`  
        `state: present`

    `- name: Configurar primary PostgreSQL`  
      `when: pg_role == 'primary'`  
      `block:`  
        `- name: Inicializar cluster PostgreSQL no primary se necessario`  
          `ansible.builtin.command:`  
            `cmd: "{{ pg_bin_dir }}/postgresql-{{ pg_version }}-setup initdb"`  
            `creates: "{{ pg_data_dir }}/PG_VERSION"`

        `- name: Ajustar postgresql.conf para replicacao streaming`  
          `ansible.builtin.blockinfile:`  
            `path: "{{ pg_data_dir }}/postgresql.conf"`  
            `marker: "# {mark} ANSIBLE LAB PG REPLICATION"`  
            `block: |`  
              `listen_addresses = '*'`  
              `wal_level = replica`  
              `max_wal_senders = 10`  
              `max_replication_slots = 10`  
              `hot_standby = on`  
              `synchronous_commit = on`  
          `notify: Reiniciar postgresql`

        `- name: Configurar pg_hba.conf para rede do laboratorio e replicacao`  
          `ansible.builtin.blockinfile:`  
            `path: "{{ pg_data_dir }}/pg_hba.conf"`  
            `marker: "# {mark} ANSIBLE LAB HBA"`  
            `insertbefore: "^# TYPE"`  
            `block: |`  
              `host    replication     {{ pg_replicator_user }}    {{ pg_allowed_cidr }}        scram-sha-256`  
              `host    all             all                         {{ pg_allowed_cidr }}        scram-sha-256`  
          `notify: Reiniciar postgresql`

        `- name: Iniciar e habilitar servico PostgreSQL no primary`  
          `ansible.builtin.systemd:`  
            `name: "{{ pg_service_name }}"`  
            `state: started`  
            `enabled: true`

        `- name: Criar role de replicacao`  
          `become_user: postgres`  
          `community.postgresql.postgresql_user:`  
            `name: "{{ pg_replicator_user }}"`  
            `password: "{{ pg_replicator_password }}"`  
            `role_attr_flags: "REPLICATION,LOGIN"`

        `- name: Criar roles e bancos para OLAM e PAH`  
          `become_user: postgres`  
          `block:`  
            `- name: Criar usuario OLAM`  
              `community.postgresql.postgresql_user:`  
                `name: "{{ pg_olam_db_user }}"`  
                `password: "{{ pg_olam_db_password }}"`

            `- name: Criar banco OLAM`  
              `community.postgresql.postgresql_db:`  
                `name: "{{ pg_olam_db_name }}"`  
                `owner: "{{ pg_olam_db_user }}"`

            `- name: Criar usuario PAH`  
              `community.postgresql.postgresql_user:`  
                `name: "{{ pg_pah_db_user }}"`  
                `password: "{{ pg_pah_db_password }}"`

            `- name: Criar banco PAH`  
              `community.postgresql.postgresql_db:`  
                `name: "{{ pg_pah_db_name }}"`  
                `owner: "{{ pg_pah_db_user }}"`

    `- name: Configurar standby PostgreSQL via replicacao fisica`  
      `when: pg_role == 'standby'`  
      `block:`  
        `- name: Parar servico PostgreSQL no standby antes do basebackup`  
          `ansible.builtin.systemd:`  
            `name: "{{ pg_service_name }}"`  
            `state: stopped`  
          `failed_when: false`

        `- name: Verificar se standby ja esta configurado`  
          `ansible.builtin.stat:`  
            `path: "{{ pg_data_dir }}/standby.signal"`  
          `register: standby_signal`

        `- name: Limpar PGDATA do standby antes do pg_basebackup`  
          `ansible.builtin.file:`  
            `path: "{{ pg_data_dir }}"`  
            `state: absent`  
          `when: not standby_signal.stat.exists`

        `- name: Executar pg_basebackup a partir do primary`  
          `become_user: postgres`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `PGPASSWORD="{{ pg_replicator_password }}" {{ pg_bin_dir }}/pg_basebackup \`  
              `-h {{ pg_primary_host }} \`  
              `-U {{ pg_replicator_user }} \`  
              `-D {{ pg_data_dir }} \`  
              `-Fp -Xs -R -P`  
          `args:`  
            `executable: /bin/bash`  
            `creates: "{{ pg_data_dir }}/standby.signal"`

        `- name: Ajustar primary_conninfo no postgresql.auto.conf do standby`  
          `ansible.builtin.lineinfile:`  
            `path: "{{ pg_data_dir }}/postgresql.auto.conf"`  
            `regexp: '^primary_conninfo'`  
            `line: "primary_conninfo = 'host={{ pg_primary_host }} port=5432 user={{ pg_replicator_user }} password={{ pg_replicator_password }}'"`

        `- name: Iniciar e habilitar servico PostgreSQL no standby`  
          `ansible.builtin.systemd:`  
            `name: "{{ pg_service_name }}"`  
            `state: started`  
            `enabled: true`

  `handlers:`  
    `- name: Reiniciar postgresql`  
      `ansible.builtin.systemd:`  
        `name: "{{ pg_service_name }}"`  
        `state: restarted`

### **2\. Playbook: Rede mesh / Receptor (02\_mesh\_receptor.yml)**

Configura o proxy nos grupos control e worker, instala o receptor e gera uma configuração base de malha onde os worker nodes conectam ao control node primário via TCP na porta 27199 (ajuste TLS/certificados conforme a política do seu lab).

`---`  
`- name: Camada 2 - Rede mesh (Receptor) nos control e worker nodes`  
  `hosts: control:worker`  
  `become: true`

  `vars:`  
    `receptor_mesh_port: 27199`  
    `receptor_primary_control: "{{ groups['control'][0] }}"`

  `tasks:`  
    `- name: Configurar proxy no DNF para control e worker`  
      `when: configure_system_proxy | bool`  
      `ansible.builtin.lineinfile:`  
        `path: /etc/dnf/dnf.conf`  
        `regexp: '^proxy='`  
        `line: "proxy={{ http_proxy_url }}"`

    `- name: Instalar pacote receptor e ferramentas de suporte`  
      `ansible.builtin.dnf:`  
        `name:`  
          `- receptor`  
          `- podman`  
          `- rsync`  
          `- git`  
        `state: present`

    `- name: Garantir diretorio de configuracao do Receptor`  
      `ansible.builtin.file:`  
        `path: /etc/receptor`  
        `state: directory`  
        `owner: receptor`  
        `group: receptor`  
        `mode: "0750"`

    `- name: Gerar receptor.conf para control nodes`  
      `when: "'control' in group_names"`  
      `ansible.builtin.copy:`  
        `dest: /etc/receptor/receptor.conf`  
        `owner: receptor`  
        `group: receptor`  
        `mode: "0640"`  
        `content: |`  
          `---`  
          `- node:`  
              `id: {{ receptor_node_id }}`  
          `- log-level: info`  
          `- tcp-listener:`  
              `port: {{ receptor_mesh_port }}`  
          `- control-service:`  
              `service: control`  
              `filename: /var/run/receptor/receptor.sock`  
          `- work-command:`  
              `worktype: ansible-runner`  
              `command: ansible-runner`  
              `params: worker`  
              `allowruntimeparams: true`  
      `notify: Reiniciar receptor`

    `- name: Gerar receptor.conf para worker nodes`  
      `when: "'worker' in group_names"`  
      `ansible.builtin.copy:`  
        `dest: /etc/receptor/receptor.conf`  
        `owner: receptor`  
        `group: receptor`  
        `mode: "0640"`  
        `content: |`  
          `---`  
          `- node:`  
              `id: {{ receptor_node_id }}`  
          `- log-level: info`  
          `- tcp-peer:`  
              `address: {{ receptor_primary_control }}:{{ receptor_mesh_port }}`  
              `redial: true`  
          `- work-command:`  
              `worktype: ansible-runner`  
              `command: ansible-runner`  
              `params: worker`  
              `allowruntimeparams: true`  
      `notify: Reiniciar receptor`

    `- name: Habilitar e iniciar servico receptor`  
      `ansible.builtin.systemd:`  
        `name: receptor`  
        `state: started`  
        `enabled: true`

  `handlers:`  
    `- name: Reiniciar receptor`  
      `ansible.builtin.systemd:`  
        `name: receptor`  
        `state: restarted`

### **3\. Playbook: Serviços do OLAM (03\_olam\_services.yml)**

Instala os componentes e serviços do **OLAM** nos control nodes, configura variáveis de proxy para os serviços/containers e habilita os serviços do OLAM apontando para o banco PostgreSQL (pg-primary.lab.local).

`---`  
`- name: Camada 3 - Instalacao e configuracao dos servicos do OLAM`  
  `hosts: control`  
  `become: true`

  `vars:`  
    `olam_packages:`  
      `- oracle-linux-automation-manager`  
    `olam_services:`  
      `- olam-web`  
      `- olam-dispatcher`  
      `- olam-callback-receiver`  
    `olam_secret_key: "TroqueEstaChaveSecretaPorUmaForte_2026"`

  `tasks:`  
    `- name: Garantir configuracao de proxy no DNF`  
      `when: configure_system_proxy | bool`  
      `ansible.builtin.lineinfile:`  
        `path: /etc/dnf/dnf.conf`  
        `regexp: '^proxy='`  
        `line: "proxy={{ http_proxy_url }}"`

    `- name: Instalar pacotes do OLAM`  
      `ansible.builtin.dnf:`  
        `name: "{{ olam_packages }}"`  
        `state: present`

    `- name: Configurar variaveis de proxy para servicos systemd do OLAM`  
      `when: configure_system_proxy | bool`  
      `ansible.builtin.copy:`  
        `dest: /etc/systemd/system.conf.d/proxy.conf`  
        `mode: "0644"`  
        `content: |`  
          `[Manager]`  
          `DefaultEnvironment="http_proxy={{ http_proxy_url }}" "https_proxy={{ https_proxy_url }}" "no_proxy={{ no_proxy_list }}"`  
      `register: systemd_proxy_conf`

    `- name: Recarregar systemd daemon se proxy foi alterado`  
      `ansible.builtin.systemd:`  
        `daemon_reload: true`  
      `when: systemd_proxy_conf.changed`

    `- name: Configurar parametros de conexao ao PostgreSQL e segredos do OLAM`  
      `ansible.builtin.copy:`  
        `dest: /etc/tower/conf.d/lab-postgres.py`  
        `owner: root`  
        `group: awx`  
        `mode: "0640"`  
        `content: |`  
          `DATABASES = {`  
              `'default': {`  
                  `'ATOMIC_REQUESTS': True,`  
                  `'ENGINE': 'django.db.backends.postgresql',`  
                  `'NAME': '{{ pg_olam_db_name }}',`  
                  `'USER': '{{ pg_olam_db_user }}',`  
                  `'PASSWORD': '{{ pg_olam_db_password }}',`  
                  `'HOST': '{{ pg_primary_host }}',`  
                  `'PORT': '5432',`  
              `}`  
          `}`  
          `SECRET_KEY = '{{ olam_secret_key }}'`  
      `notify: Reiniciar servicos olam`

    `- name: Executar migracoes de banco no primeiro control node`  
      `when: inventory_hostname == groups['control'][0]`  
      `ansible.builtin.command:`  
        `cmd: awx-manage migrate --noinput`  
      `changed_when: true`

    `- name: Habilitar e iniciar servicos do OLAM`  
      `ansible.builtin.systemd:`  
        `name: "{{ item }}"`  
        `state: started`  
        `enabled: true`  
      `loop: "{{ olam_services }}"`

  `handlers:`  
    `- name: Reiniciar servicos olam`  
      `ansible.builtin.systemd:`  
        `name: "{{ item }}"`  
        `state: restarted`  
      `loop: "{{ olam_services }}"`

### **4\. Playbook: Instalação e configuração do PAH (04\_pah\_install.yml)**

Instala e configura o **Private Automation Hub** (OLPAH) no host do grupo pah, aplicando proxy HTTP/HTTPS e apontando o banco de dados para pg-primary.lab.local.

`---`  
`- name: Camada 4 - Instalacao e configuracao do Private Automation Hub (PAH)`  
  `hosts: pah`  
  `become: true`

  `vars:`  
    `pah_packages:`  
      `- oracle-linux-automation-hub`  
    `pah_services:`  
      `- pulpcore-api`  
      `- pulpcore-content`  
      `- pulpcore-worker@1`  
      `- pulpcore-worker@2`  
      `- nginx`

  `tasks:`  
    `- name: Garantir configuracao de proxy no DNF`  
      `when: configure_system_proxy | bool`  
      `ansible.builtin.lineinfile:`  
        `path: /etc/dnf/dnf.conf`  
        `regexp: '^proxy='`  
        `line: "proxy={{ http_proxy_url }}"`

    `- name: Configurar variaveis de proxy no ambiente do PAH`  
      `when: configure_system_proxy | bool`  
      `ansible.builtin.copy:`  
        `dest: /etc/sysconfig/pulpcore`  
        `mode: "0640"`  
        `content: |`  
          `http_proxy={{ http_proxy_url }}`  
          `https_proxy={{ https_proxy_url }}`  
          `HTTP_PROXY={{ http_proxy_url }}`  
          `HTTPS_PROXY={{ https_proxy_url }}`  
          `no_proxy={{ no_proxy_list }}`  
          `NO_PROXY={{ no_proxy_list }}`  
      `notify: Reiniciar servicos pah`

    `- name: Instalar pacotes do Private Automation Hub`  
      `ansible.builtin.dnf:`  
        `name: "{{ pah_packages }}"`  
        `state: present`

    `- name: Garantir diretorio de configuracao do Pulpcore`  
      `ansible.builtin.file:`  
        `path: /etc/pulp/conf.d`  
        `state: directory`  
        `mode: "0750"`

    `- name: Configurar banco PostgreSQL externo no PAH`  
      `ansible.builtin.copy:`  
        `dest: /etc/pulp/conf.d/database.toml`  
        `mode: "0640"`  
        `content: |`  
          `[database]`  
          `name = "{{ pg_pah_db_name }}"`  
          `user = "{{ pg_pah_db_user }}"`  
          `password = "{{ pg_pah_db_password }}"`  
          `host = "{{ pg_primary_host }}"`  
          `port = "5432"`  
      `notify: Reiniciar servicos pah`

    `- name: Executar migracoes do banco do PAH`  
      `ansible.builtin.command:`  
        `cmd: pulpcore-manager migrate --noinput`  
      `changed_when: true`

    `- name: Habilitar e iniciar servicos do PAH`  
      `ansible.builtin.systemd:`  
        `name: "{{ item }}"`  
        `state: started`  
        `enabled: true`  
      `loop: "{{ pah_services }}"`

  `handlers:`  
    `- name: Reiniciar servicos pah`  
      `ansible.builtin.systemd:`  
        `name: "{{ item }}"`  
        `state: restarted`  
      `loop: "{{ pah_services }}"`

### **Ordem de execução a partir do deployer**

`ansible-playbook -i inventory/hosts.yml 01_postgres_replication.yml`  
`ansible-playbook -i inventory/hosts.yml 02_mesh_receptor.yml`  
`ansible-playbook -i inventory/hosts.yml 03_olam_services.yml`  
`ansible-playbook -i inventory/hosts.yml 04_pah_install.yml`

---

*User prompt: Preciso usar o pacote PostgreSQL 16 do repositório do OL9, não posso usar pacotes externos. Isso vale para qualquer pacote.*

Response: Entendido: **somente pacotes nativos dos repositórios configurados do Oracle Linux 9 (OL9)**—sem RPMs externos (como pgdg-redhat-repo-latest.noarch.rpm) nem fontes fora dos canais/repositórios do OL9.

No OL9, o PostgreSQL 16 é habilitado via módulo DNF (postgresql:16), com serviço padrão postgresql, PGDATA em /var/lib/pgsql/data e binários em /usr/bin (postgresql-setup, pg\_basebackup, etc.).

Abaixo estão inventory/group\_vars/db.yml e o playbook 01\_postgres\_replication.yml ajustados para usar exclusivamente os pacotes e caminhos nativos do OL9.

### **Variáveis atualizadas para OL9 (inventory/group\_vars/db.yml)**

`---`  
`pg_module_stream: "16"`  
`pg_data_dir: "/var/lib/pgsql/data"`  
`pg_bin_dir: "/usr/bin"`  
`pg_service_name: "postgresql"`  
`pg_primary_host: "pg-primary.lab.local"`  
`pg_replicator_user: "replicator"`  
`pg_replicator_password: "ChangeMe_ReplPass_2026!"`  
`pg_olam_db_name: "olam"`  
`pg_olam_db_user: "olam"`  
`pg_olam_db_password: "ChangeMe_OlamPass_2026!"`  
`pg_pah_db_name: "automationhub"`  
`pg_pah_db_user: "pah"`  
`pg_pah_db_password: "ChangeMe_PahPass_2026!"`  
`pg_allowed_cidr: "10.0.0.0/8"`

### **Playbook PostgreSQL 16 via módulo nativo OL9 (01\_postgres\_replication.yml)**

`---`  
`- name: Camada 1 - Instalacao e replicacao fisica PostgreSQL (repositorios OL9)`  
  `hosts: db`  
  `become: true`

  `pre_tasks:`  
    `- name: Configurar proxy no DNF e ambiente do sistema`  
      `when: configure_system_proxy | bool`  
      `block:`  
        `- name: Configurar proxy no /etc/dnf/dnf.conf`  
          `ansible.builtin.lineinfile:`  
            `path: /etc/dnf/dnf.conf`  
            `regexp: '^proxy='`  
            `line: "proxy={{ http_proxy_url }}"`

        `- name: Configurar variaveis de proxy em /etc/environment`  
          `ansible.builtin.copy:`  
            `dest: /etc/environment`  
            `mode: "0644"`  
            `content: |`  
              `http_proxy={{ http_proxy_url }}`  
              `https_proxy={{ https_proxy_url }}`  
              `HTTP_PROXY={{ http_proxy_url }}`  
              `HTTPS_PROXY={{ https_proxy_url }}`  
              `no_proxy={{ no_proxy_list }}`  
              `NO_PROXY={{ no_proxy_list }}`

  `tasks:`  
    `- name: Habilitar stream postgresql:{{ pg_module_stream }} no modulo DNF do OL9`  
      `ansible.builtin.command:`  
        `cmd: "dnf -qy module enable postgresql:{{ pg_module_stream }}"`  
      `register: pg_module_enable`  
      `changed_when: "'Enabling a module' in pg_module_enable.stdout or pg_module_enable.rc == 0"`

    `- name: Instalar servidor PostgreSQL e python3-psycopg2 dos repositorios OL9`  
      `ansible.builtin.dnf:`  
        `name:`  
          `- postgresql-server`  
          `- postgresql-contrib`  
          `- python3-psycopg2`  
        `state: present`

    `- name: Configurar primary PostgreSQL`  
      `when: pg_role == 'primary'`  
      `block:`  
        `- name: Inicializar cluster PostgreSQL no primary se necessario`  
          `ansible.builtin.command:`  
            `cmd: "{{ pg_bin_dir }}/postgresql-setup --initdb"`  
            `creates: "{{ pg_data_dir }}/PG_VERSION"`

        `- name: Ajustar postgresql.conf para replicacao streaming`  
          `ansible.builtin.blockinfile:`  
            `path: "{{ pg_data_dir }}/postgresql.conf"`  
            `marker: "# {mark} ANSIBLE LAB PG REPLICATION"`  
            `block: |`  
              `listen_addresses = '*'`  
              `wal_level = replica`  
              `max_wal_senders = 10`  
              `max_replication_slots = 10`  
              `hot_standby = on`  
              `synchronous_commit = on`  
          `notify: Reiniciar postgresql`

        `- name: Configurar pg_hba.conf para rede do laboratorio e replicacao`  
          `ansible.builtin.blockinfile:`  
            `path: "{{ pg_data_dir }}/pg_hba.conf"`  
            `marker: "# {mark} ANSIBLE LAB HBA"`  
            `insertbefore: "^# TYPE"`  
            `block: |`  
              `host    replication     {{ pg_replicator_user }}    {{ pg_allowed_cidr }}        scram-sha-256`  
              `host    all             all                         {{ pg_allowed_cidr }}        scram-sha-256`  
          `notify: Reiniciar postgresql`

        `- name: Iniciar e habilitar servico PostgreSQL no primary`  
          `ansible.builtin.systemd:`  
            `name: "{{ pg_service_name }}"`  
            `state: started`  
            `enabled: true`

        `- name: Criar role de replicacao`  
          `become_user: postgres`  
          `community.postgresql.postgresql_user:`  
            `name: "{{ pg_replicator_user }}"`  
            `password: "{{ pg_replicator_password }}"`  
            `role_attr_flags: "REPLICATION,LOGIN"`

        `- name: Criar roles e bancos para OLAM e PAH`  
          `become_user: postgres`  
          `block:`  
            `- name: Criar usuario OLAM`  
              `community.postgresql.postgresql_user:`  
                `name: "{{ pg_olam_db_user }}"`  
                `password: "{{ pg_olam_db_password }}"`

            `- name: Criar banco OLAM`  
              `community.postgresql.postgresql_db:`  
                `name: "{{ pg_olam_db_name }}"`  
                `owner: "{{ pg_olam_db_user }}"`

            `- name: Criar usuario PAH`  
              `community.postgresql.postgresql_user:`  
                `name: "{{ pg_pah_db_user }}"`  
                `password: "{{ pg_pah_db_password }}"`

            `- name: Criar banco PAH`  
              `community.postgresql.postgresql_db:`  
                `name: "{{ pg_pah_db_name }}"`  
                `owner: "{{ pg_pah_db_user }}"`

    `- name: Configurar standby PostgreSQL via replicacao fisica`  
      `when: pg_role == 'standby'`  
      `block:`  
        `- name: Parar servico PostgreSQL no standby antes do basebackup`  
          `ansible.builtin.systemd:`  
            `name: "{{ pg_service_name }}"`  
            `state: stopped`  
          `failed_when: false`

        `- name: Verificar se standby ja esta configurado`  
          `ansible.builtin.stat:`  
            `path: "{{ pg_data_dir }}/standby.signal"`  
          `register: standby_signal`

        `- name: Limpar PGDATA do standby antes do pg_basebackup`  
          `ansible.builtin.file:`  
            `path: "{{ pg_data_dir }}"`  
            `state: absent`  
          `when: not standby_signal.stat.exists`

        `- name: Executar pg_basebackup a partir do primary`  
          `become_user: postgres`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `PGPASSWORD="{{ pg_replicator_password }}" {{ pg_bin_dir }}/pg_basebackup \`  
              `-h {{ pg_primary_host }} \`  
              `-U {{ pg_replicator_user }} \`  
              `-D {{ pg_data_dir }} \`  
              `-Fp -Xs -R -P`  
          `args:`  
            `executable: /bin/bash`  
            `creates: "{{ pg_data_dir }}/standby.signal"`

        `- name: Ajustar primary_conninfo no postgresql.auto.conf do standby`  
          `ansible.builtin.lineinfile:`  
            `path: "{{ pg_data_dir }}/postgresql.auto.conf"`  
            `regexp: '^primary_conninfo'`  
            `line: "primary_conninfo = 'host={{ pg_primary_host }} port=5432 user={{ pg_replicator_user }} password={{ pg_replicator_password }}'"`

        `- name: Iniciar e habilitar servico PostgreSQL no standby`  
          `ansible.builtin.systemd:`  
            `name: "{{ pg_service_name }}"`  
            `state: started`  
            `enabled: true`

  `handlers:`  
    `- name: Reiniciar postgresql`  
      `ansible.builtin.systemd:`  
        `name: "{{ pg_service_name }}"`  
        `state: restarted`

Os demais playbooks (02\_mesh\_receptor.yml, 03\_olam\_services.yml e 04\_pah\_install.yml) já utilizam ansible.builtin.dnf sem repositórios externos adicionados no playbook—basta garantir que os canais/repositórios do OL9 para OLAM, Receptor e OLPAH estejam habilitados nas máquinas ou via dnf config-manager nos repositórios já cadastrados no sistema.

---

*User prompt: O playbook da rede mesh já está associando os workers nodes aos control nodes?*

Response: **Parcialmente — ele cria a conexão TCP de saída dos workers para o primeiro control node, mas ainda não forma uma malha completa nem autentica a associação.**

No 02\_mesh\_receptor.yml anterior, cada worker tem apenas um tcp-peer apontando para {{ groups\['control'\]\[0\] }}:27199. Isso tem três limitações práticas no cenário com **dois control nodes** e **dois worker nodes**:

> 1. **Sem redundância no control plane:** se olam-ctrl-01 cair ou ficar inacessível, os workers não têm tcp-peer configurado para olam-ctrl-02 (a menos que os control nodes façam peer entre si e roteiem o tráfego).  
> 2. **Sem TLS / autenticação mútua:** não há certificados ou identidades configuradas na malha Receptor, o que em ambientes reais/seguros costuma bloquear ou exigir configuração TLS explícita.  
> 3. **Sem verificação da malha:** o playbook sobe o serviço receptor, mas não valida se a conexão/topologia ficou ativa (por exemplo, via receptorctl).

### **Como ajustar o 02\_mesh\_receptor.yml para associar os workers aos control nodes com redundância**

Você pode conectar cada worker a **todos** os hosts do grupo control (em vez de apenas groups\['control'\]\[0\]) e, opcionalmente, interligar os control nodes entre si. Abaixo está a versão ajustada mantendo apenas pacotes do OL9:

`---`  
`- name: Camada 2 - Rede mesh (Receptor) nos control e worker nodes`  
  `hosts: control:worker`  
  `become: true`

  `vars:`  
    `receptor_mesh_port: 27199`  
    `receptor_control_peers: "{{ groups['control'] }}"`

  `tasks:`  
    `- name: Configurar proxy no DNF para control e worker`  
      `when: configure_system_proxy | bool`  
      `ansible.builtin.lineinfile:`  
        `path: /etc/dnf/dnf.conf`  
        `regexp: '^proxy='`  
        `line: "proxy={{ http_proxy_url }}"`

    `- name: Instalar pacote receptor e ferramentas de suporte`  
      `ansible.builtin.dnf:`  
        `name:`  
          `- receptor`  
          `- podman`  
          `- rsync`  
          `- git`  
        `state: present`

    `- name: Garantir diretorio de configuracao do Receptor`  
      `ansible.builtin.file:`  
        `path: /etc/receptor`  
        `state: directory`  
        `owner: receptor`  
        `group: receptor`  
        `mode: "0750"`

    `- name: Gerar receptor.conf para control nodes`  
      `when: "'control' in group_names"`  
      `ansible.builtin.copy:`  
        `dest: /etc/receptor/receptor.conf`  
        `owner: receptor`  
        `group: receptor`  
        `mode: "0640"`  
        `content: |`  
          `---`  
          `- node:`  
              `id: {{ receptor_node_id }}`  
          `- log-level: info`  
          `- tcp-listener:`  
              `port: {{ receptor_mesh_port }}`  
          `- control-service:`  
              `service: control`  
              `filename: /var/run/receptor/receptor.sock`  
          `- work-command:`  
              `worktype: ansible-runner`  
              `command: ansible-runner`  
              `params: worker`  
              `allowruntimeparams: true`  
      `notify: Reiniciar receptor`

    `- name: Gerar receptor.conf para worker nodes com peers em todos os control nodes`  
      `when: "'worker' in group_names"`  
      `ansible.builtin.copy:`  
        `dest: /etc/receptor/receptor.conf`  
        `owner: receptor`  
        `group: receptor`  
        `mode: "0640"`  
        `content: |`  
          `---`  
          `- node:`  
              `id: {{ receptor_node_id }}`  
          `- log-level: info`  
          `{% for ctrl_host in receptor_control_peers %}`  
          `- tcp-peer:`  
              `address: {{ ctrl_host }}:{{ receptor_mesh_port }}`  
              `redial: true`  
          `{% endfor %}`  
          `- work-command:`  
              `worktype: ansible-runner`  
              `command: ansible-runner`  
              `params: worker`  
              `allowruntimeparams: true`  
      `notify: Reiniciar receptor`

    `- name: Habilitar e iniciar servico receptor`  
      `ansible.builtin.systemd:`  
        `name: receptor`  
        `state: started`  
        `enabled: true`

  `handlers:`  
    `- name: Reiniciar receptor`  
      `ansible.builtin.systemd:`  
        `name: receptor`  
        `state: restarted`

Para conferir se os workers aparecem conectados na malha a partir de um control node, rode:

`receptorctl -s /var/run/receptor/receptor.sock status`

---

*User prompt: Atualize o playbook 02\_mesh\_receptor.yml para incluir certificados TLS, autenticação mútua entre control e worker nodes e verificação do status da malha.*

Response: Abaixo está o 02\_mesh\_receptor.yml atualizado para usar apenas pacotes nativos do OL9 (incluindo openssl para gerar a CA interna e os certificados de cada nó), configurar **TLS e autenticação mútua (mTLS)** via tls-server / tls-client no Receptor e executar a verificação do status da malha com receptorctl.

**Nota sobre PKI de laboratório:** O playbook gera uma CA local e emite certificados assinados no deployer (ou via delegate\_to: localhost) e os distribui para /etc/receptor/tls/ em control e worker. Em produção, prefira uma PKI interna ou ferramenta de gestão de segredos dedicada.

### **Playbook atualizado (02\_mesh\_receptor.yml)**

`---`  
`- name: Camada 2 - Rede mesh (Receptor) com mTLS e verificacao`  
  `hosts: control:worker`  
  `become: true`

  `vars:`  
    `receptor_mesh_port: 27199`  
    `receptor_control_peers: "{{ groups['control'] }}"`  
    `receptor_tls_dir: /etc/receptor/tls`  
    `receptor_pki_local_dir: /tmp/olam-lab-receptor-pki`

  `pre_tasks:`  
    `- name: Configurar proxy no DNF para control e worker`  
      `when: configure_system_proxy | bool`  
      `ansible.builtin.lineinfile:`  
        `path: /etc/dnf/dnf.conf`  
        `regexp: '^proxy='`  
        `line: "proxy={{ http_proxy_url }}"`

    `- name: Gerar CA interna e certificados por no para mTLS (no deployer/localhost)`  
      `become: false`  
      `delegate_to: localhost`  
      `run_once: true`  
      `block:`  
        `- name: Garantir diretorio local de PKI do Receptor`  
          `ansible.builtin.file:`  
            `path: "{{ receptor_pki_local_dir }}"`  
            `state: directory`  
            `mode: "0700"`

        `- name: Gerar chave privada da CA do Receptor`  
          `ansible.builtin.command:`  
            `cmd: openssl genrsa -out "{{ receptor_pki_local_dir }}/ca.key" 4096`  
            `creates: "{{ receptor_pki_local_dir }}/ca.key"`

        `- name: Gerar certificado raiz da CA do Receptor`  
          `ansible.builtin.command:`  
            `cmd: >`  
              `openssl req -x509 -new -nodes`  
              `-key "{{ receptor_pki_local_dir }}/ca.key"`  
              `-sha256 -days 3650`  
              `-subj "/CN=olam-lab-receptor-ca"`  
              `-out "{{ receptor_pki_local_dir }}/ca.crt"`  
            `creates: "{{ receptor_pki_local_dir }}/ca.crt"`

    `- name: Emitir certificado e chave assinados pela CA para cada no da malha`  
      `become: false`  
      `delegate_to: localhost`  
      `block:`  
        `- name: Gerar chave privada do no`  
          `ansible.builtin.command:`  
            `cmd: openssl genrsa -out "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.key" 2048`  
            `creates: "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.key"`

        `- name: Criar arquivo de extensao SAN para o no`  
          `ansible.builtin.copy:`  
            `dest: "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.ext"`  
            `mode: "0600"`  
            `content: |`  
              `subjectAltName = DNS:{{ inventory_hostname }},DNS:{{ receptor_node_id }}`

        `- name: Gerar CSR do no`  
          `ansible.builtin.command:`  
            `cmd: >`  
              `openssl req -new`  
              `-key "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.key"`  
              `-subj "/CN={{ receptor_node_id }}"`  
              `-out "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.csr"`  
            `creates: "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.csr"`

        `- name: Assinar certificado do no com a CA do Receptor`  
          `ansible.builtin.command:`  
            `cmd: >`  
              `openssl x509 -req`  
              `-in "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.csr"`  
              `-CA "{{ receptor_pki_local_dir }}/ca.crt"`  
              `-CAkey "{{ receptor_pki_local_dir }}/ca.key"`  
              `-CAcreateserial`  
              `-out "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.crt"`  
              `-days 825 -sha256`  
              `-extfile "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.ext"`  
            `creates: "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.crt"`

  `tasks:`  
    `- name: Instalar pacote receptor, openssl e ferramentas de suporte dos repositorios OL9`  
      `ansible.builtin.dnf:`  
        `name:`  
          `- receptor`  
          `- openssl`  
          `- podman`  
          `- rsync`  
          `- git`  
        `state: present`

    `- name: Garantir diretorios de configuracao e TLS do Receptor`  
      `ansible.builtin.file:`  
        `path: "{{ item }}"`  
        `state: directory`  
        `owner: receptor`  
        `group: receptor`  
        `mode: "0750"`  
      `loop:`  
        `- /etc/receptor`  
        `- "{{ receptor_tls_dir }}"`

    `- name: Distribuir CA e certificado/chave do no para /etc/receptor/tls`  
      `block:`  
        `- name: Copiar certificado da CA`  
          `ansible.builtin.copy:`  
            `src: "{{ receptor_pki_local_dir }}/ca.crt"`  
            `dest: "{{ receptor_tls_dir }}/ca.crt"`  
            `owner: receptor`  
            `group: receptor`  
            `mode: "0644"`  
          `notify: Reiniciar receptor`

        `- name: Copiar certificado do no`  
          `ansible.builtin.copy:`  
            `src: "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.crt"`  
            `dest: "{{ receptor_tls_dir }}/node.crt"`  
            `owner: receptor`  
            `group: receptor`  
            `mode: "0644"`  
          `notify: Reiniciar receptor`

        `- name: Copiar chave privada do no`  
          `ansible.builtin.copy:`  
            `src: "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.key"`  
            `dest: "{{ receptor_tls_dir }}/node.key"`  
            `owner: receptor`  
            `group: receptor`  
            `mode: "0600"`  
          `notify: Reiniciar receptor`

    `- name: Gerar receptor.conf para control nodes com mTLS`  
      `when: "'control' in group_names"`  
      `ansible.builtin.copy:`  
        `dest: /etc/receptor/receptor.conf`  
        `owner: receptor`  
        `group: receptor`  
        `mode: "0640"`  
        `content: |`  
          `---`  
          `- node:`  
              `id: {{ receptor_node_id }}`  
          `- log-level: info`  
          `- tls-server:`  
              `name: mesh_tls_server`  
              `cert: {{ receptor_tls_dir }}/node.crt`  
              `key: {{ receptor_tls_dir }}/node.key`  
              `clientcas: {{ receptor_tls_dir }}/ca.crt`  
              `requireclientcert: true`  
          `- tcp-listener:`  
              `port: {{ receptor_mesh_port }}`  
              `tls: mesh_tls_server`  
          `- control-service:`  
              `service: control`  
              `filename: /var/run/receptor/receptor.sock`  
          `- work-command:`  
              `worktype: ansible-runner`  
              `command: ansible-runner`  
              `params: worker`  
              `allowruntimeparams: true`  
      `notify: Reiniciar receptor`

    `- name: Gerar receptor.conf para worker nodes com mTLS e peers nos control nodes`  
      `when: "'worker' in group_names"`  
      `ansible.builtin.copy:`  
        `dest: /etc/receptor/receptor.conf`  
        `owner: receptor`  
        `group: receptor`  
        `mode: "0640"`  
        `content: |`  
          `---`  
          `- node:`  
              `id: {{ receptor_node_id }}`  
          `- log-level: info`  
          `- tls-client:`  
              `name: mesh_tls_client`  
              `cert: {{ receptor_tls_dir }}/node.crt`  
              `key: {{ receptor_tls_dir }}/node.key`  
              `rootcas: {{ receptor_tls_dir }}/ca.crt`  
              `insecureskipverify: false`  
          `{% for ctrl_host in receptor_control_peers %}`  
          `- tcp-peer:`  
              `address: {{ ctrl_host }}:{{ receptor_mesh_port }}`  
              `tls: mesh_tls_client`  
              `redial: true`  
          `{% endfor %}`  
          `- work-command:`  
              `worktype: ansible-runner`  
              `command: ansible-runner`  
              `params: worker`  
              `allowruntimeparams: true`  
      `notify: Reiniciar receptor`

    `- name: Habilitar e iniciar servico receptor`  
      `ansible.builtin.systemd:`  
        `name: receptor`  
        `state: started`  
        `enabled: true`

    `- name: Aplicar alteracoes pendentes do Receptor antes da verificacao`  
      `ansible.builtin.meta: flush_handlers`

    `- name: Aguardar socket de controle do Receptor nos control nodes`  
      `when: "'control' in group_names"`  
      `ansible.builtin.wait_for:`  
        `path: /var/run/receptor/receptor.sock`  
        `state: present`  
        `timeout: 30`

    `- name: Consultar status da malha Receptor via receptorctl`  
      `when: "'control' in group_names"`  
      `ansible.builtin.command:`  
        `cmd: receptorctl -s /var/run/receptor/receptor.sock status`  
      `register: receptor_mesh_status`  
      `changed_when: false`  
      `retries: 5`  
      `delay: 3`  
      `until: receptor_mesh_status.rc == 0`

    `- name: Exibir status da malha Receptor`  
      `when: "'control' in group_names"`  
      `ansible.builtin.debug:`  
        `var: receptor_mesh_status.stdout_lines`

    `- name: Validar presenca dos nos workers na malha a partir do control node`  
      `when: "'control' in group_names"`  
      `ansible.builtin.assert:`  
        `that:`  
          `- "'worker' not in groups or groups['worker'] | length == 0 or (receptor_mesh_status.stdout | regex_search('olam-wrk'))"`  
        `fail_msg: "Nenhum worker node foi detectado na saida de 'receptorctl status'."`  
        `success_msg: "Malha Receptor ativa e workers detectados."`

  `handlers:`  
    `- name: Reiniciar receptor`  
      `ansible.builtin.systemd:`  
        `name: receptor`  
        `state: restarted`

### **Pontos de atenção na configuração mTLS e verificação**

> * **Validação de SAN/CN (insecureskipverify: false):** como o tcp-peer usa {{ ctrl\_host }} (ex.: olam-ctrl-01.lab.local), o certificado do control node contém DNS:{{ inventory\_hostname }} no subjectAltName. Se usar IP ou alias diferente no inventário, adicione o correspondente no .ext antes de assinar.  
> * **Verificação da malha:** a tarefa de assert checa se há nós olam-wrk\* na saída de receptorctl status; se você renomear os hosts dos workers no inventário para outro padrão (fora de olam-wrk), ajuste a expressão regular da asserção.

---

*User prompt: O OL9 tem o firewalld habilitado por padrão. Faça os ajustes necessários nele para permitir a comunicação entre os componentes como descrito na documentação.*

Response: Para o **firewalld** habilitado por padrão no **Oracle Linux 9 (OL9)**, você pode incluir tarefas ansible.posix.firewalld (usando o pacote nativo firewalld / python3-firewall do OL9) em cada playbook de camada para abrir apenas os fluxos necessários entre control, worker, db, pah e deployer — e, opcionalmente, restringir por origem quando desejar.

**Nota sobre portas da documentação oficial:** A documentação do **Oracle Linux Automation Manager (OLAM)** e do **Oracle Linux Private Automation Hub (OLPAH)** pode variar conforme a versão/release e o modo de exposição (HTTP/HTTPS direto via Nginx/Apache ou atrás de proxy/load balancer). Abaixo estão as portas/serviços padrão empregados neste laboratório (5432/tcp para PostgreSQL, 27199/tcp para malha Receptor e 80/tcp / 443/tcp para interfaces web/API do OLAM e do PAH) — revise contra a documentação específica da versão instalada no seu OL9 antes de aplicar em ambientes críticos.

### **1\. Ajuste no 01\_postgres\_replication.yml (grupo db)**

Libera 5432/tcp (ou postgresql) para a rede do laboratório (pg\_allowed\_cidr) no primary e no standby (necessário para replicação streaming e conexões de control e pah).

    `- name: Garantir firewalld ativo e liberar porta 5432/tcp para o laboratorio`  
      `block:`  
        `- name: Garantir servico firewalld em execucao`  
          `ansible.builtin.systemd:`  
            `name: firewalld`  
            `state: started`  
            `enabled: true`

        `- name: Liberar porta 5432/tcp para a rede do laboratorio no firewalld`  
          `ansible.posix.firewalld:`  
            `rich_rule: "rule family='ipv4' source address='{{ pg_allowed_cidr }}' port port='5432' protocol='tcp' accept"`  
            `permanent: true`  
            `immediate: true`  
            `state: enabled`

### **2\. Ajuste no 02\_mesh\_receptor.yml (grupos control e worker)**

Abre 27199/tcp (receptor\_mesh\_port) nos control nodes para receber conexões mTLS dos worker nodes (e eventuais peers da malha).

    `- name: Garantir firewalld ativo nos nos da malha Receptor`  
      `ansible.builtin.systemd:`  
        `name: firewalld`  
        `state: started`  
        `enabled: true`

    `- name: Liberar porta da malha Receptor nos control nodes`  
      `when: "'control' in group_names"`  
      `ansible.posix.firewalld:`  
        `port: "{{ receptor_mesh_port }}/tcp"`  
        `permanent: true`  
        `immediate: true`  
        `state: enabled`

### **3\. Ajuste no 03\_olam\_services.yml (grupo control)**

Libera 80/tcp e 443/tcp (conforme a documentação do OLAM para acesso web/API) nos control nodes.

    `- name: Garantir firewalld ativo nos control nodes do OLAM`  
      `ansible.builtin.systemd:`  
        `name: firewalld`  
        `state: started`  
        `enabled: true`

    `- name: Liberar portas HTTP e HTTPS do OLAM no firewalld`  
      `ansible.posix.firewalld:`  
        `port: "{{ item }}/tcp"`  
        `permanent: true`  
        `immediate: true`  
        `state: enabled`  
      `loop:`  
        `- "80"`  
        `- "443"`

### **4\. Ajuste no 04\_pah\_install.yml (grupo pah)**

Libera 80/tcp e 443/tcp (servidos pelo nginx do PAH conforme a documentação) no host do grupo pah.

    `- name: Garantir firewalld ativo no host do PAH`  
      `ansible.builtin.systemd:`  
        `name: firewalld`  
        `state: started`  
        `enabled: true`

    `- name: Liberar portas HTTP e HTTPS do PAH no firewalld`  
      `ansible.posix.firewalld:`  
        `port: "{{ item }}/tcp"`  
        `permanent: true`  
        `immediate: true`  
        `state: enabled`  
      `loop:`  
        `- "80"`  
        `- "443"`

---

*User prompt: Adicione tarefas para verificar e ajustar booleanos e contextos de SELinux necessários para PostgreSQL, Receptor, OLAM e PAH no Oracle Linux 9\.*

Response: Para o **SELinux** no **Oracle Linux 9 (OL9)**, o ideal é usar módulos nativos do Ansible (ansible.posix.seboolean e community.general.sefcontext \+ ansible.builtin.command: restorecon) com pacotes nativos do OL9 (policycoreutils-python-utils / libselinux-python3), verificando o estado antes/depois para evitar rupturas silenciosas.

**Nota sobre nomes de booleanos e tipos SELinux:** Os nomes exatos de booleanos e tipos de arquivo (fcontext) de **OLAM**, **Receptor** e **OLPAH** podem variar conforme a versão/release do pacote no repositório OL9 (por exemplo, quando serviços usam podman ou contextos específicos de política). Trate os nomes abaixo como base de laboratório e valide com getsebool \-a e semanage fcontext \-l no seu OL9 antes de fixar em definitivo.

### **1\. SELinux no 01\_postgres\_replication.yml (grupo db)**

Garante que o PostgreSQL possa iniciar conexões de rede (como walreceiver no standby conectando ao primary pela rede) e que o diretório de dados (pg\_data\_dir) tenha contexto postgresql\_db\_t.

    `- name: Verificar e ajustar SELinux para PostgreSQL no OL9`  
      `block:`  
        `- name: Garantir ferramentas de SELinux (semanage/restorecon) instaladas`  
          `ansible.builtin.dnf:`  
            `name:`  
              `- policycoreutils-python-utils`  
              `- python3-libselinux`  
            `state: present`

        `- name: Habilitar booleano selinuxuser_tcp_server / postgresql_can_network_connect se disponivel`  
          `ansible.posix.seboolean:`  
            `name: "{{ item }}"`  
            `state: true`  
            `persistent: true`  
          `loop:`  
            `- postgresql_can_network_connect`  
          `failed_when: false`

        `- name: Garantir contexto SELinux postgresql_db_t em pg_data_dir`  
          `community.general.sefcontext:`  
            `target: "{{ pg_data_dir }}(/.*)?"`  
            `setype: postgresql_db_t`  
            `state: present`  
          `register: pg_sefcontext`

        `- name: Aplicar contextos SELinux em pg_data_dir`  
          `ansible.builtin.command:`  
            `cmd: "restorecon -RF {{ pg_data_dir }}"`  
          `when: pg_sefcontext.changed`  
          `changed_when: true`

### **2\. SELinux no 02\_mesh\_receptor.yml (grupos control e worker)**

Garante que o receptor possa acessar sockets/certificados em /etc/receptor e /var/run/receptor, além de permitir conexões de rede / execução via podman quando aplicável.

    `- name: Verificar e ajustar SELinux para Receptor no OL9`  
      `block:`  
        `- name: Garantir ferramentas de SELinux instaladas`  
          `ansible.builtin.dnf:`  
            `name:`  
              `- policycoreutils-python-utils`  
              `- python3-libselinux`  
            `state: present`

        `- name: Ajustar booleanos SELinux relevantes para Receptor e containers`  
          `ansible.posix.seboolean:`  
            `name: "{{ item }}"`  
            `state: true`  
            `persistent: true`  
          `loop:`  
            `- nis_enabled`  
          `failed_when: false`

        `- name: Registrar contextos SELinux para diretorios do Receptor`  
          `community.general.sefcontext:`  
            `target: "{{ item.path }}(/.*)?"`  
            `setype: "{{ item.setype }}"`  
            `state: present`  
          `loop:`  
            `- { path: "/etc/receptor", setype: "etc_t" }`  
            `- { path: "/var/run/receptor", setype: "var_run_t" }`  
          `register: receptor_sefcontext`

        `- name: Aplicar restorecon nos diretorios do Receptor`  
          `ansible.builtin.command:`  
            `cmd: "restorecon -RF /etc/receptor /var/run/receptor"`  
          `when: receptor_sefcontext.changed`  
          `changed_when: true`

### **3\. SELinux no 03\_olam\_services.yml (grupo control)**

Permite que os serviços web/API do OLAM (nginx/uwsgi/gunicorn/serviços OLAM) conectem-se ao PostgreSQL externo (pg-primary.lab.local) e às portas/serviços necessários via rede, além de restaurar contextos de configuração.

    `- name: Verificar e ajustar SELinux para servicos do OLAM no OL9`  
      `block:`  
        `- name: Garantir ferramentas de SELinux instaladas`  
          `ansible.builtin.dnf:`  
            `name:`  
              `- policycoreutils-python-utils`  
              `- python3-libselinux`  
            `state: present`

        `- name: Habilitar booleanos SELinux de rede para aplicacoes web/OLAM`  
          `ansible.posix.seboolean:`  
            `name: "{{ item }}"`  
            `state: true`  
            `persistent: true`  
          `loop:`  
            `- httpd_can_network_connect`  
            `- httpd_can_network_connect_db`  
          `failed_when: false`

        `- name: Registrar e aplicar contexto SELinux em /etc/tower/conf.d`  
          `community.general.sefcontext:`  
            `target: "/etc/tower/conf.d(/.*)?"`  
            `setype: etc_t`  
            `state: present`  
          `register: olam_sefcontext`

        `- name: Restaurar contexto SELinux em /etc/tower/conf.d`  
          `ansible.builtin.command:`  
            `cmd: "restorecon -RF /etc/tower/conf.d"`  
          `when: olam_sefcontext.changed`  
          `changed_when: true`

### **4\. SELinux no 04\_pah\_install.yml (grupo pah)**

Permite que o nginx e os serviços do Pulpcore/PAH conectem-se ao PostgreSQL externo e operem sobre seus diretórios de configuração e armazenamento local.

    `- name: Verificar e ajustar SELinux para o PAH no OL9`  
      `block:`  
        `- name: Garantir ferramentas de SELinux instaladas`  
          `ansible.builtin.dnf:`  
            `name:`  
              `- policycoreutils-python-utils`  
              `- python3-libselinux`  
            `state: present`

        `- name: Habilitar booleanos SELinux de rede para Nginx e PAH`  
          `ansible.posix.seboolean:`  
            `name: "{{ item }}"`  
            `state: true`  
            `persistent: true`  
          `loop:`  
            `- httpd_can_network_connect`  
            `- httpd_can_network_connect_db`  
          `failed_when: false`

        `- name: Registrar contexto SELinux para /etc/pulp/conf.d`  
          `community.general.sefcontext:`  
            `target: "/etc/pulp/conf.d(/.*)?"`  
            `setype: etc_t`  
            `state: present`  
          `register: pah_sefcontext`

        `- name: Restaurar contexto SELinux em /etc/pulp/conf.d`  
          `ansible.builtin.command:`  
            `cmd: "restorecon -RF /etc/pulp/conf.d"`  
          `when: pah_sefcontext.changed`  
          `changed_when: true`

### **Como auditar negações SELinux durante os testes no lab**

Se algum serviço falhar com SELinux is preventing... mesmo após essas tarefas, inspecione os eventos recentes no nó afetado sem desabilitar o SELinux:

`ausearch -m avc -ts recent`

---

*User prompt: Adicione tarefas de verificacao de getenforce e checagem de denials AVC recentes nos playbooks 01 a 04 do Oracle Linux 9\.*

Response: Aqui está o bloco de auditoria SELinux (getenforce \+ checagem de negações AVC recentes) para incluir ao final de cada um dos playbooks 01\_postgres\_replication.yml, 02\_mesh\_receptor.yml, 03\_olam\_services.yml e 04\_pah\_install.yml no **Oracle Linux 9**.

### **Bloco de auditoria SELinux (post\_tasks ou final de tasks)**

A consulta de AVC recentes usa ausearch \-m avc \-ts recent quando disponível; se audit (ausearch) não estiver instalado no nó, faz fallback para dmesg / /var/log/audit/audit.log sem quebrar a execução do playbook.

    `- name: Auditoria SELinux - verificar modo atual (getenforce) e denials AVC recentes`  
      `block:`  
        `- name: Consultar modo atual do SELinux via getenforce`  
          `ansible.builtin.command:`  
            `cmd: getenforce`  
          `register: selinux_mode`  
          `changed_when: false`

        `- name: Exibir modo atual do SELinux`  
          `ansible.builtin.debug:`  
            `msg: "SELinux em {{ inventory_hostname }}: {{ selinux_mode.stdout }}"`

        `- name: Verificar se ausearch esta disponivel`  
          `ansible.builtin.command:`  
            `cmd: command -v ausearch`  
          `register: ausearch_bin`  
          `changed_when: false`  
          `failed_when: false`

        `- name: Consultar denials AVC recentes via ausearch`  
          `ansible.builtin.command:`  
            `cmd: ausearch -m avc -ts recent`  
          `register: avc_ausearch`  
          `changed_when: false`  
          `failed_when: false`  
          `when: ausearch_bin.rc == 0`

        `- name: Consultar denials AVC recentes em /var/log/audit/audit.log ou dmesg (fallback)`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `if [ -r /var/log/audit/audit.log ]; then`  
              `grep -i "avc:" /var/log/audit/audit.log | tail -n 30 || true`  
            `else`  
              `dmesg -T 2>/dev/null | grep -i "avc:" | tail -n 30 || true`  
            `fi`  
          `args:`  
            `executable: /bin/bash`  
          `register: avc_fallback`  
          `changed_when: false`  
          `failed_when: false`  
          `when: ausearch_bin.rc != 0`

        `- name: Consolidar saida de denials AVC recentes`  
          `ansible.builtin.set_fact:`  
            `recent_avc_output: >-`  
              `{{`  
                `(avc_ausearch.stdout | default('') | trim)`  
                `if (ausearch_bin.rc == 0 and 'no matches' not in (avc_ausearch.stdout | default('') | lower))`  
                `else (avc_fallback.stdout | default('') | trim)`  
              `}}`

        `- name: Exibir alerta se houver denials AVC recentes`  
          `ansible.builtin.debug:`  
            `msg: "ATENCAO - Denials AVC recentes em {{ inventory_hostname }}:\n{{ recent_avc_output }}"`  
          `when: recent_avc_output | length > 0`

### **Como encaixar nos 4 playbooks**

> * **01\_postgres\_replication.yml:** adicione o bloco no fim de tasks (ou em post\_tasks) do play em hosts: db após iniciar o PostgreSQL no primary e no standby.  
> * **02\_mesh\_receptor.yml:** adicione no fim de tasks (ou em post\_tasks) do play em hosts: control:worker após a validação do status da malha.  
> * **03\_olam\_services.yml:** adicione no fim de tasks (ou em post\_tasks) do play em hosts: control após iniciar os serviços do OLAM.  
> * **04\_pah\_install.yml:** adicione no fim de tasks (ou em post\_tasks) do play em hosts: pah após iniciar os serviços do PAH.

Para falhar o playbook automaticamente caso surja alguma negação AVC recente (em vez de apenas exibir o aviso), basta adicionar uma tarefa ansible.builtin.fail condicionada a recent\_avc\_output \| length \> 0\.

---

*User prompt: Gere os quatro playbooks completos 01\_postgres\_replication.yml, 02\_mesh\_receptor.yml, 03\_olam\_services.yml e 04\_pah\_install.yml com proxy, firewalld, SELinux e auditoria AVC reunidos.*

Response: Aqui estão os quatro playbooks completos (**01\_postgres\_replication.yml**, **02\_mesh\_receptor.yml**, **03\_olam\_services.yml** e **04\_pah\_install.yml**) consolidados para **Oracle Linux 9 (OL9)**, usando exclusivamente pacotes/módulos nativos dos repositórios OL9, suporte a proxy (http\_proxy / https\_proxy / no\_proxy e DNF), regras de firewalld, ajustes de SELinux (booleanos e contextos) e auditoria final (getenforce \+ checagem de denials AVC recentes).

### **1\. 01\_postgres\_replication.yml**

`---`  
`- name: Camada 1 - Instalacao e replicacao fisica PostgreSQL (repositorios OL9)`  
  `hosts: db`  
  `become: true`

  `vars:`  
    `pg_module_stream: "16"`  
    `pg_data_dir: "/var/lib/pgsql/data"`  
    `pg_bin_dir: "/usr/bin"`  
    `pg_service_name: "postgresql"`  
    `pg_primary_host: "pg-primary.lab.local"`  
    `pg_replicator_user: "replicator"`  
    `pg_replicator_password: "ChangeMe_ReplPass_2026!"`  
    `pg_olam_db_name: "olam"`  
    `pg_olam_db_user: "olam"`  
    `pg_olam_db_password: "ChangeMe_OlamPass_2026!"`  
    `pg_pah_db_name: "automationhub"`  
    `pg_pah_db_user: "pah"`  
    `pg_pah_db_password: "ChangeMe_PahPass_2026!"`  
    `pg_allowed_cidr: "10.0.0.0/8"`

  `pre_tasks:`  
    `- name: Configurar proxy no DNF e ambiente do sistema`  
      `when: configure_system_proxy | default(true) | bool`  
      `block:`  
        `- name: Configurar proxy no /etc/dnf/dnf.conf`  
          `ansible.builtin.lineinfile:`  
            `path: /etc/dnf/dnf.conf`  
            `regexp: '^proxy='`  
            `line: "proxy={{ http_proxy_url }}"`

        `- name: Configurar variaveis de proxy em /etc/environment`  
          `ansible.builtin.copy:`  
            `dest: /etc/environment`  
            `mode: "0644"`  
            `content: |`  
              `http_proxy={{ http_proxy_url }}`  
              `https_proxy={{ https_proxy_url }}`  
              `HTTP_PROXY={{ http_proxy_url }}`  
              `HTTPS_PROXY={{ https_proxy_url }}`  
              `no_proxy={{ no_proxy_list }}`  
              `NO_PROXY={{ no_proxy_list }}`

  `tasks:`  
    `- name: Habilitar stream postgresql no modulo DNF do OL9`  
      `ansible.builtin.command:`  
        `cmd: "dnf -qy module enable postgresql:{{ pg_module_stream }}"`  
      `register: pg_module_enable`  
      `changed_when: "'Enabling a module' in pg_module_enable.stdout or pg_module_enable.rc == 0"`

    `- name: Instalar servidor PostgreSQL, psycopg2, firewalld e ferramentas SELinux dos repositorios OL9`  
      `ansible.builtin.dnf:`  
        `name:`  
          `- postgresql-server`  
          `- postgresql-contrib`  
          `- python3-psycopg2`  
          `- firewalld`  
          `- python3-firewall`  
          `- policycoreutils-python-utils`  
          `- python3-libselinux`  
        `state: present`

    `- name: Garantir firewalld ativo e liberar porta 5432/tcp para o laboratorio`  
      `block:`  
        `- name: Garantir servico firewalld em execucao`  
          `ansible.builtin.systemd:`  
            `name: firewalld`  
            `state: started`  
            `enabled: true`

        `- name: Liberar porta 5432/tcp para a rede do laboratorio no firewalld`  
          `ansible.posix.firewalld:`  
            `rich_rule: "rule family='ipv4' source address='{{ pg_allowed_cidr }}' port port='5432' protocol='tcp' accept"`  
            `permanent: true`  
            `immediate: true`  
            `state: enabled`

    `- name: Configurar primary PostgreSQL`  
      `when: pg_role == 'primary'`  
      `block:`  
        `- name: Inicializar cluster PostgreSQL no primary se necessario`  
          `ansible.builtin.command:`  
            `cmd: "{{ pg_bin_dir }}/postgresql-setup --initdb"`  
            `creates: "{{ pg_data_dir }}/PG_VERSION"`

        `- name: Ajustar postgresql.conf para replicacao streaming`  
          `ansible.builtin.blockinfile:`  
            `path: "{{ pg_data_dir }}/postgresql.conf"`  
            `marker: "# {mark} ANSIBLE LAB PG REPLICATION"`  
            `block: |`  
              `listen_addresses = '*'`  
              `wal_level = replica`  
              `max_wal_senders = 10`  
              `max_replication_slots = 10`  
              `hot_standby = on`  
              `synchronous_commit = on`  
          `notify: Reiniciar postgresql`

        `- name: Configurar pg_hba.conf para rede do laboratorio e replicacao`  
          `ansible.builtin.blockinfile:`  
            `path: "{{ pg_data_dir }}/pg_hba.conf"`  
            `marker: "# {mark} ANSIBLE LAB HBA"`  
            `insertbefore: "^# TYPE"`  
            `block: |`  
              `host    replication     {{ pg_replicator_user }}    {{ pg_allowed_cidr }}        scram-sha-256`  
              `host    all             all                         {{ pg_allowed_cidr }}        scram-sha-256`  
          `notify: Reiniciar postgresql`

        `- name: Iniciar e habilitar servico PostgreSQL no primary`  
          `ansible.builtin.systemd:`  
            `name: "{{ pg_service_name }}"`  
            `state: started`  
            `enabled: true`

        `- name: Criar role de replicacao`  
          `become_user: postgres`  
          `community.postgresql.postgresql_user:`  
            `name: "{{ pg_replicator_user }}"`  
            `password: "{{ pg_replicator_password }}"`  
            `role_attr_flags: "REPLICATION,LOGIN"`

        `- name: Criar roles e bancos para OLAM e PAH`  
          `become_user: postgres`  
          `block:`  
            `- name: Criar usuario OLAM`  
              `community.postgresql.postgresql_user:`  
                `name: "{{ pg_olam_db_user }}"`  
                `password: "{{ pg_olam_db_password }}"`

            `- name: Criar banco OLAM`  
              `community.postgresql.postgresql_db:`  
                `name: "{{ pg_olam_db_name }}"`  
                `owner: "{{ pg_olam_db_user }}"`

            `- name: Criar usuario PAH`  
              `community.postgresql.postgresql_user:`  
                `name: "{{ pg_pah_db_user }}"`  
                `password: "{{ pg_pah_db_password }}"`

            `- name: Criar banco PAH`  
              `community.postgresql.postgresql_db:`  
                `name: "{{ pg_pah_db_name }}"`  
                `owner: "{{ pg_pah_db_user }}"`

    `- name: Configurar standby PostgreSQL via replicacao fisica`  
      `when: pg_role == 'standby'`  
      `block:`  
        `- name: Parar servico PostgreSQL no standby antes do basebackup`  
          `ansible.builtin.systemd:`  
            `name: "{{ pg_service_name }}"`  
            `state: stopped`  
          `failed_when: false`

        `- name: Verificar se standby ja esta configurado`  
          `ansible.builtin.stat:`  
            `path: "{{ pg_data_dir }}/standby.signal"`  
          `register: standby_signal`

        `- name: Limpar PGDATA do standby antes do pg_basebackup`  
          `ansible.builtin.file:`  
            `path: "{{ pg_data_dir }}"`  
            `state: absent`  
          `when: not standby_signal.stat.exists`

        `- name: Executar pg_basebackup a partir do primary`  
          `become_user: postgres`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `PGPASSWORD="{{ pg_replicator_password }}" {{ pg_bin_dir }}/pg_basebackup \`  
              `-h {{ pg_primary_host }} \`  
              `-U {{ pg_replicator_user }} \`  
              `-D {{ pg_data_dir }} \`  
              `-Fp -Xs -R -P`  
          `args:`  
            `executable: /bin/bash`  
            `creates: "{{ pg_data_dir }}/standby.signal"`

        `- name: Ajustar primary_conninfo no postgresql.auto.conf do standby`  
          `ansible.builtin.lineinfile:`  
            `path: "{{ pg_data_dir }}/postgresql.auto.conf"`  
            `regexp: '^primary_conninfo'`  
            `line: "primary_conninfo = 'host={{ pg_primary_host }} port=5432 user={{ pg_replicator_user }} password={{ pg_replicator_password }}'"`

        `- name: Iniciar e habilitar servico PostgreSQL no standby`  
          `ansible.builtin.systemd:`  
            `name: "{{ pg_service_name }}"`  
            `state: started`  
            `enabled: true`

    `- name: Ajustar booleanos e contextos SELinux para PostgreSQL no OL9`  
      `block:`  
        `- name: Habilitar booleano postgresql_can_network_connect se disponivel`  
          `ansible.posix.seboolean:`  
            `name: postgresql_can_network_connect`  
            `state: true`  
            `persistent: true`  
          `failed_when: false`

        `- name: Registrar contexto SELinux postgresql_db_t em pg_data_dir`  
          `community.general.sefcontext:`  
            `target: "{{ pg_data_dir }}(/.*)?"`  
            `setype: postgresql_db_t`  
            `state: present`  
          `register: pg_sefcontext`

        `- name: Aplicar restorecon em pg_data_dir quando contexto for alterado`  
          `ansible.builtin.command:`  
            `cmd: "restorecon -RF {{ pg_data_dir }}"`  
          `when: pg_sefcontext.changed`  
          `changed_when: true`

    `- name: Garantir alteracoes pendentes aplicadas antes da auditoria`  
      `ansible.builtin.meta: flush_handlers`

    `- name: Auditoria SELinux - verificar getenforce e denials AVC recentes`  
      `block:`  
        `- name: Consultar modo atual do SELinux via getenforce`  
          `ansible.builtin.command:`  
            `cmd: getenforce`  
          `register: selinux_mode`  
          `changed_when: false`

        `- name: Exibir modo atual do SELinux`  
          `ansible.builtin.debug:`  
            `msg: "SELinux em {{ inventory_hostname }}: {{ selinux_mode.stdout }}"`

        `- name: Verificar se ausearch esta disponivel`  
          `ansible.builtin.command:`  
            `cmd: command -v ausearch`  
          `register: ausearch_bin`  
          `changed_when: false`  
          `failed_when: false`

        `- name: Consultar denials AVC recentes via ausearch`  
          `ansible.builtin.command:`  
            `cmd: ausearch -m avc -ts recent`  
          `register: avc_ausearch`  
          `changed_when: false`  
          `failed_when: false`  
          `when: ausearch_bin.rc == 0`

        `- name: Consultar denials AVC recentes em audit.log ou dmesg (fallback)`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `if [ -r /var/log/audit/audit.log ]; then`  
              `grep -i "avc:" /var/log/audit/audit.log | tail -n 30 || true`  
            `else`  
              `dmesg -T 2>/dev/null | grep -i "avc:" | tail -n 30 || true`  
            `fi`  
          `args:`  
            `executable: /bin/bash`  
          `register: avc_fallback`  
          `changed_when: false`  
          `failed_when: false`  
          `when: ausearch_bin.rc != 0`

        `- name: Consolidar saida de denials AVC recentes`  
          `ansible.builtin.set_fact:`  
            `recent_avc_output: >-`  
              `{{`  
                `(avc_ausearch.stdout | default('') | trim)`  
                `if (ausearch_bin.rc == 0 and 'no matches' not in (avc_ausearch.stdout | default('') | lower))`  
                `else (avc_fallback.stdout | default('') | trim)`  
              `}}`

        `- name: Exibir alerta se houver denials AVC recentes`  
          `ansible.builtin.debug:`  
            `msg: "ATENCAO - Denials AVC recentes em {{ inventory_hostname }}:\n{{ recent_avc_output }}"`  
          `when: recent_avc_output | length > 0`

  `handlers:`  
    `- name: Reiniciar postgresql`  
      `ansible.builtin.systemd:`  
        `name: "{{ pg_service_name }}"`  
        `state: restarted`

### **2\. 02\_mesh\_receptor.yml**

`---`  
`- name: Camada 2 - Rede mesh (Receptor) com mTLS, firewalld, SELinux e auditoria`  
  `hosts: control:worker`  
  `become: true`

  `vars:`  
    `receptor_mesh_port: 27199`  
    `receptor_control_peers: "{{ groups['control'] }}"`  
    `receptor_tls_dir: /etc/receptor/tls`  
    `receptor_pki_local_dir: /tmp/olam-lab-receptor-pki`

  `pre_tasks:`  
    `- name: Configurar proxy no DNF e ambiente do sistema`  
      `when: configure_system_proxy | default(true) | bool`  
      `block:`  
        `- name: Configurar proxy no /etc/dnf/dnf.conf`  
          `ansible.builtin.lineinfile:`  
            `path: /etc/dnf/dnf.conf`  
            `regexp: '^proxy='`  
            `line: "proxy={{ http_proxy_url }}"`

        `- name: Configurar variaveis de proxy em /etc/environment`  
          `ansible.builtin.copy:`  
            `dest: /etc/environment`  
            `mode: "0644"`  
            `content: |`  
              `http_proxy={{ http_proxy_url }}`  
              `https_proxy={{ https_proxy_url }}`  
              `HTTP_PROXY={{ http_proxy_url }}`  
              `HTTPS_PROXY={{ https_proxy_url }}`  
              `no_proxy={{ no_proxy_list }}`  
              `NO_PROXY={{ no_proxy_list }}`

    `- name: Gerar CA interna e certificados por no para mTLS (no deployer/localhost)`  
      `become: false`  
      `delegate_to: localhost`  
      `run_once: true`  
      `block:`  
        `- name: Garantir diretorio local de PKI do Receptor`  
          `ansible.builtin.file:`  
            `path: "{{ receptor_pki_local_dir }}"`  
            `state: directory`  
            `mode: "0700"`

        `- name: Gerar chave privada da CA do Receptor`  
          `ansible.builtin.command:`  
            `cmd: openssl genrsa -out "{{ receptor_pki_local_dir }}/ca.key" 4096`  
            `creates: "{{ receptor_pki_local_dir }}/ca.key"`

        `- name: Gerar certificado raiz da CA do Receptor`  
          `ansible.builtin.command:`  
            `cmd: >`  
              `openssl req -x509 -new -nodes`  
              `-key "{{ receptor_pki_local_dir }}/ca.key"`  
              `-sha256 -days 3650`  
              `-subj "/CN=olam-lab-receptor-ca"`  
              `-out "{{ receptor_pki_local_dir }}/ca.crt"`  
            `creates: "{{ receptor_pki_local_dir }}/ca.crt"`

    `- name: Emitir certificado e chave assinados pela CA para cada no da malha`  
      `become: false`  
      `delegate_to: localhost`  
      `block:`  
        `- name: Gerar chave privada do no`  
          `ansible.builtin.command:`  
            `cmd: openssl genrsa -out "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.key" 2048`  
            `creates: "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.key"`

        `- name: Criar arquivo de extensao SAN para o no`  
          `ansible.builtin.copy:`  
            `dest: "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.ext"`  
            `mode: "0600"`  
            `content: |`  
              `subjectAltName = DNS:{{ inventory_hostname }},DNS:{{ receptor_node_id }}`

        `- name: Gerar CSR do no`  
          `ansible.builtin.command:`  
            `cmd: >`  
              `openssl req -new`  
              `-key "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.key"`  
              `-subj "/CN={{ receptor_node_id }}"`  
              `-out "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.csr"`  
            `creates: "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.csr"`

        `- name: Assinar certificado do no com a CA do Receptor`  
          `ansible.builtin.command:`  
            `cmd: >`  
              `openssl x509 -req`  
              `-in "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.csr"`  
              `-CA "{{ receptor_pki_local_dir }}/ca.crt"`  
              `-CAkey "{{ receptor_pki_local_dir }}/ca.key"`  
              `-CAcreateserial`  
              `-out "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.crt"`  
              `-days 825 -sha256`  
              `-extfile "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.ext"`  
            `creates: "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.crt"`

  `tasks:`  
    `- name: Instalar receptor, openssl, firewalld e ferramentas SELinux dos repositorios OL9`  
      `ansible.builtin.dnf:`  
        `name:`  
          `- receptor`  
          `- openssl`  
          `- podman`  
          `- rsync`  
          `- git`  
          `- firewalld`  
          `- python3-firewall`  
          `- policycoreutils-python-utils`  
          `- python3-libselinux`  
        `state: present`

    `- name: Garantir firewalld ativo e liberar porta da malha nos control nodes`  
      `block:`  
        `- name: Garantir servico firewalld em execucao`  
          `ansible.builtin.systemd:`  
            `name: firewalld`  
            `state: started`  
            `enabled: true`

        `- name: Liberar porta da malha Receptor nos control nodes`  
          `when: "'control' in group_names"`  
          `ansible.posix.firewalld:`  
            `port: "{{ receptor_mesh_port }}/tcp"`  
            `permanent: true`  
            `immediate: true`  
            `state: enabled`

    `- name: Garantir diretorios de configuracao e TLS do Receptor`  
      `ansible.builtin.file:`  
        `path: "{{ item }}"`  
        `state: directory`  
        `owner: receptor`  
        `group: receptor`  
        `mode: "0750"`  
      `loop:`  
        `- /etc/receptor`  
        `- "{{ receptor_tls_dir }}"`

    `- name: Distribuir CA e certificado/chave do no para /etc/receptor/tls`  
      `block:`  
        `- name: Copiar certificado da CA`  
          `ansible.builtin.copy:`  
            `src: "{{ receptor_pki_local_dir }}/ca.crt"`  
            `dest: "{{ receptor_tls_dir }}/ca.crt"`  
            `owner: receptor`  
            `group: receptor`  
            `mode: "0644"`  
          `notify: Reiniciar receptor`

        `- name: Copiar certificado do no`  
          `ansible.builtin.copy:`  
            `src: "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.crt"`  
            `dest: "{{ receptor_tls_dir }}/node.crt"`  
            `owner: receptor`  
            `group: receptor`  
            `mode: "0644"`  
          `notify: Reiniciar receptor`

        `- name: Copiar chave privada do no`  
          `ansible.builtin.copy:`  
            `src: "{{ receptor_pki_local_dir }}/{{ inventory_hostname }}.key"`  
            `dest: "{{ receptor_tls_dir }}/node.key"`  
            `owner: receptor`  
            `group: receptor`  
            `mode: "0600"`  
          `notify: Reiniciar receptor`

    `- name: Ajustar booleanos e contextos SELinux para Receptor no OL9`  
      `block:`  
        `- name: Ajustar booleano SELinux nis_enabled se disponivel`  
          `ansible.posix.seboolean:`  
            `name: nis_enabled`  
            `state: true`  
            `persistent: true`  
          `failed_when: false`

        `- name: Registrar contextos SELinux para diretorios do Receptor`  
          `community.general.sefcontext:`  
            `target: "{{ item.path }}(/.*)?"`  
            `setype: "{{ item.setype }}"`  
            `state: present`  
          `loop:`  
            `- { path: "/etc/receptor", setype: "etc_t" }`  
            `- { path: "/var/run/receptor", setype: "var_run_t" }`  
          `register: receptor_sefcontext`

        `- name: Aplicar restorecon nos diretorios do Receptor`  
          `ansible.builtin.command:`  
            `cmd: "restorecon -RF /etc/receptor /var/run/receptor"`  
          `when: receptor_sefcontext.changed`  
          `changed_when: true`

    `- name: Gerar receptor.conf para control nodes com mTLS`  
      `when: "'control' in group_names"`  
      `ansible.builtin.copy:`  
        `dest: /etc/receptor/receptor.conf`  
        `owner: receptor`  
        `group: receptor`  
        `mode: "0640"`  
        `content: |`  
          `---`  
          `- node:`  
              `id: {{ receptor_node_id }}`  
          `- log-level: info`  
          `- tls-server:`  
              `name: mesh_tls_server`  
              `cert: {{ receptor_tls_dir }}/node.crt`  
              `key: {{ receptor_tls_dir }}/node.key`  
              `clientcas: {{ receptor_tls_dir }}/ca.crt`  
              `requireclientcert: true`  
          `- tcp-listener:`  
              `port: {{ receptor_mesh_port }}`  
              `tls: mesh_tls_server`  
          `- control-service:`  
              `service: control`  
              `filename: /var/run/receptor/receptor.sock`  
          `- work-command:`  
              `worktype: ansible-runner`  
              `command: ansible-runner`  
              `params: worker`  
              `allowruntimeparams: true`  
      `notify: Reiniciar receptor`

    `- name: Gerar receptor.conf para worker nodes com mTLS e peers nos control nodes`  
      `when: "'worker' in group_names"`  
      `ansible.builtin.copy:`  
        `dest: /etc/receptor/receptor.conf`  
        `owner: receptor`  
        `group: receptor`  
        `mode: "0640"`  
        `content: |`  
          `---`  
          `- node:`  
              `id: {{ receptor_node_id }}`  
          `- log-level: info`  
          `- tls-client:`  
              `name: mesh_tls_client`  
              `cert: {{ receptor_tls_dir }}/node.crt`  
              `key: {{ receptor_tls_dir }}/node.key`  
              `rootcas: {{ receptor_tls_dir }}/ca.crt`  
              `insecureskipverify: false`  
          `{% for ctrl_host in receptor_control_peers %}`  
          `- tcp-peer:`  
              `address: {{ ctrl_host }}:{{ receptor_mesh_port }}`  
              `tls: mesh_tls_client`  
              `redial: true`  
          `{% endfor %}`  
          `- work-command:`  
              `worktype: ansible-runner`  
              `command: ansible-runner`  
              `params: worker`  
              `allowruntimeparams: true`  
      `notify: Reiniciar receptor`

    `- name: Habilitar e iniciar servico receptor`  
      `ansible.builtin.systemd:`  
        `name: receptor`  
        `state: started`  
        `enabled: true`

    `- name: Aplicar alteracoes pendentes do Receptor antes da verificacao`  
      `ansible.builtin.meta: flush_handlers`

    `- name: Aguardar socket de controle do Receptor nos control nodes`  
      `when: "'control' in group_names"`  
      `ansible.builtin.wait_for:`  
        `path: /var/run/receptor/receptor.sock`  
        `state: present`  
        `timeout: 30`

    `- name: Consultar status da malha Receptor via receptorctl`  
      `when: "'control' in group_names"`  
      `ansible.builtin.command:`  
        `cmd: receptorctl -s /var/run/receptor/receptor.sock status`  
      `register: receptor_mesh_status`  
      `changed_when: false`  
      `retries: 5`  
      `delay: 3`  
      `until: receptor_mesh_status.rc == 0`

    `- name: Exibir status da malha Receptor`  
      `when: "'control' in group_names"`  
      `ansible.builtin.debug:`  
        `var: receptor_mesh_status.stdout_lines`

    `- name: Validar presenca dos nos workers na malha a partir do control node`  
      `when: "'control' in group_names"`  
      `ansible.builtin.assert:`  
        `that:`  
          `- "'worker' not in groups or groups['worker'] | length == 0 or (receptor_mesh_status.stdout | regex_search('olam-wrk'))"`  
        `fail_msg: "Nenhum worker node foi detectado na saida de 'receptorctl status'."`  
        `success_msg: "Malha Receptor ativa e workers detectados."`

    `- name: Auditoria SELinux - verificar getenforce e denials AVC recentes`  
      `block:`  
        `- name: Consultar modo atual do SELinux via getenforce`  
          `ansible.builtin.command:`  
            `cmd: getenforce`  
          `register: selinux_mode`  
          `changed_when: false`

        `- name: Exibir modo atual do SELinux`  
          `ansible.builtin.debug:`  
            `msg: "SELinux em {{ inventory_hostname }}: {{ selinux_mode.stdout }}"`

        `- name: Verificar se ausearch esta disponivel`  
          `ansible.builtin.command:`  
            `cmd: command -v ausearch`  
          `register: ausearch_bin`  
          `changed_when: false`  
          `failed_when: false`

        `- name: Consultar denials AVC recentes via ausearch`  
          `ansible.builtin.command:`  
            `cmd: ausearch -m avc -ts recent`  
          `register: avc_ausearch`  
          `changed_when: false`  
          `failed_when: false`  
          `when: ausearch_bin.rc == 0`

        `- name: Consultar denials AVC recentes em audit.log ou dmesg (fallback)`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `if [ -r /var/log/audit/audit.log ]; then`  
              `grep -i "avc:" /var/log/audit/audit.log | tail -n 30 || true`  
            `else`  
              `dmesg -T 2>/dev/null | grep -i "avc:" | tail -n 30 || true`  
            `fi`  
          `args:`  
            `executable: /bin/bash`  
          `register: avc_fallback`  
          `changed_when: false`  
          `failed_when: false`  
          `when: ausearch_bin.rc != 0`

        `- name: Consolidar saida de denials AVC recentes`  
          `ansible.builtin.set_fact:`  
            `recent_avc_output: >-`  
              `{{`  
                `(avc_ausearch.stdout | default('') | trim)`  
                `if (ausearch_bin.rc == 0 and 'no matches' not in (avc_ausearch.stdout | default('') | lower))`  
                `else (avc_fallback.stdout | default('') | trim)`  
              `}}`

        `- name: Exibir alerta se houver denials AVC recentes`  
          `ansible.builtin.debug:`  
            `msg: "ATENCAO - Denials AVC recentes em {{ inventory_hostname }}:\n{{ recent_avc_output }}"`  
          `when: recent_avc_output | length > 0`

  `handlers:`  
    `- name: Reiniciar receptor`  
      `ansible.builtin.systemd:`  
        `name: receptor`  
        `state: restarted`

### **3\. 03\_olam\_services.yml**

`---`  
`- name: Camada 3 - Instalacao e configuracao dos servicos do OLAM (repositorios OL9)`  
  `hosts: control`  
  `become: true`

  `vars:`  
    `olam_packages:`  
      `- oracle-linux-automation-manager`  
    `olam_services:`  
      `- olam-web`  
      `- olam-dispatcher`  
      `- olam-callback-receiver`  
    `olam_secret_key: "TroqueEstaChaveSecretaPorUmaForte_2026"`  
    `pg_primary_host: "pg-primary.lab.local"`  
    `pg_olam_db_name: "olam"`  
    `pg_olam_db_user: "olam"`  
    `pg_olam_db_password: "ChangeMe_OlamPass_2026!"`

  `pre_tasks:`  
    `- name: Configurar proxy no DNF e ambiente do sistema`  
      `when: configure_system_proxy | default(true) | bool`  
      `block:`  
        `- name: Configurar proxy no /etc/dnf/dnf.conf`  
          `ansible.builtin.lineinfile:`  
            `path: /etc/dnf/dnf.conf`  
            `regexp: '^proxy='`  
            `line: "proxy={{ http_proxy_url }}"`

        `- name: Configurar variaveis de proxy em /etc/environment`  
          `ansible.builtin.copy:`  
            `dest: /etc/environment`  
            `mode: "0644"`  
            `content: |`  
              `http_proxy={{ http_proxy_url }}`  
              `https_proxy={{ https_proxy_url }}`  
              `HTTP_PROXY={{ http_proxy_url }}`  
              `HTTPS_PROXY={{ https_proxy_url }}`  
              `no_proxy={{ no_proxy_list }}`  
              `NO_PROXY={{ no_proxy_list }}`

  `tasks:`  
    `- name: Instalar pacotes do OLAM, firewalld e ferramentas SELinux dos repositorios OL9`  
      `ansible.builtin.dnf:`  
        `name: "{{ olam_packages + ['firewalld', 'python3-firewall', 'policycoreutils-python-utils', 'python3-libselinux'] }}"`  
        `state: present`

    `- name: Garantir firewalld ativo e liberar portas 80/tcp e 443/tcp`  
      `block:`  
        `- name: Garantir servico firewalld em execucao`  
          `ansible.builtin.systemd:`  
            `name: firewalld`  
            `state: started`  
            `enabled: true`

        `- name: Liberar portas HTTP e HTTPS do OLAM no firewalld`  
          `ansible.posix.firewalld:`  
            `port: "{{ item }}/tcp"`  
            `permanent: true`  
            `immediate: true`  
            `state: enabled`  
          `loop:`  
            `- "80"`  
            `- "443"`

    `- name: Configurar variaveis de proxy para servicos systemd do OLAM`  
      `when: configure_system_proxy | default(true) | bool`  
      `ansible.builtin.copy:`  
        `dest: /etc/systemd/system.conf.d/proxy.conf`  
        `mode: "0644"`  
        `content: |`  
          `[Manager]`  
          `DefaultEnvironment="http_proxy={{ http_proxy_url }}" "https_proxy={{ https_proxy_url }}" "no_proxy={{ no_proxy_list }}"`  
      `register: systemd_proxy_conf`

    `- name: Recarregar systemd daemon se proxy foi alterado`  
      `ansible.builtin.systemd:`  
        `daemon_reload: true`  
      `when: systemd_proxy_conf.changed`

    `- name: Ajustar booleanos e contextos SELinux para servicos do OLAM no OL9`  
      `block:`  
        `- name: Habilitar booleanos SELinux de rede para OLAM`  
          `ansible.posix.seboolean:`  
            `name: "{{ item }}"`  
            `state: true`  
            `persistent: true`  
          `loop:`  
            `- httpd_can_network_connect`  
            `- httpd_can_network_connect_db`  
          `failed_when: false`

        `- name: Registrar contexto SELinux em /etc/tower/conf.d`  
          `community.general.sefcontext:`  
            `target: "/etc/tower/conf.d(/.*)?"`  
            `setype: etc_t`  
            `state: present`  
          `register: olam_sefcontext`

        `- name: Aplicar restorecon em /etc/tower/conf.d quando contexto for alterado`  
          `ansible.builtin.command:`  
            `cmd: "restorecon -RF /etc/tower/conf.d"`  
          `when: olam_sefcontext.changed`  
          `changed_when: true`

    `- name: Configurar parametros de conexao ao PostgreSQL e segredos do OLAM`  
      `ansible.builtin.copy:`  
        `dest: /etc/tower/conf.d/lab-postgres.py`  
        `owner: root`  
        `group: awx`  
        `mode: "0640"`  
        `content: |`  
          `DATABASES = {`  
              `'default': {`  
                  `'ATOMIC_REQUESTS': True,`  
                  `'ENGINE': 'django.db.backends.postgresql',`  
                  `'NAME': '{{ pg_olam_db_name }}',`  
                  `'USER': '{{ pg_olam_db_user }}',`  
                  `'PASSWORD': '{{ pg_olam_db_password }}',`  
                  `'HOST': '{{ pg_primary_host }}',`  
                  `'PORT': '5432',`  
              `}`  
          `}`  
          `SECRET_KEY = '{{ olam_secret_key }}'`  
      `notify: Reiniciar servicos olam`

    `- name: Executar migracoes de banco no primeiro control node`  
      `when: inventory_hostname == groups['control'][0]`  
      `ansible.builtin.command:`  
        `cmd: awx-manage migrate --noinput`  
      `changed_when: true`

    `- name: Habilitar e iniciar servicos do OLAM`  
      `ansible.builtin.systemd:`  
        `name: "{{ item }}"`  
        `state: started`  
        `enabled: true`  
      `loop: "{{ olam_services }}"`

    `- name: Garantir alteracoes pendentes aplicadas antes da auditoria`  
      `ansible.builtin.meta: flush_handlers`

    `- name: Auditoria SELinux - verificar getenforce e denials AVC recentes`  
      `block:`  
        `- name: Consultar modo atual do SELinux via getenforce`  
          `ansible.builtin.command:`  
            `cmd: getenforce`  
          `register: selinux_mode`  
          `changed_when: false`

        `- name: Exibir modo atual do SELinux`  
          `ansible.builtin.debug:`  
            `msg: "SELinux em {{ inventory_hostname }}: {{ selinux_mode.stdout }}"`

        `- name: Verificar se ausearch esta disponivel`  
          `ansible.builtin.command:`  
            `cmd: command -v ausearch`  
          `register: ausearch_bin`  
          `changed_when: false`  
          `failed_when: false`

        `- name: Consultar denials AVC recentes via ausearch`  
          `ansible.builtin.command:`  
            `cmd: ausearch -m avc -ts recent`  
          `register: avc_ausearch`  
          `changed_when: false`  
          `failed_when: false`  
          `when: ausearch_bin.rc == 0`

        `- name: Consultar denials AVC recentes em audit.log ou dmesg (fallback)`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `if [ -r /var/log/audit/audit.log ]; then`  
              `grep -i "avc:" /var/log/audit/audit.log | tail -n 30 || true`  
            `else`  
              `dmesg -T 2>/dev/null | grep -i "avc:" | tail -n 30 || true`  
            `fi`  
          `args:`  
            `executable: /bin/bash`  
          `register: avc_fallback`  
          `changed_when: false`  
          `failed_when: false`  
          `when: ausearch_bin.rc != 0`

        `- name: Consolidar saida de denials AVC recentes`  
          `ansible.builtin.set_fact:`  
            `recent_avc_output: >-`  
              `{{`  
                `(avc_ausearch.stdout | default('') | trim)`  
                `if (ausearch_bin.rc == 0 and 'no matches' not in (avc_ausearch.stdout | default('') | lower))`  
                `else (avc_fallback.stdout | default('') | trim)`  
              `}}`

        `- name: Exibir alerta se houver denials AVC recentes`  
          `ansible.builtin.debug:`  
            `msg: "ATENCAO - Denials AVC recentes em {{ inventory_hostname }}:\n{{ recent_avc_output }}"`  
          `when: recent_avc_output | length > 0`

  `handlers:`  
    `- name: Reiniciar servicos olam`  
      `ansible.builtin.systemd:`  
        `name: "{{ item }}"`  
        `state: restarted`  
      `loop: "{{ olam_services }}"`

### **4\. 04\_pah\_install.yml**

`---`  
`- name: Camada 4 - Instalacao e configuracao do Private Automation Hub (repositorios OL9)`  
  `hosts: pah`  
  `become: true`

  `vars:`  
    `pah_packages:`  
      `- oracle-linux-automation-hub`  
    `pah_services:`  
      `- pulpcore-api`  
      `- pulpcore-content`  
      `- pulpcore-worker@1`  
      `- pulpcore-worker@2`  
      `- nginx`  
    `pg_primary_host: "pg-primary.lab.local"`  
    `pg_pah_db_name: "automationhub"`  
    `pg_pah_db_user: "pah"`  
    `pg_pah_db_password: "ChangeMe_PahPass_2026!"`

  `pre_tasks:`  
    `- name: Configurar proxy no DNF e ambiente do sistema`  
      `when: configure_system_proxy | default(true) | bool`  
      `block:`  
        `- name: Configurar proxy no /etc/dnf/dnf.conf`  
          `ansible.builtin.lineinfile:`  
            `path: /etc/dnf/dnf.conf`  
            `regexp: '^proxy='`  
            `line: "proxy={{ http_proxy_url }}"`

        `- name: Configurar variaveis de proxy em /etc/environment`  
          `ansible.builtin.copy:`  
            `dest: /etc/environment`  
            `mode: "0644"`  
            `content: |`  
              `http_proxy={{ http_proxy_url }}`  
              `https_proxy={{ https_proxy_url }}`  
              `HTTP_PROXY={{ http_proxy_url }}`  
              `HTTPS_PROXY={{ https_proxy_url }}`  
              `no_proxy={{ no_proxy_list }}`  
              `NO_PROXY={{ no_proxy_list }}`

  `tasks:`  
    `- name: Instalar pacotes do PAH, firewalld e ferramentas SELinux dos repositorios OL9`  
      `ansible.builtin.dnf:`  
        `name: "{{ pah_packages + ['firewalld', 'python3-firewall', 'policycoreutils-python-utils', 'python3-libselinux'] }}"`  
        `state: present`

    `- name: Garantir firewalld ativo e liberar portas 80/tcp e 443/tcp`  
      `block:`  
        `- name: Garantir servico firewalld em execucao`  
          `ansible.builtin.systemd:`  
            `name: firewalld`  
            `state: started`  
            `enabled: true`

        `- name: Liberar portas HTTP e HTTPS do PAH no firewalld`  
          `ansible.posix.firewalld:`  
            `port: "{{ item }}/tcp"`  
            `permanent: true`  
            `immediate: true`  
            `state: enabled`  
          `loop:`  
            `- "80"`  
            `- "443"`

    `- name: Configurar variaveis de proxy no ambiente do PAH`  
      `when: configure_system_proxy | default(true) | bool`  
      `ansible.builtin.copy:`  
        `dest: /etc/sysconfig/pulpcore`  
        `mode: "0640"`  
        `content: |`  
          `http_proxy={{ http_proxy_url }}`  
          `https_proxy={{ https_proxy_url }}`  
          `HTTP_PROXY={{ http_proxy_url }}`  
          `HTTPS_PROXY={{ https_proxy_url }}`  
          `no_proxy={{ no_proxy_list }}`  
          `NO_PROXY={{ no_proxy_list }}`  
      `notify: Reiniciar servicos pah`

    `- name: Ajustar booleanos e contextos SELinux para o PAH no OL9`  
      `block:`  
        `- name: Habilitar booleanos SELinux de rede para Nginx e PAH`  
          `ansible.posix.seboolean:`  
            `name: "{{ item }}"`  
            `state: true`  
            `persistent: true`  
          `loop:`  
            `- httpd_can_network_connect`  
            `- httpd_can_network_connect_db`  
          `failed_when: false`

        `- name: Registrar contexto SELinux em /etc/pulp/conf.d`  
          `community.general.sefcontext:`  
            `target: "/etc/pulp/conf.d(/.*)?"`  
            `setype: etc_t`  
            `state: present`  
          `register: pah_sefcontext`

        `- name: Aplicar restorecon em /etc/pulp/conf.d quando contexto for alterado`  
          `ansible.builtin.command:`  
            `cmd: "restorecon -RF /etc/pulp/conf.d"`  
          `when: pah_sefcontext.changed`  
          `changed_when: true`

    `- name: Garantir diretorio de configuracao do Pulpcore`  
      `ansible.builtin.file:`  
        `path: /etc/pulp/conf.d`  
        `state: directory`  
        `mode: "0750"`

    `- name: Configurar banco PostgreSQL externo no PAH`  
      `ansible.builtin.copy:`  
        `dest: /etc/pulp/conf.d/database.toml`  
        `mode: "0640"`  
        `content: |`  
          `[database]`  
          `name = "{{ pg_pah_db_name }}"`  
          `user = "{{ pg_pah_db_user }}"`  
          `password = "{{ pg_pah_db_password }}"`  
          `host = "{{ pg_primary_host }}"`  
          `port = "5432"`  
      `notify: Reiniciar servicos pah`

    `- name: Executar migracoes do banco do PAH`  
      `ansible.builtin.command:`  
        `cmd: pulpcore-manager migrate --noinput`  
      `changed_when: true`

    `- name: Habilitar e iniciar servicos do PAH`  
      `ansible.builtin.systemd:`  
        `name: "{{ item }}"`  
        `state: started`  
        `enabled: true`  
      `loop: "{{ pah_services }}"`

    `- name: Garantir alteracoes pendentes aplicadas antes da auditoria`  
      `ansible.builtin.meta: flush_handlers`

    `- name: Auditoria SELinux - verificar getenforce e denials AVC recentes`  
      `block:`  
        `- name: Consultar modo atual do SELinux via getenforce`  
          `ansible.builtin.command:`  
            `cmd: getenforce`  
          `register: selinux_mode`  
          `changed_when: false`

        `- name: Exibir modo atual do SELinux`  
          `ansible.builtin.debug:`  
            `msg: "SELinux em {{ inventory_hostname }}: {{ selinux_mode.stdout }}"`

        `- name: Verificar se ausearch esta disponivel`  
          `ansible.builtin.command:`  
            `cmd: command -v ausearch`  
          `register: ausearch_bin`  
          `changed_when: false`  
          `failed_when: false`

        `- name: Consultar denials AVC recentes via ausearch`  
          `ansible.builtin.command:`  
            `cmd: ausearch -m avc -ts recent`  
          `register: avc_ausearch`  
          `changed_when: false`  
          `failed_when: false`  
          `when: ausearch_bin.rc == 0`

        `- name: Consultar denials AVC recentes em audit.log ou dmesg (fallback)`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `if [ -r /var/log/audit/audit.log ]; then`  
              `grep -i "avc:" /var/log/audit/audit.log | tail -n 30 || true`  
            `else`  
              `dmesg -T 2>/dev/null | grep -i "avc:" | tail -n 30 || true`  
            `fi`  
          `args:`  
            `executable: /bin/bash`  
          `register: avc_fallback`  
          `changed_when: false`  
          `failed_when: false`  
          `when: ausearch_bin.rc != 0`

        `- name: Consolidar saida de denials AVC recentes`  
          `ansible.builtin.set_fact:`  
            `recent_avc_output: >-`  
              `{{`  
                `(avc_ausearch.stdout | default('') | trim)`  
                `if (ausearch_bin.rc == 0 and 'no matches' not in (avc_ausearch.stdout | default('') | lower))`  
                `else (avc_fallback.stdout | default('') | trim)`  
              `}}`

        `- name: Exibir alerta se houver denials AVC recentes`  
          `ansible.builtin.debug:`  
            `msg: "ATENCAO - Denials AVC recentes em {{ inventory_hostname }}:\n{{ recent_avc_output }}"`  
          `when: recent_avc_output | length > 0`

  `handlers:`  
    `- name: Reiniciar servicos pah`  
      `ansible.builtin.systemd:`  
        `name: "{{ item }}"`  
        `state: restarted`  
      `loop: "{{ pah_services }}"`

---

*User prompt: Crie um playbook de verificacao pos-instalacao para testar replicacao PostgreSQL, malha Receptor, servicos OLAM e endpoints do PAH.*

Response: Aqui está o playbook de verificação pós-instalação (**05\_smoke\_test.yml**) para validar de ponta a ponta as quatro camadas do laboratório no **Oracle Linux 9**: replicação física streaming do PostgreSQL, conectividade e topologia da malha Receptor, unidades systemd e resposta HTTP/API do OLAM e endpoints do Private Automation Hub (PAH).

### **Playbook de verificação (05\_smoke\_test.yml)**

`---`  
`- name: Camada 5 - Smoke test pos-instalacao do laboratorio OLAM (OL9)`  
  `hosts: control:worker:db:pah`  
  `become: true`

  `vars:`  
    `pg_module_stream: "16"`  
    `pg_service_name: "postgresql"`  
    `pg_primary_host: "pg-primary.lab.local"`  
    `pg_olam_db_name: "olam"`  
    `pg_pah_db_name: "automationhub"`  
    `receptor_mesh_port: 27199`  
    `olam_services:`  
      `- olam-web`  
      `- olam-dispatcher`  
      `- olam-callback-receiver`  
    `pah_services:`  
      `- pulpcore-api`  
      `- pulpcore-content`  
      `- pulpcore-worker@1`  
      `- pulpcore-worker@2`  
      `- nginx`  
    `olam_check_urls:`  
      `- "http://localhost/api/v2/ping/"`  
      `- "http://localhost/"`  
    `pah_check_urls:`  
      `- "http://localhost/api/galaxy/v3/"`  
      `- "http://localhost/"`

  `tasks:`  
    `# -------------------------------------------------------------------------`  
    `# 1. Verificacao da replicacao fisica PostgreSQL (grupo db)`  
    `# -------------------------------------------------------------------------`  
    `- name: Validar replicacao streaming no PostgreSQL primary`  
      `when: "'db' in group_names and pg_role == 'primary'"`  
      `block:`  
        `- name: Verificar servico PostgreSQL ativo no primary`  
          `ansible.builtin.systemd:`  
            `name: "{{ pg_service_name }}"`  
            `state: started`  
          `check_mode: true`

        `- name: Consultar pg_stat_replication e bancos OLAM/PAH no primary`  
          `become_user: postgres`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `psql -t -A -c "SELECT count(*) FROM pg_stat_replication WHERE state = 'streaming';"`  
          `args:`  
            `executable: /bin/bash`  
          `register: pg_streaming_count`  
          `changed_when: false`

        `- name: Exibir detalhes de pg_stat_replication no primary`  
          `become_user: postgres`  
          `ansible.builtin.command:`  
            `cmd: psql -x -c "SELECT application_name, client_addr, state, sync_state, sent_lsn, replay_lsn FROM pg_stat_replication;"`  
          `register: pg_replication_details`  
          `changed_when: false`

        `- name: Exibir detalhes da replicacao no primary`  
          `ansible.builtin.debug:`  
            `var: pg_replication_details.stdout_lines`

        `- name: Garantir ao menos uma sessao de replicacao em estado streaming`  
          `ansible.builtin.assert:`  
            `that:`  
              `- (pg_streaming_count.stdout | trim | int) >= 1`  
            `fail_msg: "Nenhuma replicacao em estado 'streaming' encontrada em pg_stat_replication no primary."`  
            `success_msg: "Replicacao streaming ativa no primary ({{ pg_streaming_count.stdout | trim }} standby conectado)."`

    `- name: Validar estado de standby e WAL receiver no PostgreSQL standby`  
      `when: "'db' in group_names and pg_role == 'standby'"`  
      `block:`  
        `- name: Verificar se o cluster esta em modo recovery (standby)`  
          `become_user: postgres`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `psql -t -A -c "SELECT pg_is_in_recovery();"`  
          `args:`  
            `executable: /bin/bash`  
          `register: pg_in_recovery`  
          `changed_when: false`

        `- name: Consultar pg_stat_wal_receiver no standby`  
          `become_user: postgres`  
          `ansible.builtin.command:`  
            `cmd: psql -x -c "SELECT status, sender_host, sender_port, written_lsn, last_msg_receipt_time FROM pg_stat_wal_receiver;"`  
          `register: pg_wal_receiver`  
          `changed_when: false`

        `- name: Exibir status do WAL receiver no standby`  
          `ansible.builtin.debug:`  
            `var: pg_wal_receiver.stdout_lines`

        `- name: Garantir que standby esta em recovery e walreceiver esta streaming`  
          `ansible.builtin.assert:`  
            `that:`  
              `- (pg_in_recovery.stdout | trim) == 't'`  
              `- "'streaming' in (pg_wal_receiver.stdout | lower)"`  
            `fail_msg: "Standby nao esta em recovery ou walreceiver nao esta em 'streaming'."`  
            `success_msg: "Standby em modo recovery com walreceiver em estado streaming."`

    `# -------------------------------------------------------------------------`  
    `# 2. Verificacao da rede mesh / Receptor (grupos control e worker)`  
    `# -------------------------------------------------------------------------`  
    `- name: Validar servico e socket do Receptor nos control nodes`  
      `when: "'control' in group_names"`  
      `block:`  
        `- name: Verificar servico receptor ativo nos control nodes`  
          `ansible.builtin.systemd:`  
            `name: receptor`  
            `state: started`  
          `check_mode: true`

        `- name: Consultar status da malha Receptor via receptorctl`  
          `ansible.builtin.command:`  
            `cmd: receptorctl -s /var/run/receptor/receptor.sock status`  
          `register: receptor_status_out`  
          `changed_when: false`

        `- name: Exibir status da malha Receptor`  
          `ansible.builtin.debug:`  
            `var: receptor_status_out.stdout_lines`

        `- name: Validar presenca dos nos de controle e workers na malha`  
          `ansible.builtin.assert:`  
            `that:`  
              `- "'worker' not in groups or groups['worker'] | length == 0 or (receptor_status_out.stdout | regex_search('olam-wrk'))"`  
            `fail_msg: "Workers nao encontrados na malha Receptor."`  
            `success_msg: "Malha Receptor operacional com workers visiveis."`

    `- name: Validar servico receptor e conectividade TCP com control nodes nos workers`  
      `when: "'worker' in group_names"`  
      `block:`  
        `- name: Verificar servico receptor ativo nos worker nodes`  
          `ansible.builtin.systemd:`  
            `name: receptor`  
            `state: started`  
          `check_mode: true`

        `- name: Testar alcanca TCP para cada control node na porta da malha`  
          `ansible.builtin.wait_for:`  
            `host: "{{ item }}"`  
            `port: "{{ receptor_mesh_port }}"`  
            `timeout: 10`  
          `loop: "{{ groups['control'] | default([]) }}"`

    `# -------------------------------------------------------------------------`  
    `# 3. Verificacao dos servicos e endpoints do OLAM (grupo control)`  
    `# -------------------------------------------------------------------------`  
    `- name: Validar servicos e endpoints HTTP/API do OLAM nos control nodes`  
      `when: "'control' in group_names"`  
      `block:`  
        `- name: Verificar unidades systemd do OLAM ativas`  
          `ansible.builtin.systemd:`  
            `name: "{{ item }}"`  
            `state: started`  
          `check_mode: true`  
          `loop: "{{ olam_services }}"`

        `- name: Consultar endpoints locais do OLAM`  
          `ansible.builtin.uri:`  
            `url: "{{ item }}"`  
            `method: GET`  
            `status_code:`  
              `- 200`  
              `- 301`  
              `- 302`  
            `follow_redirects: none`  
            `validate_certs: false`  
          `register: olam_http_checks`  
          `loop: "{{ olam_check_urls }}"`  
          `failed_when: false`

        `- name: Exibir resultados dos endpoints do OLAM`  
          `ansible.builtin.debug:`  
            `msg: "URL {{ item.item }} -> status {{ item.status | default('erro/sem resposta') }}"`  
          `loop: "{{ olam_http_checks.results }}"`

        `- name: Garantir que ao menos um endpoint do OLAM respondeu com sucesso`  
          `ansible.builtin.assert:`  
            `that:`  
              `- olam_http_checks.results | selectattr('status', 'defined') | selectattr('status', 'in', [200, 301, 302]) | list | length > 0`  
            `fail_msg: "Nenhum endpoint do OLAM respondeu com HTTP 200/301/302."`  
            `success_msg: "Endpoints do OLAM respondendo corretamente."`

    `# -------------------------------------------------------------------------`  
    `# 4. Verificacao dos servicos e endpoints do PAH (grupo pah)`  
    `# -------------------------------------------------------------------------`  
    `- name: Validar servicos e endpoints HTTP/API do PAH no host pah`  
      `when: "'pah' in group_names"`  
      `block:`  
        `- name: Verificar unidades systemd do PAH ativas`  
          `ansible.builtin.systemd:`  
            `name: "{{ item }}"`  
            `state: started`  
          `check_mode: true`  
          `loop: "{{ pah_services }}"`

        `- name: Consultar endpoints locais do PAH`  
          `ansible.builtin.uri:`  
            `url: "{{ item }}"`  
            `method: GET`  
            `status_code:`  
              `- 200`  
              `- 301`  
              `- 302`  
            `follow_redirects: none`  
            `validate_certs: false`  
          `register: pah_http_checks`  
          `loop: "{{ pah_check_urls }}"`  
          `failed_when: false`

        `- name: Exibir resultados dos endpoints do PAH`  
          `ansible.builtin.debug:`  
            `msg: "URL {{ item.item }} -> status {{ item.status | default('erro/sem resposta') }}"`  
          `loop: "{{ pah_http_checks.results }}"`

        `- name: Garantir que ao menos um endpoint do PAH respondeu com sucesso`  
          `ansible.builtin.assert:`  
            `that:`  
              `- pah_http_checks.results | selectattr('status', 'defined') | selectattr('status', 'in', [200, 301, 302]) | list | length > 0`  
            `fail_msg: "Nenhum endpoint do PAH respondeu com HTTP 200/301/302."`  
            `success_msg: "Endpoints do PAH respondendo corretamente."`

### **Como executar a partir do deployer**

`ansible-playbook -i inventory/hosts.yml 05_smoke_test.yml`

Se você quiser rodar apenas uma camada específica do smoke test, use \--limit:

`ansible-playbook -i inventory/hosts.yml 05_smoke_test.yml --limit db`  
`ansible-playbook -i inventory/hosts.yml 05_smoke_test.yml --limit control:worker`  
`ansible-playbook -i inventory/hosts.yml 05_smoke_test.yml --limit pah`

---

*User prompt: Adicione ao playbook 05\_smoke\_test.yml uma verificação funcional disparando um trabalho de teste na malha Receptor e checando a conectividade com o Private Automation Hub.*

Response: Aqui está o **05\_smoke\_test.yml** atualizado com a **verificação funcional da malha Receptor** (disparando um trabalho real via receptorctl work submit / receptorctl work results em um nó worker e limpando o trabalho) e a **checagem de conectividade com o Private Automation Hub (PAH)** a partir dos nós control (incluindo teste de alcance HTTP/HTTPS e chamada à API do PAH).

### **05\_smoke\_test.yml atualizado**

`---`  
`- name: Camada 5 - Smoke test pos-instalacao do laboratorio OLAM (OL9)`  
  `hosts: control:worker:db:pah`  
  `become: true`

  `vars:`  
    `pg_module_stream: "16"`  
    `pg_service_name: "postgresql"`  
    `pg_primary_host: "pg-primary.lab.local"`  
    `pg_olam_db_name: "olam"`  
    `pg_pah_db_name: "automationhub"`  
    `receptor_mesh_port: 27199`  
    `receptor_smoke_target_worker: "{{ groups['worker'][0] | default('') }}"`  
    `pah_host: "{{ groups['pah'][0] | default('olpah-01.lab.local') }}"`  
    `pah_base_url: "http://{{ pah_host }}"`  
    `pah_api_endpoint: "/api/galaxy/v3/"`  
    `olam_services:`  
      `- olam-web`  
      `- olam-dispatcher`  
      `- olam-callback-receiver`  
    `pah_services:`  
      `- pulpcore-api`  
      `- pulpcore-content`  
      `- pulpcore-worker@1`  
      `- pulpcore-worker@2`  
      `- nginx`  
    `olam_check_urls:`  
      `- "http://localhost/api/v2/ping/"`  
      `- "http://localhost/"`  
    `pah_check_urls:`  
      `- "http://localhost/api/galaxy/v3/"`  
      `- "http://localhost/"`

  `tasks:`  
    `# -------------------------------------------------------------------------`  
    `# 1. Verificacao da replicacao fisica PostgreSQL (grupo db)`  
    `# -------------------------------------------------------------------------`  
    `- name: Validar replicacao streaming no PostgreSQL primary`  
      `when: "'db' in group_names and pg_role == 'primary'"`  
      `block:`  
        `- name: Verificar servico PostgreSQL ativo no primary`  
          `ansible.builtin.systemd:`  
            `name: "{{ pg_service_name }}"`  
            `state: started`  
          `check_mode: true`

        `- name: Consultar pg_stat_replication no primary`  
          `become_user: postgres`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `psql -t -A -c "SELECT count(*) FROM pg_stat_replication WHERE state = 'streaming';"`  
          `args:`  
            `executable: /bin/bash`  
          `register: pg_streaming_count`  
          `changed_when: false`

        `- name: Exibir detalhes de pg_stat_replication no primary`  
          `become_user: postgres`  
          `ansible.builtin.command:`  
            `cmd: psql -x -c "SELECT application_name, client_addr, state, sync_state, sent_lsn, replay_lsn FROM pg_stat_replication;"`  
          `register: pg_replication_details`  
          `changed_when: false`

        `- name: Exibir detalhes da replicacao no primary`  
          `ansible.builtin.debug:`  
            `var: pg_replication_details.stdout_lines`

        `- name: Garantir ao menos uma sessao de replicacao em estado streaming`  
          `ansible.builtin.assert:`  
            `that:`  
              `- (pg_streaming_count.stdout | trim | int) >= 1`  
            `fail_msg: "Nenhuma replicacao em estado 'streaming' encontrada em pg_stat_replication no primary."`  
            `success_msg: "Replicacao streaming ativa no primary ({{ pg_streaming_count.stdout | trim }} standby conectado)."`

    `- name: Validar estado de standby e WAL receiver no PostgreSQL standby`  
      `when: "'db' in group_names and pg_role == 'standby'"`  
      `block:`  
        `- name: Verificar se o cluster esta em modo recovery (standby)`  
          `become_user: postgres`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `psql -t -A -c "SELECT pg_is_in_recovery();"`  
          `args:`  
            `executable: /bin/bash`  
          `register: pg_in_recovery`  
          `changed_when: false`

        `- name: Consultar pg_stat_wal_receiver no standby`  
          `become_user: postgres`  
          `ansible.builtin.command:`  
            `cmd: psql -x -c "SELECT status, sender_host, sender_port, written_lsn, last_msg_receipt_time FROM pg_stat_wal_receiver;"`  
          `register: pg_wal_receiver`  
          `changed_when: false`

        `- name: Exibir status do WAL receiver no standby`  
          `ansible.builtin.debug:`  
            `var: pg_wal_receiver.stdout_lines`

        `- name: Garantir que standby esta em recovery e walreceiver esta streaming`  
          `ansible.builtin.assert:`  
            `that:`  
              `- (pg_in_recovery.stdout | trim) == 't'`  
              `- "'streaming' in (pg_wal_receiver.stdout | lower)"`  
            `fail_msg: "Standby nao esta em recovery ou walreceiver nao esta em 'streaming'."`  
            `success_msg: "Standby em modo recovery com walreceiver em estado streaming."`

    `# -------------------------------------------------------------------------`  
    `# 2. Verificacao da rede mesh / Receptor + teste funcional de trabalho`  
    `# -------------------------------------------------------------------------`  
    `- name: Validar servico, socket e trabalho funcional do Receptor nos control nodes`  
      `when: "'control' in group_names"`  
      `block:`  
        `- name: Verificar servico receptor ativo nos control nodes`  
          `ansible.builtin.systemd:`  
            `name: receptor`  
            `state: started`  
          `check_mode: true`

        `- name: Consultar status da malha Receptor via receptorctl`  
          `ansible.builtin.command:`  
            `cmd: receptorctl -s /var/run/receptor/receptor.sock status`  
          `register: receptor_status_out`  
          `changed_when: false`

        `- name: Exibir status da malha Receptor`  
          `ansible.builtin.debug:`  
            `var: receptor_status_out.stdout_lines`

        `- name: Validar presenca dos nos workers na malha`  
          `ansible.builtin.assert:`  
            `that:`  
              `- "'worker' not in groups or groups['worker'] | length == 0 or (receptor_status_out.stdout | regex_search('olam-wrk'))"`  
            `fail_msg: "Workers nao encontrados na malha Receptor."`  
            `success_msg: "Malha Receptor operacional com workers visiveis."`

        `- name: Disparar trabalho de teste na malha Receptor direcionado ao worker`  
          `when:`  
            `- inventory_hostname == groups['control'][0]`  
            `- receptor_smoke_target_worker | length > 0`  
          `block:`  
            `- name: Submeter trabalho de teste via receptorctl work submit`  
              `ansible.builtin.shell: |`  
                `set -o pipefail`  
                `receptorctl -s /var/run/receptor/receptor.sock work submit \`  
                  `--node "{{ receptor_smoke_target_worker }}" \`  
                  `--worktype ansible-runner \`  
                  `--command /bin/echo \`  
                  `--params "OLAM_MESH_SMOKE_OK"`  
              `args:`  
                `executable: /bin/bash`  
              `register: receptor_submit_out`  
              `changed_when: true`

            `- name: Extrair work_id submetido`  
              `ansible.builtin.set_fact:`  
                `receptor_work_id: "{{ (receptor_submit_out.stdout | regex_findall('([A-Za-z0-9_-]{6,})') | last) | default('') }}"`

            `- name: Exibir ID do trabalho submetido no Receptor`  
              `ansible.builtin.debug:`  
                `msg: "Trabalho Receptor submetido em {{ receptor_smoke_target_worker }} -> ID: {{ receptor_work_id }}"`

            `- name: Aguardar e coletar resultado do trabalho no Receptor`  
              `ansible.builtin.command:`  
                `cmd: "receptorctl -s /var/run/receptor/receptor.sock work results {{ receptor_work_id }}"`  
              `register: receptor_work_results`  
              `changed_when: false`  
              `retries: 10`  
              `delay: 2`  
              `until:`  
                `- receptor_work_results.rc == 0`  
                `- (receptor_work_results.stdout | trim | length) > 0`  
              `when: receptor_work_id | length > 0`

            `- name: Exibir saida do trabalho executado via Receptor`  
              `ansible.builtin.debug:`  
                `var: receptor_work_results.stdout_lines`  
              `when: receptor_work_id | length > 0`

            `- name: Validar retorno esperado do trabalho na malha Receptor`  
              `ansible.builtin.assert:`  
                `that:`  
                  `- receptor_work_id | length > 0`  
                  `- "'OLAM_MESH_SMOKE_OK' in receptor_work_results.stdout"`  
                `fail_msg: "Falha ao executar ou validar o trabalho de teste na malha Receptor."`  
                `success_msg: "Trabalho funcional executado com sucesso via Receptor no worker {{ receptor_smoke_target_worker }}."`

            `- name: Liberar/limpar trabalho de teste no Receptor`  
              `ansible.builtin.command:`  
                `cmd: "receptorctl -s /var/run/receptor/receptor.sock work release {{ receptor_work_id }}"`  
              `changed_when: true`  
              `failed_when: false`  
              `when: receptor_work_id | length > 0`

    `- name: Validar servico receptor e conectividade TCP com control nodes nos workers`  
      `when: "'worker' in group_names"`  
      `block:`  
        `- name: Verificar servico receptor ativo nos worker nodes`  
          `ansible.builtin.systemd:`  
            `name: receptor`  
            `state: started`  
          `check_mode: true`

        `- name: Testar alcanca TCP para cada control node na porta da malha`  
          `ansible.builtin.wait_for:`  
            `host: "{{ item }}"`  
            `port: "{{ receptor_mesh_port }}"`  
            `timeout: 10`  
          `loop: "{{ groups['control'] | default([]) }}"`

    `# -------------------------------------------------------------------------`  
    `# 3. Verificacao dos servicos, endpoints e conectividade PAH (grupo control)`  
    `# -------------------------------------------------------------------------`  
    `- name: Validar servicos, endpoints e conectividade com PAH nos control nodes`  
      `when: "'control' in group_names"`  
      `block:`  
        `- name: Verificar unidades systemd do OLAM ativas`  
          `ansible.builtin.systemd:`  
            `name: "{{ item }}"`  
            `state: started`  
          `check_mode: true`  
          `loop: "{{ olam_services }}"`

        `- name: Consultar endpoints locais do OLAM`  
          `ansible.builtin.uri:`  
            `url: "{{ item }}"`  
            `method: GET`  
            `status_code:`  
              `- 200`  
              `- 301`  
              `- 302`  
            `follow_redirects: none`  
            `validate_certs: false`  
          `register: olam_http_checks`  
          `loop: "{{ olam_check_urls }}"`  
          `failed_when: false`

        `- name: Exibir resultados dos endpoints do OLAM`  
          `ansible.builtin.debug:`  
            `msg: "URL {{ item.item }} -> status {{ item.status | default('erro/sem resposta') }}"`  
          `loop: "{{ olam_http_checks.results }}"`

        `- name: Garantir que ao menos um endpoint do OLAM respondeu com sucesso`  
          `ansible.builtin.assert:`  
            `that:`  
              `- olam_http_checks.results | selectattr('status', 'defined') | selectattr('status', 'in', [200, 301, 302]) | list | length > 0`  
            `fail_msg: "Nenhum endpoint do OLAM respondeu com HTTP 200/301/302."`  
            `success_msg: "Endpoints do OLAM respondendo corretamente."`

        `- name: Testar alcance TCP da porta HTTP do PAH a partir do control node`  
          `ansible.builtin.wait_for:`  
            `host: "{{ pah_host }}"`  
            `port: 80`  
            `timeout: 10`

        `- name: Consultar API/endpoint do Private Automation Hub a partir do control node`  
          `ansible.builtin.uri:`  
            `url: "{{ pah_base_url }}{{ pah_api_endpoint }}"`  
            `method: GET`  
            `status_code:`  
              `- 200`  
              `- 401`  
              `- 403`  
            `follow_redirects: true`  
            `validate_certs: false`  
          `register: pah_remote_check`  
          `failed_when: false`

        `- name: Exibir resultado da conectividade control -> PAH`  
          `ansible.builtin.debug:`  
            `msg: "Conectividade {{ inventory_hostname }} -> {{ pah_base_url }}{{ pah_api_endpoint }} : HTTP {{ pah_remote_check.status | default('sem resposta') }}"`

        `- name: Validar resposta HTTP valida do PAH a partir do control node`  
          `ansible.builtin.assert:`  
            `that:`  
              `- pah_remote_check.status is defined`  
              `- pah_remote_check.status in [200, 401, 403]`  
            `fail_msg: "Falha de conectividade ou resposta inesperada do PAH ({{ pah_base_url }}{{ pah_api_endpoint }})."`  
            `success_msg: "Conectividade com Private Automation Hub validada (HTTP {{ pah_remote_check.status }})."`

    `# -------------------------------------------------------------------------`  
    `# 4. Verificacao dos servicos e endpoints do PAH (grupo pah)`  
    `# -------------------------------------------------------------------------`  
    `- name: Validar servicos e endpoints HTTP/API do PAH no host pah`  
      `when: "'pah' in group_names"`  
      `block:`  
        `- name: Verificar unidades systemd do PAH ativas`  
          `ansible.builtin.systemd:`  
            `name: "{{ item }}"`  
            `state: started`  
          `check_mode: true`  
          `loop: "{{ pah_services }}"`

        `- name: Consultar endpoints locais do PAH`  
          `ansible.builtin.uri:`  
            `url: "{{ item }}"`  
            `method: GET`  
            `status_code:`  
              `- 200`  
              `- 301`  
              `- 302`  
            `follow_redirects: none`  
            `validate_certs: false`  
          `register: pah_http_checks`  
          `loop: "{{ pah_check_urls }}"`  
          `failed_when: false`

        `- name: Exibir resultados dos endpoints do PAH`  
          `ansible.builtin.debug:`  
            `msg: "URL {{ item.item }} -> status {{ item.status | default('erro/sem resposta') }}"`  
          `loop: "{{ pah_http_checks.results }}"`

        `- name: Garantir que ao menos um endpoint do PAH respondeu com sucesso`  
          `ansible.builtin.assert:`  
            `that:`  
              `- pah_http_checks.results | selectattr('status', 'defined') | selectattr('status', 'in', [200, 301, 302]) | list | length > 0`  
            `fail_msg: "Nenhum endpoint do PAH respondeu com HTTP 200/301/302."`  
            `success_msg: "Endpoints do PAH respondendo corretamente."`

### **Observações práticas do teste funcional**

> * **Trabalho Receptor:** caso o worktype na sua versão do Receptor esteja configurado com outro nome (ou se o ambiente de laboratório usar execução direta sem container/runner), ajuste receptor\_smoke\_target\_worker ou os parâmetros de receptorctl work submit conforme o /etc/receptor/receptor.conf ativo no nó.  
> * **Conectividade PAH:** aceitar 200, 401 ou 403 no endpoint /api/galaxy/v3/ confirma que o nginx e a aplicação do PAH estão alcançáveis pela rede e respondendo à API mesmo quando a autenticação é exigida.

---

*User prompt: Adicione ao playbook 05\_smoke\_test.yml um procedimento ou verificacao de prontidao para failover ou switchover entre pg-primary.lab.local e pg-standby.lab.local.*

Response: Aqui está o **05\_smoke\_test.yml** atualizado com um bloco de **verificação de prontidão para switchover / failover** entre pg-primary.lab.local e pg-standby.lab.local (usando apenas ferramentas/comandos nativos do PostgreSQL 16 do OL9).

O bloco **não promove o standby automaticamente** (para não alterar o estado do laboratório durante o smoke test), mas valida as condições críticas de prontidão:

> * No primary: wal\_level \= replica, hot\_standby \= on, slots de replicação (se houver), lag de LSN (pg\_current\_wal\_lsn() vs sent\_lsn / replay\_lsn) e conectividade do standby.  
> * No standby: pg\_is\_in\_recovery() \= t, pg\_is\_wal\_replay\_paused() \= f, presença de standby.signal, primary\_conninfo válido e pg\_last\_wal\_receive\_lsn() / pg\_last\_wal\_replay\_lsn() sem estagnação.  
> * Ao final, exibe um resumo com os comandos CLI nativos para promover o standby (pg\_ctl promote ou SELECT pg\_promote();) e reintegrar o antigo primary via pg\_rewind / pg\_basebackup.

### **05\_smoke\_test.yml atualizado com verificação de prontidão para switchover / failover**

`---`  
`- name: Camada 5 - Smoke test pos-instalacao e prontidao de failover/switchover OLAM (OL9)`  
  `hosts: control:worker:db:pah`  
  `become: true`

  `vars:`  
    `pg_module_stream: "16"`  
    `pg_data_dir: "/var/lib/pgsql/data"`  
    `pg_bin_dir: "/usr/bin"`  
    `pg_service_name: "postgresql"`  
    `pg_primary_host: "pg-primary.lab.local"`  
    `pg_olam_db_name: "olam"`  
    `pg_pah_db_name: "automationhub"`  
    `pg_max_lag_bytes: 16777216`  
    `receptor_mesh_port: 27199`  
    `receptor_smoke_target_worker: "{{ groups['worker'][0] | default('') }}"`  
    `pah_host: "{{ groups['pah'][0] | default('olpah-01.lab.local') }}"`  
    `pah_base_url: "http://{{ pah_host }}"`  
    `pah_api_endpoint: "/api/galaxy/v3/"`  
    `olam_services:`  
      `- olam-web`  
      `- olam-dispatcher`  
      `- olam-callback-receiver`  
    `pah_services:`  
      `- pulpcore-api`  
      `- pulpcore-content`  
      `- pulpcore-worker@1`  
      `- pulpcore-worker@2`  
      `- nginx`  
    `olam_check_urls:`  
      `- "http://localhost/api/v2/ping/"`  
      `- "http://localhost/"`  
    `pah_check_urls:`  
      `- "http://localhost/api/galaxy/v3/"`  
      `- "http://localhost/"`

  `tasks:`  
    `# -------------------------------------------------------------------------`  
    `# 1. Verificacao da replicacao fisica PostgreSQL (grupo db)`  
    `# -------------------------------------------------------------------------`  
    `- name: Validar replicacao streaming no PostgreSQL primary`  
      `when: "'db' in group_names and pg_role == 'primary'"`  
      `block:`  
        `- name: Verificar servico PostgreSQL ativo no primary`  
          `ansible.builtin.systemd:`  
            `name: "{{ pg_service_name }}"`  
            `state: started`  
          `check_mode: true`

        `- name: Consultar quantidade de sessoes em streaming no primary`  
          `become_user: postgres`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `psql -t -A -c "SELECT count(*) FROM pg_stat_replication WHERE state = 'streaming';"`  
          `args:`  
            `executable: /bin/bash`  
          `register: pg_streaming_count`  
          `changed_when: false`

        `- name: Exibir detalhes de pg_stat_replication no primary`  
          `become_user: postgres`  
          `ansible.builtin.command:`  
            `cmd: psql -x -c "SELECT application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replay_lag_bytes FROM pg_stat_replication;"`  
          `register: pg_replication_details`  
          `changed_when: false`

        `- name: Exibir detalhes da replicacao no primary`  
          `ansible.builtin.debug:`  
            `var: pg_replication_details.stdout_lines`

        `- name: Garantir ao menos uma sessao de replicacao em estado streaming`  
          `ansible.builtin.assert:`  
            `that:`  
              `- (pg_streaming_count.stdout | trim | int) >= 1`  
            `fail_msg: "Nenhuma replicacao em estado 'streaming' encontrada em pg_stat_replication no primary."`  
            `success_msg: "Replicacao streaming ativa no primary ({{ pg_streaming_count.stdout | trim }} standby conectado)."`

    `- name: Validar estado de standby e WAL receiver no PostgreSQL standby`  
      `when: "'db' in group_names and pg_role == 'standby'"`  
      `block:`  
        `- name: Verificar se o cluster esta em modo recovery (standby)`  
          `become_user: postgres`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `psql -t -A -c "SELECT pg_is_in_recovery();"`  
          `args:`  
            `executable: /bin/bash`  
          `register: pg_in_recovery`  
          `changed_when: false`

        `- name: Consultar pg_stat_wal_receiver no standby`  
          `become_user: postgres`  
          `ansible.builtin.command:`  
            `cmd: psql -x -c "SELECT status, sender_host, sender_port, received_lsn, written_lsn, latest_end_lsn, last_msg_receipt_time FROM pg_stat_wal_receiver;"`  
          `register: pg_wal_receiver`  
          `changed_when: false`

        `- name: Exibir status do WAL receiver no standby`  
          `ansible.builtin.debug:`  
            `var: pg_wal_receiver.stdout_lines`

        `- name: Garantir que standby esta em recovery e walreceiver esta streaming`  
          `ansible.builtin.assert:`  
            `that:`  
              `- (pg_in_recovery.stdout | trim) == 't'`  
              `- "'streaming' in (pg_wal_receiver.stdout | lower)"`  
            `fail_msg: "Standby nao esta em recovery ou walreceiver nao esta em 'streaming'."`  
            `success_msg: "Standby em modo recovery com walreceiver em estado streaming."`

    `# -------------------------------------------------------------------------`  
    `# 1b. Verificacao de prontidao para failover / switchover (grupo db)`  
    `# -------------------------------------------------------------------------`  
    `- name: Verificar prontidao para switchover/failover no PostgreSQL primary`  
      `when: "'db' in group_names and pg_role == 'primary'"`  
      `block:`  
        `- name: Consultar parametros e lag de replicacao para switchover no primary`  
          `become_user: postgres`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `psql -t -A -F '|' -c "`  
              `SELECT`  
                `current_setting('wal_level'),`  
                `current_setting('hot_standby'),`  
                `COALESCE(MAX(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn))::bigint, -1)`  
              `FROM pg_stat_replication`  
              `WHERE state = 'streaming';`  
            `"`  
          `args:`  
            `executable: /bin/bash`  
          `register: pg_primary_readiness_raw`  
          `changed_when: false`

        `- name: Consultar slots de replicacao no primary (se houver)`  
          `become_user: postgres`  
          `ansible.builtin.command:`  
            `cmd: psql -x -c "SELECT slot_name, plugin, slot_type, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"`  
          `register: pg_slots_info`  
          `changed_when: false`  
          `failed_when: false`

        `- name: Parsear metricas de prontidao do primary`  
          `ansible.builtin.set_fact:`  
            `pg_primary_fields: "{{ pg_primary_readiness_raw.stdout | trim | split('|') }}"`

        `- name: Validar prontidao do primary para switchover/failover`  
          `ansible.builtin.assert:`  
            `that:`  
              `- (pg_primary_fields | length) == 3`  
              `- (pg_primary_fields[0] | trim) in ['replica', 'logical']`  
              `- (pg_primary_fields[1] | trim) == 'on'`  
              `- (pg_primary_fields[2] | trim | int) >= 0`  
              `- (pg_primary_fields[2] | trim | int) <= (pg_max_lag_bytes | int)`  
            `fail_msg: >`  
              `Primary nao apto para switchover/failover seguro:`  
              `wal_level={{ pg_primary_fields[0] | default('n/a') }},`  
              `hot_standby={{ pg_primary_fields[1] | default('n/a') }},`  
              `replay_lag_bytes={{ pg_primary_fields[2] | default('n/a') }} (limite: {{ pg_max_lag_bytes }}).`  
            `success_msg: >`  
              `Primary pronto para switchover/failover:`  
              `wal_level={{ pg_primary_fields[0] }},`  
              `hot_standby={{ pg_primary_fields[1] }},`  
              `replay_lag_bytes={{ pg_primary_fields[2] }}.`

    `- name: Verificar prontidao para switchover/failover no PostgreSQL standby`  
      `when: "'db' in group_names and pg_role == 'standby'"`  
      `block:`  
        `- name: Verificar presenca de standby.signal no PGDATA do standby`  
          `ansible.builtin.stat:`  
            `path: "{{ pg_data_dir }}/standby.signal"`  
          `register: standby_signal_file`

        `- name: Consultar estado de recovery, replay pause e LSNs no standby`  
          `become_user: postgres`  
          `ansible.builtin.shell: |`  
            `set -o pipefail`  
            `psql -t -A -F '|' -c "`  
              `SELECT`  
                `pg_is_in_recovery(),`  
                `pg_is_wal_replay_paused(),`  
                `COALESCE(pg_last_wal_receive_lsn()::text, ''),`  
                `COALESCE(pg_last_wal_replay_lsn()::text, ''),`  
                `COALESCE(pg_wal_lsn_diff(pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn())::bigint, 0)`  
            `"`  
          `args:`  
            `executable: /bin/bash`  
          `register: pg_standby_readiness_raw`  
          `changed_when: false`

        `- name: Parsear metricas de prontidao do standby`  
          `ansible.builtin.set_fact:`  
            `pg_standby_fields: "{{ pg_standby_readiness_raw.stdout | trim | split('|') }}"`

        `- name: Exibir resumo de prontidao do standby`  
          `ansible.builtin.debug:`  
            `msg:`  
              `- "standby.signal presente: {{ standby_signal_file.stat.exists }}"`  
              `- "pg_is_in_recovery: {{ pg_standby_fields[0] | default('n/a') }}"`  
              `- "pg_is_wal_replay_paused: {{ pg_standby_fields[1] | default('n/a') }}"`  
              `- "last_wal_receive_lsn: {{ pg_standby_fields[2] | default('n/a') }}"`  
              `- "last_wal_replay_lsn: {{ pg_standby_fields[3] | default('n/a') }}"`  
              `- "receive_vs_replay_lag_bytes: {{ pg_standby_fields[4] | default('n/a') }}"`

        `- name: Validar prontidao do standby para promocao (switchover/failover)`  
          `ansible.builtin.assert:`  
            `that:`  
              `- standby_signal_file.stat.exists`  
              `- (pg_standby_fields[0] | trim) == 't'`  
              `- (pg_standby_fields[1] | trim) == 'f'`  
              `- (pg_standby_fields[2] | trim | length) > 0`  
              `- (pg_standby_fields[3] | trim | length) > 0`  
              `- (pg_standby_fields[4] | trim | int) <= (pg_max_lag_bytes | int)`  
            `fail_msg: "Standby nao esta pronto para promocao (verifique standby.signal, recovery, replay pause e lag)."`  
            `success_msg: "Standby pronto para switchover ou failover (sem promocao executada)."`

        `- name: Exibir procedimentos manuais de referencia para switchover e failover`  
          `ansible.builtin.debug:`  
            `msg:`  
              `- "=== SWITCHOVER CONTROLADO (primary saudavel) ==="`  
              `- "1. No primary ({{ pg_primary_host }}): garantir checkpoint/WAL flush e parar/colocar em modo leitura se aplicavel: systemctl stop {{ pg_service_name }}"`  
              `- "2. No standby ({{ inventory_hostname }}): promover a primary: su - postgres -c '{{ pg_bin_dir }}/pg_ctl promote -D {{ pg_data_dir }}'"`  
              `- "3. Reconfigurar antigo primary como standby via pg_rewind (se habilitado) ou pg_basebackup e apontar OLAM/PAH para o novo primary."`  
              `- "=== FAILOVER DE EMERGENCIA (primary indisponivel) ==="`  
              `- "1. No standby ({{ inventory_hostname }}): promover imediatamente: su - postgres -c '{{ pg_bin_dir }}/pg_ctl promote -D {{ pg_data_dir }}'"`  
              `- "2. Atualizar configuracao de banco em OLAM (/etc/tower/conf.d/) e PAH (/etc/pulp/conf.d/database.toml) para o novo primary e reiniciar os servicos."`

    `# -------------------------------------------------------------------------`  
    `# 2. Verificacao da rede mesh / Receptor + teste funcional de trabalho`  
    `# -------------------------------------------------------------------------`  
    `- name: Validar servico, socket e trabalho funcional do Receptor nos control nodes`  
      `when: "'control' in group_names"`  
      `block:`  
        `- name: Verificar servico receptor ativo nos control nodes`  
          `ansible.builtin.systemd:`  
            `name: receptor`  
            `state: started`  
          `check_mode: true`

        `- name: Consultar status da malha Receptor via receptorctl`  
          `ansible.builtin.command:`  
            `cmd: receptorctl -s /var/run/receptor/receptor.sock status`  
          `register: receptor_status_out`  
          `changed_when: false`

        `- name: Exibir status da malha Receptor`  
          `ansible.builtin.debug:`  
            `var: receptor_status_out.stdout_lines`

        `- name: Validar presenca dos nos workers na malha`  
          `ansible.builtin.assert:`  
            `that:`  
              `- "'worker' not in groups or groups['worker'] | length == 0 or (receptor_status_out.stdout | regex_search('olam-wrk'))"`  
            `fail_msg: "Workers nao encontrados na malha Receptor."`  
            `success_msg: "Malha Receptor operacional com workers visiveis."`

        `- name: Disparar trabalho de teste na malha Receptor direcionado ao worker`  
          `when:`  
            `- inventory_hostname == groups['control'][0]`  
            `- receptor_smoke_target_worker | length > 0`  
          `block:`  
            `- name: Submeter trabalho de teste via receptorctl work submit`  
              `ansible.builtin.shell: |`  
                `set -o pipefail`  
                `receptorctl -s /var/run/receptor/receptor.sock work submit \`  
                  `--node "{{ receptor_smoke_target_worker }}" \`  
                  `--worktype ansible-runner \`  
                  `--command /bin/echo \`  
                  `--params "OLAM_MESH_SMOKE_OK"`  
              `args:`  
                `executable: /bin/bash`  
              `register: receptor_submit_out`  
              `changed_when: true`

            `- name: Extrair work_id submetido`  
              `ansible.builtin.set_fact:`  
                `receptor_work_id: "{{ (receptor_submit_out.stdout | regex_findall('([A-Za-z0-9_-]{6,})') | last) | default('') }}"`

            `- name: Exibir ID do trabalho submetido no Receptor`  
              `ansible.builtin.debug:`  
                `msg: "Trabalho Receptor submetido em {{ receptor_smoke_target_worker }} -> ID: {{ receptor_work_id }}"`

            `- name: Aguardar e coletar resultado do trabalho no Receptor`  
              `ansible.builtin.command:`  
                `cmd: "receptorctl -s /var/run/receptor/receptor.sock work results {{ receptor_work_id }}"`  
              `register: receptor_work_results`  
              `changed_when: false`  
              `retries: 10`  
              `delay: 2`  
              `until:`  
                `- receptor_work_results.rc == 0`  
                `- (receptor_work_results.stdout | trim | length) > 0`  
              `when: receptor_work_id | length > 0`

            `- name: Exibir saida do trabalho executado via Receptor`  
              `ansible.builtin.debug:`  
                `var: receptor_work_results.stdout_lines`  
              `when: receptor_work_id | length > 0`

            `- name: Validar retorno esperado do trabalho na malha Receptor`  
              `ansible.builtin.assert:`  
                `that:`  
                  `- receptor_work_id | length > 0`  
                  `- "'OLAM_MESH_SMOKE_OK' in receptor_work_results.stdout"`  
                `fail_msg: "Falha ao executar ou validar o trabalho de teste na malha Receptor."`  
                `success_msg: "Trabalho funcional executado com sucesso via Receptor no worker {{ receptor_smoke_target_worker }}."`

            `- name: Liberar/limpar trabalho de teste no Receptor`  
              `ansible.builtin.command:`  
                `cmd: "receptorctl -s /var/run/receptor/receptor.sock work release {{ receptor_work_id }}"`  
              `changed_when: true`  
              `failed_when: false`  
              `when: receptor_work_id | length > 0`

    `- name: Validar servico receptor e conectividade TCP com control nodes nos workers`  
      `when: "'worker' in group_names"`  
      `block:`  
        `- name: Verificar servico receptor ativo nos worker nodes`  
          `ansible.builtin.systemd:`  
            `name: receptor`  
            `state: started`  
          `check_mode: true`

        `- name: Testar alcanca TCP para cada control node na porta da malha`  
          `ansible.builtin.wait_for:`  
            `host: "{{ item }}"`  
            `port: "{{ receptor_mesh_port }}"`  
            `timeout: 10`  
          `loop: "{{ groups['control'] | default([]) }}"`

    `# -------------------------------------------------------------------------`  
    `# 3. Verificacao dos servicos, endpoints e conectividade PAH (grupo control)`  
    `# -------------------------------------------------------------------------`  
    `- name: Validar servicos, endpoints e conectividade com PAH nos control nodes`  
      `when: "'control' in group_names"`  
      `block:`  
        `- name: Verificar unidades systemd do OLAM ativas`  
          `ansible.builtin.systemd:`  
            `name: "{{ item }}"`  
            `state: started`  
          `check_mode: true`  
          `loop: "{{ olam_services }}"`

        `- name: Consultar endpoints locais do OLAM`  
          `ansible.builtin.uri:`  
            `url: "{{ item }}"`  
            `method: GET`  
            `status_code:`  
              `- 200`  
              `- 301`  
              `- 302`  
            `follow_redirects: none`  
            `validate_certs: false`  
          `register: olam_http_checks`  
          `loop: "{{ olam_check_urls }}"`  
          `failed_when: false`

        `- name: Exibir resultados dos endpoints do OLAM`  
          `ansible.builtin.debug:`  
            `msg: "URL {{ item.item }} -> status {{ item.status | default('erro/sem resposta') }}"`  
          `loop: "{{ olam_http_checks.results }}"`

        `- name: Garantir que ao menos um endpoint do OLAM respondeu com sucesso`  
          `ansible.builtin.assert:`  
            `that:`  
              `- olam_http_checks.results | selectattr('status', 'defined') | selectattr('status', 'in', [200, 301, 302]) | list | length > 0`  
            `fail_msg: "Nenhum endpoint do OLAM respondeu com HTTP 200/301/302."`  
            `success_msg: "Endpoints do OLAM respondendo corretamente."`

        `- name: Testar alcance TCP da porta HTTP do PAH a partir do control node`  
          `ansible.builtin.wait_for:`  
            `host: "{{ pah_host }}"`  
            `port: 80`  
            `timeout: 10`

        `- name: Consultar API/endpoint do Private Automation Hub a partir do control node`  
          `ansible.builtin.uri:`  
            `url: "{{ pah_base_url }}{{ pah_api_endpoint }}"`  
            `method: GET`  
            `status_code:`  
              `- 200`  
              `- 401`  
              `- 403`  
            `follow_redirects: true`  
            `validate_certs: false`  
          `register: pah_remote_check`  
          `failed_when: false`

        `- name: Exibir resultado da conectividade control -> PAH`  
          `ansible.builtin.debug:`  
            `msg: "Conectividade {{ inventory_hostname }} -> {{ pah_base_url }}{{ pah_api_endpoint }} : HTTP {{ pah_remote_check.status | default('sem resposta') }}"`

        `- name: Validar resposta HTTP valida do PAH a partir do control node`  
          `ansible.builtin.assert:`  
            `that:`  
              `- pah_remote_check.status is defined`  
              `- pah_remote_check.status in [200, 401, 403]`  
            `fail_msg: "Falha de conectividade ou resposta inesperada do PAH ({{ pah_base_url }}{{ pah_api_endpoint }})."`  
            `success_msg: "Conectividade com Private Automation Hub validada (HTTP {{ pah_remote_check.status }})."`

    `# -------------------------------------------------------------------------`  
    `# 4. Verificacao dos servicos e endpoints do PAH (grupo pah)`  
    `# -------------------------------------------------------------------------`  
    `- name: Validar servicos e endpoints HTTP/API do PAH no host pah`  
      `when: "'pah' in group_names"`  
      `block:`  
        `- name: Verificar unidades systemd do PAH ativas`  
          `ansible.builtin.systemd:`  
            `name: "{{ item }}"`  
            `state: started`  
          `check_mode: true`  
          `loop: "{{ pah_services }}"`

        `- name: Consultar endpoints locais do PAH`  
          `ansible.builtin.uri:`  
            `url: "{{ item }}"`  
            `method: GET`  
            `status_code:`  
              `- 200`  
              `- 301`  
              `- 302`  
            `follow_redirects: none`  
            `validate_certs: false`  
          `register: pah_http_checks`  
          `loop: "{{ pah_check_urls }}"`  
          `failed_when: false`

        `- name: Exibir resultados dos endpoints do PAH`  
          `ansible.builtin.debug:`  
            `msg: "URL {{ item.item }} -> status {{ item.status | default('erro/sem resposta') }}"`  
          `loop: "{{ pah_http_checks.results }}"`

        `- name: Garantir que ao menos um endpoint do PAH respondeu com sucesso`  
          `ansible.builtin.assert:`  
            `that:`  
              `- pah_http_checks.results | selectattr('status', 'defined') | selectattr('status', 'in', [200, 301, 302]) | list | length > 0`  
            `fail_msg: "Nenhum endpoint do PAH respondeu com HTTP 200/301/302."`  
            `success_msg: "Endpoints do PAH respondendo corretamente."`

---

