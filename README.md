# Observability — VPS joannegton

Stack leve de observabilidade e segurança para uma VPS pequena (testado em
4 GB de RAM): **Grafana + Prometheus + node-exporter + cAdvisor + CrowdSec**.

| Peça | Para que serve |
|---|---|
| Prometheus | Coleta e guarda métricas (retenção padrão: 15 dias) |
| Grafana | Dashboards e alertas, exposto via Cloudflare Tunnel |
| node-exporter | Métricas da VPS: CPU, memória, disco, rede |
| cAdvisor | Métricas de cada container Docker |
| CrowdSec | Segurança: detecta ataques (SSH, HTTP) e bloqueia IPs; substitui o fail2ban com listas comunitárias de IPs maliciosos |

> Kibana/Elasticsearch **não** entram: consomem RAM demais para esta VPS.
> Logs ficam para uma etapa futura (Loki), se necessário.

## Arquitetura

```text
Internet ──> Cloudflare Tunnel ──> grafana:3000        (único exposto)
                                      │
Prometheus ──scrape 30s──> node-exporter:9100  (VPS)
                       ──> cadvisor:8080       (containers)
                       ──> host:6060           (CrowdSec no host)
Todos os containers na rede Docker externa `backend`.
Nenhuma porta é publicada no host.
```

## Pré-requisitos

- VPS Linux (Ubuntu/Debian) com Docker + Docker Compose v2
- Rede Docker externa `backend` já criada (usada pelas outras stacks):

```bash
docker network create backend   # só se ainda não existir
```

- Um Cloudflare Tunnel rodando na rede `backend` (container `cloudflared`)
- ~1,5 GB de RAM livres e alguns GB de disco

## Instalação do zero

### 1. Clonar na VPS

Seguindo a convenção das stacks: código em `/srv/repos`, deploy em `/srv/stacks`.

```bash
cd /srv/repos
git clone git@github.com:Joannegton/observability.git
mkdir -p /srv/stacks/observability
cp -r /srv/repos/observability/* /srv/stacks/observability/
cd /srv/stacks/observability
```

### 2. Configurar o `.env`

```bash
cp .env.example .env
# Gere uma senha forte direto no arquivo, sem colar em chat:
sed -i "s/^GRAFANA_PASSWORD=.*/GRAFANA_PASSWORD=$(openssl rand -hex 16)/" .env
chmod 600 .env
```

Variáveis:

| Variável | Significado |
|---|---|
| `GRAFANA_ADMIN_USER` | Usuário admin do Grafana (padrão `admin`) |
| `GRAFANA_PASSWORD` | Senha do admin. **Obrigatória**, nunca commitar |
| `GRAFANA_ROOT_URL` | URL pública do Grafana. Sem isso o Grafana mostra "failed to load its application files" atrás do túnel |
| `PROMETHEUS_RETENTION` | Quanto tempo guardar métricas (padrão `15d`) |

### 3. Subir a stack

```bash
docker compose up -d
docker compose ps
docker compose logs -f grafana   # procurar por "HTTP Server Listen"
```

O datasource Prometheus e o dashboard **VPS Overview** já vêm provisionados
(`grafana/provisioning/` + `grafana/dashboards/`), sem clique manual.

### 4. Expor no Cloudflare Tunnel

No painel Zero Trust → Networks → Tunnels → seu túnel → Public Hostnames:

- Subdomain: `grafana` · Domain: `joannegton.com`
- Service: `HTTP` → `grafana:3000`

⚠️ O destino é o **nome do container** (`grafana:3000`), nunca `localhost`:
dentro do container do túnel, localhost é ele mesmo.

Depois acesse `https://grafana.joannegton.com` e entre com o usuário/senha
do `.env` (leia com `cat .env` na VPS; não cole a senha em chat).

## CrowdSec (segurança SSH/HTTP)

O CrowdSec roda **no host** (systemd), não em container, porque precisa
bloquear IPs no firewall da VPS. Ele substitui o fail2ban: além das regras
locais, usa listas comunitárias de IPs já conhecidos por ataque.

### Instalar

```bash
curl -s https://install.crowdsec.net | sudo sh
sudo apt install -y crowdsec crowdsec-firewall-bouncer-iptables
sudo systemctl enable --now crowdsec
```

O bouncer de firewall é quem aplica os bloqueios (iptables/nftables).
Sem bouncer, o CrowdSec só detecta e avisa, não bloqueia.

### Coleções úteis

```bash
sudo cscli collections install crowdsecurity/linux crowdsecurity/sshd
sudo systemctl reload crowdsec
sudo cscli decisions list     # IPs bloqueados agora
sudo cscli alerts list        # ataques detectados
```

Se o fail2ban ainda estiver ativo, desative para não duplicar bloqueio:

```bash
sudo systemctl disable --now fail2ban
```

### Métricas do CrowdSec no Prometheus

Em `/etc/crowdsec/config.yaml`, habilite:

```yaml
prometheus:
  enabled: true
  level: full
  listen_addr: 0.0.0.0
  listen_port: 6060
```

```bash
sudo systemctl restart crowdsec
curl -s http://127.0.0.1:6060/metrics | head
```

O `prometheus.yml` já tem o job `crowdsec` apontando para
`host.docker.internal:6060` (o host visto de dentro do container).

⚠️ **Segurança:** a porta 6060 não pode ficar aberta para a internet.
Garanta no UFW que só a rede Docker alcança:

```bash
sudo ufw deny 6060
sudo ufw allow from 172.16.0.0/12 to any port 6060 proto tcp
sudo ufw status
```

(Ajuste a faixa se a sua rede `backend` usar outra sub-rede:
`docker network inspect backend | grep Subnet`.)

### Alertas no WhatsApp/Telegram

O CrowdSec envia alertas por plugins de notificação
(`/etc/crowdsec/notifications/`), incluindo HTTP genérico — dá para apontar
para um webhook que repassa para WhatsApp/Telegram. Configure o token do
webhook só no arquivo do host, nunca neste repositório.

## Dashboards

- **VPS Overview** (provisionado): CPU, memória, disco e decisões ativas
  do CrowdSec.
- Dashboards prontos da comunidade que combinam com esta stack
  (Grafana → Dashboards → Import):
  - `1860` — Node Exporter Full (VPS completa)
  - `14282` — cAdvisor / containers Docker
  - CrowdSec: buscar "CrowdSec" na galeria de dashboards do Grafana

## Alertas recomendados (Grafana → Alerting)

- Disco `/` acima de 85%
- Memória disponível abaixo de 10% por 10 min
- CPU acima de 90% por 10 min
- Alvo do Prometheus fora do ar (`up == 0` por 5 min)

Combine com o monitoramento do botFinancaSheet (health-check das
aplicações + alerta no Telegram): aqui é a saúde da **máquina**,
lá é a saúde das **aplicações**.

## Atualizar

```bash
cd /srv/repos/observability && git pull
cp -r /srv/repos/observability/* /srv/stacks/observability/   # não sobrescreve o .env
cd /srv/stacks/observability
docker compose pull && docker compose up -d
```

## Troubleshooting

| Sintoma | Causa provável | Correção |
|---|---|---|
| 502 no grafana.joannegton.com | Túnel apontando para `localhost` ou container parado | Destino `grafana:3000`; `docker compose ps` |
| "Grafana has failed to load its application files" | `GF_SERVER_ROOT_URL` ausente/errada | Ajustar `GRAFANA_ROOT_URL` no `.env` e recriar: `docker compose up -d --force-recreate grafana` |
| Datasource Prometheus com erro | URL errada no Grafana | Deve ser `http://prometheus:9090` (nome do container) |
| Job crowdsec DOWN no Prometheus | Métricas desabilitadas ou UFW bloqueando | Conferir `config.yaml`, `curl` local e regra do UFW |
| Grafana pede troca de senha toda vez | Volume `grafana_data` recriado | Não usar `docker compose down -v` |

## Segurança

- Nenhuma porta publicada no host; acesso só via Cloudflare Tunnel.
- Cadastro de usuário no Grafana desligado, acesso anônimo desligado.
- `.env` fora do Git (`.gitignore`), permissão `600` na VPS.
- Se uma senha vazar (ex.: colada em chat), troque na hora: gere outra
  no `.env` e recrie o container. Atenção: a senha do admin só é lida
  na primeira criação do volume; depois troque pela UI do Grafana
  (Profile → Change password) ou via `grafana-cli admin reset-admin-password`.
- cAdvisor roda `privileged` (necessário para ler métricas dos
  containers) — por isso ele **nunca** é exposto no túnel.
- Limites de memória por container (`mem_limit`) para a observabilidade
  nunca derrubar as aplicações.
