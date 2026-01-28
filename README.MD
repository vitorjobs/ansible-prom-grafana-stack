## Sobre o projeto no diretório monitoring-ansible

<!-- 
# Execução apenas verificações com tags
ansible-playbook docker-monitoring-playbook.yml --tags "check"

# Execução limpa (remover e recriar)
ansible-playbook docker-monitoring-playbook.yml --tags "docker,clean" --extra-vars "clean_old=true"

# Verificar sintaxe do playbook
ansible-playbook docker-monitoring-playbook.yml --syntax-check

# Listar variáveis disponíveis
ansible-inventory -i inventory.yml --list

# Testar variáveis
ansible localhost -i inventory.yml -m debug -a "msg='{{ project_path }}'"

# Executar passo a passo
ansible-playbook docker-monitoring-playbook.yml --tags "setup" -v
ansible-playbook docker-monitoring-playbook.yml --tags "config" -v
ansible-playbook docker-monitoring-playbook.yml --tags "docker,start" -v


/**
# 1. Primeiro limpe tudo manualmente
cd ~/monitoring-stack 2>/dev/null || true
docker compose down -v 2>/dev/null || true
docker-compose down -v 2>/dev/null || true
docker network rm monitoring-net 2>/dev/null || true
cd ~
rm -rf monitoring-stack

# 2. Execute o playbook com VERBOSE para ver o que acontece
cd ~/Documentos/Estudos/Ansible/docker-project-setup
ansible-playbook docker-monitoring-playbook.yml -vvv

# 3. Ou execute por partes
ansible-playbook docker-monitoring-playbook.yml --tags "setup,config" -v
ansible-playbook docker-monitoring-playbook.yml --tags "docker,network" -v
ansible-playbook docker-monitoring-playbook.yml --tags "docker,cleanup" -v
ansible-playbook docker-monitoring-playbook.yml --tags "docker,start" -v
  */ 



# ✅ 1️⃣ Validação e checagem de playbooks
🔹 Checar sintaxe (sempre rode primeiro)
ansible-playbook playbook.yml --syntax-check

🔹 Dry-run (não executa nada)
ansible-playbook playbook.yml --check

🔹 Dry-run mostrando diffs
ansible-playbook playbook.yml --check --diff

🔹 Validar inventário
ansible-inventory -i inventory/hosts.ini --list

🔹 Validar grupo específico
ansible-inventory --graph

# 🔍 2️⃣ Logs e níveis de verbosidade
🔹 Verbosidade padrão
ansible-playbook playbook.yml -v

🔹 Verbosidade detalhada
ansible-playbook playbook.yml -vv

🔹 Debug completo (stacktrace, módulos, variáveis)
ansible-playbook playbook.yml -vvv

🔹 Extremamente verboso (último recurso)
ansible-playbook playbook.yml -vvvv

# 📦 3️⃣ Inspecionar variáveis
🔹 Mostrar TODAS as variáveis de um host
ansible localhost -m debug -a "var=hostvars[inventory_hostname]"

🔹 Mostrar uma variável específica
ansible localhost -m debug -a "var=project_path"

🔹 Ver fatos do host
ansible localhost -m setup

🔹 Ver apenas fatos relevantes (exemplo: SO)
ansible localhost -m setup -a "filter=ansible_distribution*"

# 🧠 4️⃣ Debug dentro do playbook
🔹 Debug simples
- debug:
    var: project_path

🔹 Debug formatado
- debug:
    msg:
      - "Projeto: {{ project_name }}"
      - "Diretório: {{ project_path }}"

🔹 Debug condicional
- debug:
    msg: "Diretório existe"
  when: project_dir.stat.exists

# 🧪 5️⃣ Testar tasks isoladas
🔹 Executar apenas uma tag
ansible-playbook playbook.yml --tags destroy

🔹 Pular tasks com tag
ansible-playbook playbook.yml --skip-tags setup

🔹 Iniciar em uma task específica
ansible-playbook playbook.yml --start-at-task="Subir stack de monitoramento"

# 📋 6️⃣ Logs persistentes (arquivo)
🔹 Ativar log em arquivo (ansible.cfg)
[defaults]
log_path = ./ansible.log

Depois:

tail -f ansible.log

# 🔐 7️⃣ Checagem de variáveis obrigatórias
🔹 Falhar se variável não existir
- assert:
    that:
      - project_path is defined
      - project_name is defined

🔹 Definir valor padrão
project_path: "{{ project_path | default('/opt/monitoring') }}"

# 🧩 8️⃣ Validar roles
🔹 Listar roles aplicadas
ansible-playbook playbook.yml --list-tasks

🔹 Listar tags disponíveis
ansible-playbook playbook.yml --list-tags

# 🧹 9️⃣ Diagnóstico de execução Docker (no seu caso)
docker compose ps
docker compose logs
docker ps -a
docker network ls
docker volume ls

# 🧠 1️⃣0️⃣ Comando “tudo em um” (debug completo)
ansible-playbook playbook.yml \
  --check \
  --diff \
  -vvv

# 🏆 Resumo rápido (cola de terminal)
ansible-playbook playbook.yml --syntax-check
ansible-playbook playbook.yml --check
ansible-playbook playbook.yml -vvv
ansible-inventory --list
ansible localhost -m setup -->
