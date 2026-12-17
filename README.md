# olam-distributed

Laboratório distribuido de OLAM
Gerado com ajuda do Gemini

17/12/2026 - Não revisado nem testado, apenas gerado pelo Gemini
https://share.gemini.google/Gu7bU2lsgIuY

01_postgres_replication.yml
02_mesh_receptor.yml
03_olam_services.yml
04_pah_install.yml
05_smoke_test.yml

Smoke teste
```
# Todos
ansible-playbook -i inventory/hosts.yml 05_smoke_test.yml
```

```
# Limitando execução
ansible-playbook -i inventory/hosts.yml 05_smoke_test.yml --limit db
ansible-playbook -i inventory/hosts.yml 05_smoke_test.yml --limit control:worker
ansible-playbook -i inventory/hosts.yml 05_smoke_test.yml --limit pah
```

