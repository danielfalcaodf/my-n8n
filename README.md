# n8n — Self-hosted local (Docker + PostgreSQL)

Instância local do [n8n](https://n8n.io/) rodando via Docker Compose com PostgreSQL como banco de dados.

- Acessível na mesma máquina: `http://localhost:5678`
- Acessível em outras máquinas da rede local: `http://<IP-DA-MÁQUINA>:5678`

Sem Traefik, SSL, domínio ou reverse proxy.

---

## Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/) instalado e em execução
- [Docker Compose](https://docs.docker.com/compose/) (incluso no Docker Desktop; no Linux instale o plugin `docker-compose-plugin`)

---

## Subir o ambiente

```bash
docker compose up -d
```

Aguarde ~30 segundos (PostgreSQL precisa ficar saudável antes do n8n conectar) e acesse:

```
http://localhost:5678
```

---

## Parar o ambiente

```bash
docker compose down
```

Os dados ficam preservados no volume `n8n_data`. Apenas o container é removido.

---

## Ver logs em tempo real

```bash
docker compose logs -f n8n
```

Pressione `Ctrl+C` para sair dos logs sem parar o container.

---

## Recriar os containers (após mudança no compose.yaml ou .env)

```bash
docker compose up -d --force-recreate
```

---

## Apagar volumes (cuidado: apaga todos os dados do n8n)

```bash
docker compose down -v
```

> **Atenção:** este comando apaga o volume `n8n_data` permanentemente. Use somente se quiser um ambiente zerado.

---

## Compartilhamento de arquivos

A pasta `./local-files` é montada no container em `/files`.

Use-a nos nós do n8n (Read/Write File, etc.) com o caminho `/files/seu-arquivo`.

---

## Acesso de outras máquinas na rede local

O Docker publica a porta `5678` em todas as interfaces da máquina host.
Para acessar de outro PC na mesma rede:

1. Descubra o IP da máquina que roda o n8n:

```bash
ip addr show | grep "inet " | grep -v 127
# ou
hostname -I
```

2. Acesse no navegador do outro PC:

```
http://<IP-DA-MÁQUINA>:5678
# ex.: http://192.168.33.100:5678
```

> **Nota sobre "secure cookie":** O n8n disable o flag `Secure` nos cookies via `N8N_SECURE_COOKIE=false` nesta configuração, o que permite login por HTTP em rede local. Não é necessário HTTPS para uso interno.

> **Firewall:** se a porta estiver bloqueada, libere-a no host:
> ```bash
> sudo ufw allow 5678/tcp   # Ubuntu/Debian
> ```

---

## Banco de dados — PostgreSQL

O n8n usa PostgreSQL como banco de dados principal. As credenciais estão no `.env`.

### Verificar conexão com o banco

```bash
docker compose exec postgres psql -U n8n -d n8n -c "\dt"
```

### Ver logs do PostgreSQL

```bash
docker compose logs -f postgres
```

### Backup manual do PostgreSQL

```bash
docker compose exec postgres pg_dump -U n8n n8n > backup-n8n-$(date +%Y%m%d).sql
```

### Restaurar backup

```bash
docker compose exec -T postgres psql -U n8n -d n8n < backup-n8n-YYYYMMDD.sql
```

---

## Migração do SQLite para PostgreSQL

Se o n8n foi iniciado anteriormente sem banco configurado (SQLite padrão), use o script de migração:

```bash
chmod +x scripts/migrate-sqlite-to-postgres.sh
./scripts/migrate-sqlite-to-postgres.sh
```

O script:
1. Para o stack atual
2. Exporta workflows e credenciais do SQLite via `n8n export:*`
3. Sobe o stack com PostgreSQL
4. Importa os dados exportados
5. Preserva o volume SQLite (não apaga nada)

---

## Observação sobre localhost e webhooks externos

Esta configuração é **exclusiva para uso local**.

Webhooks criados no n8n ficam disponíveis apenas dentro da sua máquina (`http://localhost:5678/webhook/...`).

Serviços externos (ex.: GitHub, Stripe, WhatsApp) **não conseguem** alcançar este endereço.

Se precisar expor webhooks externamente, considere usar o [n8n Cloud](https://n8n.io/cloud/) ou configurar um túnel como [ngrok](https://ngrok.com/) — isso exige uma configuração separada, não coberta aqui.

---

## Problemas comuns

### "secure cookie" ao acessar de outro PC

```
Your n8n server is configured to use a secure cookie...
```

Causado por acesso via HTTP fora do `localhost`. Já corrigido com `N8N_SECURE_COOKIE=false` no `.env`.
Se o erro persistir, confirme que a variável está no `.env` e recrie o container:

```bash
docker compose up -d --force-recreate
```

---

### n8n não conecta ao PostgreSQL na inicialização

Verifique se o healthcheck do postgres passou antes do n8n subir:

```bash
docker compose ps
docker compose logs postgres
```

O `depends_on` com `condition: service_healthy` já garante a ordem, mas em sistemas lentos pode ser necessário aguardar mais. Se persistir:

```bash
docker compose restart n8n
```

---

### Porta 5678 já está em uso

```
Error: bind: address already in use
```

Verifique o que está usando a porta:

```bash
sudo lsof -i :5678
# ou
sudo ss -tlnp | grep 5678
```

Encerre o processo conflitante ou altere a porta no `compose.yaml` e no `.env` (ex.: `"5679:5678"` e `N8N_PORT=5678`).

---

### Problema de permissão de arquivos no Windows

Se o container não subir e os logs mostrarem erro relacionado a permissões de configuração, edite o `.env` e altere:

```env
N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=false
```

Depois recrie o container:

```bash
docker compose up -d --force-recreate
```

---

### Container sobe mas não abre no navegador

1. Verifique se o container está rodando:

```bash
docker compose ps
```

2. Verifique os logs por erros:

```bash
docker compose logs n8n
```

3. Aguarde o healthcheck passar (até ~30s na primeira vez).

4. Confirme que está acessando `http://localhost:5678` (sem HTTPS, sem trailing slash).
