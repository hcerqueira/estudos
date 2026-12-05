# 🧠 Trilha Completa de Automação, Troubleshooting e Projetos Cloud

> Desenvolvido para Analistas de Infraestrutura que desejam aprimorar suas habilidades em **Shell Script (Linux)**, **PowerShell (Windows)**, **Python** e **Java**, com foco em **automação, troubleshooting, redes** e **Cloud**.

---

## 🗂️ Estrutura Geral da Trilha

| Nível | Objetivo | Linguagens | Tipo de Projeto |
|-------|-----------|-------------|-----------------|
| 🟢 Iniciante | Fundamentos e boas práticas | Shell / PowerShell | Scripts simples e utilitários |
| 🟡 Intermediário | Padronização e automação | Shell / PowerShell | Health checks, backups, logs |
| 🔵 Avançado | Diagnóstico e troubleshooting | Shell / Python | Performance e rede |
| 🟣 Especialista | Integração e Cloud | Python / Java / Shell | Projetos híbridos e dashboards |

---

## 🟢 **Nível 1 – Fundamentos e Utilidades Diárias (Shell & PowerShell)**

> Objetivo: automatizar pequenas tarefas que reduzem tempo e erro humano.

### 🧩 Projetos Recomendados
- **Monitor de Espaço em Disco**
  - Verifica partições acima de 80% e gera alerta.
  - 💡 *Integre com `crontab` ou `Task Scheduler`.*

- **Verificador de Serviços Críticos**
  - Monitora e reinicia serviços essenciais automaticamente (`sshd`, `nginx`, `mysql`).

- **Limpeza de Logs Antigos**
  - Remove arquivos `.log` com mais de 15 dias (automatizado via `find` ou `PowerShell`).

- **Coletor de Status do Sistema**
  - Snapshot de CPU, memória, uptime e processos para logs ou relatórios.

---

## 🟡 **Nível 2 – Automação e Padronização (Shell & PowerShell)**

> Objetivo: criar scripts reutilizáveis para múltiplos servidores e ambientes.

### ⚙️ Projetos de Manutenção
- **Health Check Automatizado**
  - Coleta métricas de CPU, RAM, disco e rede.
  - Exporta para CSV ou HTML para fácil análise.

- **Backup com Rotação**
  - Compacta diretórios críticos e remove versões antigas.
  - Logs detalhados e alertas de erro.

- **Verificador de Conectividade e DNS**
  - Testa latência e resolução de nomes em vários hosts.

- **Gerenciador de Logs Centralizado**
  - Compacta e envia logs via `rsync` ou `robocopy` para um servidor central.

---

## 🔵 **Nível 3 – Troubleshooting e Diagnóstico Avançado**

> Objetivo: desenvolver ferramentas que identifiquem problemas automaticamente e facilitem o diagnóstico.

### 🧠 Projetos Recomendados
- **Analisador de Uso de CPU**
  - Detecta picos e registra top processos e logs correlatos.

- **Detector de Perda de Pacotes e Latência**
  - Monitora ping periodicamente e registra quedas com timestamp.

- **Script de Baseline de Performance**
  - Cria métricas médias históricas e compara com o estado atual.

- **Analisador de Logs Inteligente**
  - Identifica e ranqueia mensagens de erro mais recorrentes.

---

## 🟣 **Nível 4 – Automação Híbrida e Integração Cloud**

> Objetivo: integrar informações de múltiplos sistemas e gerar relatórios unificados.

### 🌐 Projetos Cross-Platform
- **Inventário de Infraestrutura**
  - Coleta informações de hardware, rede e SO (Linux + Windows).

- **Dashboard de Status em HTML**
  - Exibe status de servidores (CPU, RAM, disco, uptime).

- **Script de Update Controlado**
  - Executa atualizações com logs, snapshots e rollback controlado.

- **Sincronização de Configurações**
  - Mantém arquivos críticos uniformes entre servidores (`rsync`, `robocopy`).

---

# ☁️ Trilha Avançada de Projetos em Python e Java

> Roteiro para criar automações e ferramentas completas de **backup, monitoramento e rede**, com integração a **Cloud**.

---

## 🧩 **Projeto 1 – Gerenciador de Backups Centralizado (Python)**

### 🎯 Objetivo
Automatizar backups de bancos de dados e diretórios de serviços.

### 🧱 Funcionalidades
- Backup de MySQL, PostgreSQL e MongoDB;
- Rotação automática e logs de execução;
- Envio para storage remoto (S3, NFS, FTP);
- Alertas via e-mail ou Telegram;
- Função de restauração integrada.

### 🚀 Evoluções
- Interface web com Flask;
- Agendamento com `cron` ou `systemd`;
- Integração com Cloud (AWS S3, Azure Blob, GCP Storage).

---

## 🌐 **Projeto 2 – Automação e Diagnóstico de Rede (Python)**

### 🎯 Objetivo
Automatizar verificações de rede e coletar métricas de desempenho.

### 🧱 Funcionalidades
- Ping e análise de perda de pacotes;
- `Traceroute` automático e logging;
- Detecção de broadcast excessivo;
- Geração de relatórios históricos.

### 🚀 Evoluções
- Coleta SNMP com `pysnmp`;
- Diagnóstico de VPCs Cloud;
- Visualização de métricas em dashboard web.

---

## 🕵️ **Projeto 3 – Scripts de Diagnóstico Rápido (Shell Script)**

### 🎯 Objetivo
Simplificar diagnósticos de rede e servidor com scripts curtos.

### 🧱 Soluções Recomendadas
- Ping contínuo com log;
- Teste de rota (`traceroute`);
- Monitoramento de broadcast;
- Verificação de status de serviços essenciais.

### 🚀 Evoluções
- Adicionar cores e formatação ANSI;
- Centralizar logs;
- Exportar para CSV/JSON.

---

## ☕ **Projeto 4 – Soluções em Java para Monitoramento**

### 🎯 Objetivo
Criar ferramentas robustas em **Java** para monitoramento e análise.

### 🧱 Funcionalidades
- Diagnóstico de rede (ping, DNS, portas);
- Health checks via API REST (Spring Boot);
- Agente local com métricas de CPU/RAM;
- Relatórios em JSON;
- Integração com Prometheus, Grafana e InfluxDB.

### 🚀 Evoluções
- Sistema distribuído de coleta;
- Painel web (JavaFX ou Angular);
- Integração com mensageria (Kafka, RabbitMQ).

---

## ⚙️ **Projetos Híbridos (Python + Java + Shell)**

### 💡 Ideias
- Agentes Python enviando métricas a servidor Java;
- Dashboards Flask com backend Java;
- Shell scripts para deploy e chamadas de APIs REST;
- Automação de redes Cloud híbridas.

---

## 💼 **Soluções Úteis para o Dia a Dia**

- Verificador de conectividade com log;
- Monitor de portas TCP abertas;
- Limpeza automática de logs;
- Teste de DNS e latência de gateway;
- Atualização automática de pacotes;
- Relatório diário de status via e-mail/HTML.

---

## 🧰 **Boas Práticas**

- Utilize **ShellCheck** para validar Shell Scripts → [https://www.shellcheck.net](https://www.shellcheck.net)  
- Sempre inclua **timestamps** nos logs:
  ```bash
  echo "$(date '+%F %T') - [INFO] Script executado com sucesso." >> /var/log/scripts.log
  ```
- Use prefixos padronizados para variáveis (`SRV_`, `NET_`, `CFG_`);
- Versione todos os scripts no **Git**;
- Teste em ambientes de **staging** antes da produção.


## ✅ Já aplicado na prática

Itens da trilha que já saíram do papel, em ambiente real:

| Item da trilha | Como foi aplicado |
|---|---|
| Backup com rotação + logs | Scripts de backup por serviço (bancos + arquivos), com retenção configurável e envio para share SMB dedicado |
| Relatório de status por e-mail | Relatório semanal de backups com `systemd` timer e conta de serviço só-leitura |
| Inventário de infraestrutura (Linux + Windows) | Coleta em Shell/Python nos servidores Linux e em PowerShell no Active Directory |
| Atualização automática de pacotes | `unattended-upgrades` restrito a atualizações de segurança |
| Snapshot e rollback | Timeshift semanal e backup/restauração de configurações do desktop |
| Agendamento com `systemd` | Timers e serviços de usuário no lugar do `cron` |

**Próximos da fila:** monitor de disco e serviços com alerta, detector de perda de pacotes, dashboard HTML de status.

---

📘 **Autor:** Henrique Cerqueira
📅 **Última atualização:** 2026-12-04
