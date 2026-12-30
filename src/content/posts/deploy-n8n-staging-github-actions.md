---
title: "Como fazer deploy do n8n em staging com GitHub Actions: Guia Prático CI/CD"
description: "Pipeline CI/CD completo: deploy n8n staging via GitHub Actions, Docker Compose, secrets seguros, healthcheck zero-downtime e rollback rápido. Passo a passo direto."
cluster: "dev"
formato: "como fazer/automatizar"
pubDate: 2026-12-30
image: "https://www.automacao.art.br/images/posts/deploy-n8n-staging-github-actions.jpg"
imageAlt: "Arquitetura deploy n8n staging GitHub Actions VPS Docker Compose"
draft: false
---

<!-- SEO Meta Tags (inserir no <head> da página) -->
<!-- title: Como fazer deploy do n8n em staging com GitHub Actions: Pipeline Zero-Downtime -->
<!-- meta name="description" content="Pipeline CI/CD completo: deploy n8n em staging via GitHub Actions, Docker Compose, secrets seguros, healthcheck zero-downtime e rollback rápido. Passo a passo técnico." -->
<!-- link rel="canonical" href="https://seudominio.com/como-fazer-deploy-n8n-staging-github-actions" -->
<!-- slug sugerido: como-fazer-deploy-n8n-staging-github-actions -->

<h2>Como fazer deploy do n8n em um ambiente de staging com GitHub Actions</h2>

<p>Aprender <strong>como fazer deploy do n8n em um ambiente de staging com GitHub Actions</strong> transforma um processo manual e arriscado em um fluxo versionado, auditável e com zero-downtime real. Você conecta seu repositório GitHub a uma VPS via SSH usando GitHub Actions: o workflow roda <code>docker compose pull &amp;&amp; docker compose up -d --remove-orphans</code> no servidor de staging após cada push na branch <code>main</code> ou <code>develop</code>. O pipeline usa secrets do GitHub para credenciais, healthcheck do Docker para garantir zero-downtime e Nginx Proxy Manager para expor <code>staging.seudominio.com</code> com SSL válido. Tudo versionado, auditável e reversível.</p>

<p>O segredo que a documentação não destaca: use <code>docker compose up --remove-orphans</code> em vez de <code>down/up</code> — mantém o container antigo rodando até o novo passar no healthcheck, eliminando janela de indisponibilidade. Se o healthcheck falhar, o container novo morre e o tráfego continua no antigo.</p>

<h2>Visão geral da arquitetura do pipeline</h2>

<p>A arquitetura é linear: <strong>GitHub Repo</strong> → <strong>GitHub Actions Runner (hosted)</strong> → <strong>SSH</strong> → <strong>VPS Staging</strong> → <strong>Docker Compose (n8n + Postgres + Nginx)</strong> → <strong>Usuário acessa staging.seudominio.com</strong>. O runner hospedado pelo GitHub executa o deploy via ação <code>appleboy/ssh-action</code>; nada roda na sua máquina local.</p>

<ul>
  <li>VPS com Ubuntu 22.04+ acessível via SSH na porta 22 (ou custom)</li>
  <li>Docker Engine 24+ e Docker Compose v2 (plugin) instalados</li>
  <li>Usuário <code>deploy</code> não-root com chave <code>ed25519</code> dedicada</li>
  <li>Domínio/subdomínio apontando para o IP da VPS (A record)</li>
  <li>Repositório GitHub com branch <code>main</code> protegida</li>
  <li>Nginx Proxy Manager ou Nginx puro configurado para TLS</li>
</ul>

<p><strong>Diagrama mental</strong></p>
<ul>
  <li>Push na <code>main</code> dispara workflow</li>
  <li>Job <code>lint</code> valida <code>docker-compose.staging.yml</code> com <code>hadolint</code></li>
  <li>Job <code>deploy</code> abre SSH, puxa imagem <code>n8nio/n8n:latest</code>, sobe stack</li>
  <li>Healthcheck <code>/healthz</code> valida container antes de liberar tráfego</li>
  <li>Notificação no Discord/Slack com link da run</li>
</ul>

<p>Se você nunca mexeu com containers, entenda o básico no <a href="/docker-o-que-e-explicado-simples">Docker: o que é explicado simples</a> antes de seguir.</p>

<h2>Preparando o servidor de staging (VPS) para receber o deploy</h2>

<p>Crie usuário dedicado e chave SSH <code>ed25519</code> sem senha — mais seguro que RSA 4096 e aceito por padrão no GitHub Actions.</p>

<ol>
  <li><code>adduser --disabled-password --gecos "" deploy</code></li>
  <li><code>usermod -aG docker deploy</code> (evita <code>sudo</code> no compose)</li>
  <li>No seu PC: <code>ssh-keygen -t ed25519 -f ~/.ssh/n8n_staging_deploy -C "github-actions-deploy"</code></li>
  <li><code>ssh-copy-id -i ~/.ssh/n8n_staging_deploy.pub deploy@SEU_IP_VPS</code></li>
  <li>Teste: <code>ssh -i ~/.ssh/n8n_staging_deploy deploy@SEU_IP_VPS "docker compose version"</code></li>
</ol>

<p>Estrutura de pastas no servidor:</p>
<pre><code>/opt/n8n-staging/
├── docker-compose.staging.yml
├── .env.staging          # NÃO versionar
├── nginx/
│   └── conf.d/
│       └── staging.conf  # proxy_pass http://n8n:5678
└── data/
    ├── n8n/              # volumes persistentes
    └── postgres/
</code></pre>

<p>Instale Nginx Proxy Manager via Docker Compose separado (<code>/opt/npm/</code>) — interface web para emitir SSL Let's Encrypt no subdomínio <code>staging.seudominio.com</code> e apontar para <code>http://n8n-staging:5678</code>. As webhooks do n8n (ex.: <code>https://staging.seudominio.com/webhook/...</code>) passam pelo proxy; entenda o fluxo no <a href="/o-que-e-api-explicado-simples">O que é API explicado simples</a>.</p>

<p><strong>Dica de quem opera:</strong> desative login por senha no <code>/etc/ssh/sshd_config</code> (<code>PasswordAuthentication no</code>) e reinicie <code>sshd</code>. Só a chave <code>ed25519</code> entra — evita brute-force que derruba o deploy.</p>

<h2>Estrutura do repositório: Docker Compose e arquivos de ambiente</h2>

<pre><code>repo-root/
├── .github/
│   └── workflows/
│       └── deploy-staging.yml
├── docker-compose.staging.yml
├── .env.example          # versionado, sem secrets reais
├── .env.staging          # NÃO versionado (gitignore)
├── nginx/
│   └── staging.conf
└── README.md
</code></pre>

<p><strong>docker-compose.staging.yml</strong> (versão mínima funcional):</p>

<pre><code>version: "3.8"

services:
  n8n:
    image: n8nio/n8n:latest
    container_name: n8n-staging
    restart: unless-stopped
    networks:
      - n8n-net
    volumes:
      - n8n_data:/home/node/.n8n
      - ./nginx/staging.conf:/etc/nginx/conf.d/default.conf:ro
    environment:
      - N8N_HOST=staging.seudominio.com
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - NODE_ENV=production
      - GENERIC_TIMEZONE=America/Sao_Paulo
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8n
      - DB_POSTGRESDB_PASSWORD=${DB_PASSWORD}
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost:5678/healthz"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 20s

  postgres:
    image: postgres:16-alpine
    container_name: postgres-staging
    restart: unless-stopped
    networks:
      - n8n-net
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=n8n
      - POSTGRES_USER=n8n
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U n8n -d n8n"]
      interval: 10s
      timeout: 5s
      retries: 5

networks:
  n8n-net:
    driver: bridge

volumes:
  n8n_data:
  postgres_data:
</code></pre>

<p><strong>.env.example</strong> (versionado):</p>
<pre><code>DB_PASSWORD=troque_por_senha_forte
N8N_ENCRYPTION_KEY=gere_com_openssl_rand_base64_32
GENERIC_TIMEZONE=America/Sao_Paulo
</code></pre>

<p><strong>.env.staging</strong> (no servidor, <strong>nunca</strong> no git): valores reais. O pipeline injeta via <code>ssh-action</code> com <code>env_file</code> ou <code>--env-file</code>.</p>

<p>Referência oficial de variáveis e requisitos: <a href="https://docs.n8n.io/hosting/docker/" target="_blank" rel="noopener noreferrer">n8n.io/docs/hosting/docker</a>.</p>

<p><strong>Pulo do gato:</strong> o <code>healthcheck</code> do n8n usa <code>wget</code> interno — não depende de <code>curl</code> na imagem. Se trocar para imagem <code>alpine</code> custom, instale <code>wget</code> ou mude para <code>nc -z localhost 5678</code>.</p>

<h2>Configurando Secrets e Variáveis no GitHub Actions</h2>

<p>Vá em <strong>Settings → Secrets and variables → Actions</strong>. Use <strong>Environment Secrets</strong> (ambiente <code>staging</code>) para isolar credenciais de produção; <strong>Repository Secrets</strong> servem para valores compartilhados (ex.: <code>GENERIC_TIMEZONE</code>).</p>

<table>
  <thead>
    <tr>
      <th>Secret</th>
      <th>Onde obter</th>
      <th>Exemplo</th>
      <th>Escopo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SSH_HOST</td>
      <td>IP público da VPS</td>
      <td>203.0.113.45</td>
      <td>Environment (staging)</td>
    </tr>
    <tr>
      <td>SSH_USER</td>
      <td>Usuário criado no servidor</td>
      <td>deploy</td>
      <td>Environment (staging)</td>
    </tr>
    <tr>
      <td>SSH_KEY</td>
      <td>Conteúdo de <code>~/.ssh/n8n_staging_deploy</code> (privada)</td>
      <td>-----BEGIN OPENSSH PRIVATE KEY-----...</td>
      <td>Environment (staging)</td>
    </tr>
    <tr>
      <td>SSH_PORT</td>
      <td>Porta SSH do servidor</td>
      <td>22</td>
      <td>Environment (staging)</td>
    </tr>
    <tr>
      <td>N8N_ENCRYPTION_KEY</td>
      <td><code>openssl rand -base64 32</code> (gere uma vez, guarde)</td>
      <td>X7kL9mN2pQ4rT6vY...</td>
      <td>Environment (staging)</td>
    </tr>
    <tr>
      <td>DB_PASSWORD</td>
      <td>Senha forte p/ Postgres (<code>openssl rand -base64 24</code>)</td>
      <td>K8jH3gF1...</td>
      <td>Environment (staging)</td>
    </tr>
    <tr>
      <td>GENERIC_TIMEZONE</td>
      <td>Fuso do seu negócio</td>
      <td>America/Sao_Paulo</td>
      <td>Repository</td>
    </tr>
  </tbody>
</table>

<p>Para gerar a <code>N8N_ENCRYPTION_KEY</code> sem sair do terminal: <code>openssl rand -base64 32 | tr -d '\n'</code>. Se preferir, peça a uma IA — veja <a href="/como-usar-a-api-do-chatgpt-para-iniciantes">como usar a API do ChatGPT para iniciantes</a> — mas rode o comando localmente; não envie a chave para nenhum chat.</p>

<p><strong>Detalhe crítico:</strong> a <code>N8N_ENCRYPTION_KEY</code> <strong>não pode mudar</strong> entre deploys — se mudar, o n8n não descriptografa credenciais salvas (API keys, OAuth tokens) e workflows param de rodar. Guarde em gerenciador de senhas (Bitwarden, 1Password) e repliche idêntica em produção.</p>

<h2>Workflow YAML completo: build, lint e deploy zero-downtime</h2>

<p>O arquivo <code>.github/workflows/deploy-staging.yml</code> abaixo roda <code>hadolint</code> no compose, faz <code>docker compose pull</code> e sobe a stack com <code>up --remove-orphans</code> — o container antigo só cai depois que o novo passa no <code>healthcheck</code>. Copie, ajuste o <code>SSH_HOST</code> nos secrets e pronto.</p>

<pre><code>name: Deploy n8n Staging

on:
  push:
    branches: [main, develop]
  workflow_dispatch:

permissions:
  contents: read

env:
  COMPOSE_FILE: docker-compose.staging.yml
  ENV_FILE: .env.staging

jobs:
  lint:
    name: Lint Docker Compose
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run hadolint
        uses: hadolint/hadolint-action@v3.1.0
        with:
          dockerfile: ${{ env.COMPOSE_FILE }}
          failure-threshold: error

  deploy:
    name: Deploy to Staging VPS
    needs: lint
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4

      - name: Create .env.staging on runner
        run: |
          cat &lt;&lt;EOF &gt; ${{ env.ENV_FILE }}
          DB_PASSWORD=${{ secrets.DB_PASSWORD }}
          N8N_ENCRYPTION_KEY=${{ secrets.N8N_ENCRYPTION_KEY }}
          GENERIC_TIMEZONE=${{ secrets.GENERIC_TIMEZONE }}
          EOF

      - name: Copy compose + env to VPS
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          port: ${{ secrets.SSH_PORT }}
          source: "${{ env.COMPOSE_FILE }},${{ env.ENV_FILE }}"
          target: /opt/n8n-staging/

      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          port: ${{ secrets.SSH_PORT }}
          script: |
            cd /opt/n8n-staging
            docker compose pull
            docker compose up -d --remove-orphans
            echo "Aguardando healthcheck..."
            timeout 120 bash -c 'until docker compose ps --format json | jq -e ".[] | select(.Health == \"healthy\")" &gt;/dev/null; do sleep 5; done'
            echo "Deploy OK"

      - name: Notify Discord on success
        if: success()
        run: |
          curl -X POST ${{ secrets.DISCORD_WEBHOOK }} \
            -H "Content-Type: application/json" \
            -d "{\"content\":\"✅ Deploy staging OK: https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }}\"}"

      - name: Notify Discord on failure
        if: failure()
        run: |
          curl -X POST ${{ secrets.DISCORD_WEBHOOK }} \
            -H "Content-Type: application/json" \
            -d "{\"content\":\"❌ Deploy staging FALHOU: https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }}\"}"
</code></pre>

<p><strong>Pontos que evitam dor de cabeça:</strong></p>
<ul>
  <li><code>timeout 120</code> no healthcheck — se o container não ficar <code>healthy</code> em 2 min, o job falha e o container antigo segue rodando</li>
  <li><code>jq</code> parseia <code>docker compose ps --format json</code> para checar status real, não só exit code do <code>up</code></li>
  <li>Secrets <code>DISCORD_WEBHOOK</code> (ou Slack/Telegram) vão no environment <code>staging</code></li>
</ul>

<p>Quer revisar o YAML com IA antes de commitar? Veja <a href="/vibe-coding-o-que-e-e-como-comecar">vibe coding: o que é e como começar</a> — cole o arquivo e peça "ache falhas de segurança e idempotência".</p>

<p><strong>Curiosidade de quem opera:</strong> o <code>appleboy/ssh-action</code> abre uma sessão <strong>não-interativa</strong>; variáveis de ambiente do <code>.bashrc</code> não carregam. Por isso o <code>cd /opt/n8n-staging</code> explícito e o <code>docker compose</code> com caminho absoluto funciona — <code>docker</code> está no <code>PATH</code> do sistema, não do usuário.</p>

<h2>Validação pós-deploy: healthchecks, smoke tests e notificações</h2>

<p>O <code>healthcheck</code> do Docker garante que o container responde em <code>/healthz</code> antes de liberar tráfego; adicione um step de <code>curl</code> no webhook de teste para validar a pilha completa (Nginx → n8n → Postgres). Notifique no Discord/Slack/Telegram com link direto para a run da Action.</p>

<ol>
  <li>No final do job <code>deploy</code>, adicione step <code>Smoke test webhook</code>:
    <pre><code>- name: Smoke test webhook
  run: |
    curl -sf "https://staging.seudominio.com/webhook/test" \
      -H "Content-Type: application/json" \
      -d '{"ping":true}' | grep -q '"pong":true'
    echo "Webhook respondeu OK"</code></pre>
    Resultado esperado: exit 0 se o webhook devolve JSON com <code>pong:true</code>; falha derruba o job e dispara alerta.
  </li>
  <li>Configure secret <code>DISCORD_WEBHOOK</code> (ou <code>SLACK_WEBHOOK</code>, <code>TELEGRAM_BOT_TOKEN</code> + <code>TELEGRAM_CHAT_ID</code>) no environment <code>staging</code>.</li>
  <li>Use <code>if: always()</code> no step de notificação para avisar tanto sucesso quanto falha — o link <code>https://github.com/&lt;repo&gt;/actions/runs/&lt;run_id&gt;</code> leva direto aos logs.</li>
</ol>

<p>Documentação oficial de healthchecks no Docker Compose: <a href="https://docs.docker.com/compose/compose-file/05-services/#healthcheck" target="_blank" rel="noopener noreferrer">docs.docker.com/compose/healthcheck</a>.</p>

<p><strong>Detalhe que só quem monitora sabe:</strong> o endpoint <code>/healthz</code> do n8n retorna <code>200</code> mesmo se o banco estiver lento — ele não faz query real. Por isso o <code>curl</code> no webhook real (que toca Postgres) pega falhas que o healthcheck nativo deixa passar.</p>

<h2>Estratégias avançadas: rollback rápido, cache de layers e monorepo</h2>

<p>Rollback em 30 segundos: rode <code>gh run rerun &lt;run-id&gt;</code> da última execução verde ou faça <code>git tag rollback-$(date +%s) &amp;&amp; git push origin rollback-$(date +%s)</code> — o workflow dispara de novo com o compose antigo. Cache de layers Docker no GitHub Actions economiza 2-4 min por build; monorepo usa <code>paths:</code> para rodar deploy só quando <code>n8n/**</code> muda.</p>

<table>
  <thead>
    <tr>
      <th>Estratégia</th>
      <th>Comando / Config</th>
      <th>Tempo ganho</th>
      <th>Quando usar</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Rollback via rerun</td>
      <td><code>gh run rerun 123456789 --repo owner/repo</code></td>
      <td>~30s</td>
      <td>Último deploy verde há &lt; 7 dias (retention padrão)</td>
    </tr>
    <tr>
      <td>Rollback via tag</td>
      <td><code>git tag rollback-$(date +%s) main &amp;&amp; git push --tags</code></td>
      <td>~1 min</td>
      <td>Precisa de versão específica ou retention expirou</td>
    </tr>
    <tr>
      <td>Cache layers Docker</td>
      <td><code>actions/cache@v4</code> com key <code>docker-${{ hashFiles('docker-compose.staging.yml') }}</code></td>
      <td>2-4 min</td>
      <td>Build de imagem custom (não usado aqui, mas válido se migrar)</td>
    </tr>
    <tr>
      <td>Path filter monorepo</td>
      <td><code>paths: ['n8n/**', 'docker-compose.staging.yml', '.github/workflows/deploy-staging.yml']</code></td>
      <td>Evita runs inúteis</td>
      <td>Repo único com frontend, backend, infra</td>
    </tr>
  </tbody>
</table>

<p>Exemplo de <code>paths</code> no trigger:</p>
<pre><code>on:
  push:
    branches: [main, develop]
    paths:
      - 'n8n/**'
      - 'docker-compose.staging.yml'
      - '.github/workflows/deploy-staging.yml'
      - '.env.example'
</code></pre>

<p>Cache de layers (se você buildar imagem própria no futuro):</p>
<pre><code>- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3
- name: Cache Docker layers
  uses: actions/cache@v4
  with:
    path: /tmp/.buildx-cache
    key: ${{ runner.os }}-buildx-${{ github.sha }}
    restore-keys: |
      ${{ runner.os }}-buildx-
- name: Build and push
  uses: docker/build-push-action@v5
  with:
    cache-from: type=local,src=/tmp/.buildx-cache
    cache-to: type=local,dest=/tmp/.buildx-cache-new,mode=max
</code></pre>

<p>Manter pipeline próprio dá controle total, mas exige SRE time; comparado a SaaS gerenciado (ex.: Coolify, Portainer Cloud), a complexidade sobe 3-5x — veja <a href="/como-criar-um-saas-com-ia-sem-saber-programar">como criar um SaaS com IA sem saber programar</a> para avaliar se vale a pena internalizar ou comprar.</p>

<p><strong>Pulo do gato:</strong> o <code>actions/cache</code> no GitHub Actions tem limite de 10 GB por repo e evicção LRU após 7 dias sem uso. Para cache de layers Docker pesado (&gt;5 GB), use <code>docker/build-push-action</code> com <code>cache-to: type=registry,ref=ghcr.io/user/cache</code> — armazena no GHCR, não conta no limite do Actions e persiste entre forks privados.</p>

<h2>Perguntas frequentes sobre Como fazer deploy do n8n em um ambiente de staging com GitHub Actions</h2>
<h3>Preciso de um runner self-hosted no GitHub Actions para fazer deploy via SSH?</h3><p>Não. O runner hospedado pelo GitHub (ubuntu-latest) executa a action appleboy/ssh-action que abre conexão SSH direta para sua VPS; nenhum agente precisa rodar no servidor de staging.</p>
<h3>Como lidar com o banco de dados do n8n (SQLite/Postgres) durante o deploy de staging?</h3><p>Use Postgres em container separado com volume persistente (postgres_data); o docker compose up --remove-orphans mantém o volume intacto e o healthcheck do Postgres garante que o banco esteja pronto antes do n8n subir.</p>
<h3>É possível fazer rollback automático se o healthcheck falhar no staging?</h3><p>O pipeline não faz rollback automático, mas o container antigo continua rodando graças ao --remove-orphans; você dispara rollback manual com gh run rerun da última execução verde ou cria tag git para reativar versão anterior.</p>
<h3>Quais secrets do GitHub são obrigatórios para esse pipeline funcionar?</h3><p>SSH_HOST, SSH_USER, SSH_KEY, SSH_PORT, N8N_ENCRYPTION_KEY, DB_PASSWORD e GENERIC_TIMEZONE; DISCORD_WEBHOOK (ou similar) é opcional para notificações.</p>
<h3>Como testar o workflow localmente antes de commitar na branch principal?</h3><p>Use act (nektos/act) para simular o GitHub Actions localmente, ou crie branch de feature e abra PR — o workflow roda no staging isolado sem afetar main.</p>
<h3>Dá para usar o mesmo workflow para produção mudando apenas os targets?</h3><p>Sim: crie environment production com seus próprios secrets (SSH_HOST_PROD, etc.), duplique o job deploy referenciando environment: production e ajuste docker-compose.prod.yml com domínio e variáveis de produção.</p>
<h3>O que fazer se o container n8n não subir após o deploy no staging?</h3><p>Verifique logs com docker compose logs n8n; causas comuns: N8N_ENCRYPTION_KEY divergente, banco inacessível (healthcheck Postgres falhou) ou porta 5678 já em uso — o timeout 120s do workflow falha e alerta no Discord.</p>
<h3>Como gerenciar arquivos .env diferentes entre local, staging e produção?</h3><p>Mantenha .env.example versionado com placeholders; .env.staging e .env.production ficam apenas nos respectivos servidores (gitignore). O pipeline injeta valores reais via secrets no step Create .env.staging on runner.</p>

<h2>Seu pipeline de staging agora é à prova de falhas</h2>
<p>Você transformou um deploy manual e arriscado em um fluxo versionado, auditável e com zero-downtime real: healthcheck nativo do Docker segura o tráfego no container antigo até o novo provar que está saudável, secrets ficam fora do código e notificações avisam o time em segundos. O segredo não é ferramenta cara — é compor primitives (SSH, Docker Compose, GitHub Actions) com disciplina de SRE júnior.</p>
<ul>
<li>Arquitetura: GitHub Actions → SSH → VPS → Docker Compose (n8n + Postgres + Nginx)</li>
<li>Zero-downtime: docker compose up --remove-orphans + healthcheck /healthz</li>
<li>Segurança: usuário deploy não-root, chave ed25519, PasswordAuthentication no, secrets por environment</li>
<li>Observabilidade: smoke test em webhook real + alerta Discord/Slack com link direto para logs</li>
<li>Rollback: gh run rerun ou git tag em &lt;30s</li>
</ul>
<p>Pronto para levar esse mesmo rigor para produção ou automatizar outros serviços? Explore a categoria <a href="/categoria/automacao-devops">Automação &amp; DevOps</a> e veja pipelines para bancos, frontends e infra como código.</p>

<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"FAQPage","mainEntity":[{"@type":"Question","name":"Preciso de um runner self-hosted no GitHub Actions para fazer deploy via SSH?","acceptedAnswer":{"@type":"Answer","text":"Não. O runner hospedado pelo GitHub (ubuntu-latest) executa a action appleboy/ssh-action que abre conexão SSH direta para sua VPS; nenhum agente precisa rodar no servidor de staging."}},{"@type":"Question","name":"Como lidar com o banco de dados do n8n (SQLite/Postgres) durante o deploy de staging?","acceptedAnswer":{"@type":"Answer","text":"Use Postgres em container separado com volume persistente (postgres_data); o docker compose up --remove-orphans mantém o volume intacto e o healthcheck do Postgres garante que o banco esteja pronto antes do n8n subir."}},{"@type":"Question","name":"É possível fazer rollback automático se o healthcheck falhar no staging?","acceptedAnswer":{"@type":"Answer","text":"O pipeline não faz rollback automático, mas o container antigo continua rodando graças ao --remove-orphans; você dispara rollback manual com gh run rerun da última execução verde ou cria tag git para reativar versão anterior."}},{"@type":"Question","name":"Quais secrets do GitHub são obrigatórios para esse pipeline funcionar?","acceptedAnswer":{"@type":"Answer","text":"SSH_HOST, SSH_USER, SSH_KEY, SSH_PORT, N8N_ENCRYPTION_KEY, DB_PASSWORD e GENERIC_TIMEZONE; DISCORD_WEBHOOK (ou similar) é opcional para notificações."}},{"@type":"Question","name":"Como testar o workflow localmente antes de commitar na branch principal?","acceptedAnswer":{"@type":"Answer","text":"Use act (nektos/act) para simular o GitHub Actions localmente, ou crie branch de feature e abra PR — o workflow roda no staging isolado sem afetar main."}},{"@type":"Question","name":"Dá para usar o mesmo workflow para produção mudando apenas os targets?","acceptedAnswer":{"@type":"Answer","text":"Sim: crie environment production com seus próprios secrets (SSH_HOST_PROD, etc.), duplique o job deploy referenciando environment: production e ajuste docker-compose.prod.yml com domínio e variáveis de produção."}},{"@type":"Question","name":"O que fazer se o container n8n não subir após o deploy no staging?","acceptedAnswer":{"@type":"Answer","text":"Verifique logs com docker compose logs n8n; causas comuns: N8N_ENCRYPTION_KEY divergente, banco inacessível (healthcheck Postgres falhou) ou porta 5678 já em uso — o timeout 120s do workflow falha e alerta no Discord."}},{"@type":"Question","name":"Como gerenciar arquivos .env diferentes entre local, staging e produção?","acceptedAnswer":{"@type":"Answer","text":"Mantenha .env.example versionado com placeholders; .env.staging e .env.production ficam apenas nos respectivos servidores (gitignore). O pipeline injeta valores reais via secrets no step Create .env.staging on runner."}}]},{"@type":"Article","headline":"Deploy do n8n em Staging com GitHub Actions: Pipeline CI/CD Completo","description":"Pipeline CI/CD completo: deploy n8n staging via GitHub Actions, Docker Compose, secrets seguros, healthcheck zero-downtime e rollback rápido. Passo a passo direto.","author":{"@type":"Organization","name":"automacao.art.br"},"publisher":{"@type":"Organization","name":"automacao.art.br"},"inLanguage":"pt-BR"},{"@type":"HowTo","name":"Deploy do n8n em Staging com GitHub Actions","description":"Crie pipeline CI/CD automatizado que publica alterações do n8n em servidor de staging usando GitHub Actions, Docker Compose e healthcheck para zero-downtime.","step":[{"@type":"HowToStep","name":"Preparar VPS de staging","text":"Crie usuário deploy não-root, configure chave SSH ed25519, instale Docker/Docker Compose, estruture pastas /opt/n8n-staging e configure Nginx Proxy Manager com SSL para staging.seudominio.com."},{"@type":"HowToStep","name":"Estruturar repositório com Docker Compose","text":"Crie docker-compose.staging.yml com serviços n8n e postgres, healthchecks, volumes persistentes e networks. Mantenha .env.example versionado e .env.staging apenas no servidor."},{"@type":"HowToStep","name":"Configurar secrets no GitHub Actions","text":"Adicione SSH_HOST, SSH_USER, SSH_KEY, SSH_PORT, N8N_ENCRYPTION_KEY, DB_PASSWORD, GENERIC_TIMEZONE como Environment Secrets no ambiente staging. Opcional: DISCORD_WEBHOOK para notificações."},{"@type":"HowToStep","name":"Escrever workflow YAML de deploy","text":"Crie .github/workflows/deploy-staging.yml com jobs lint (hadolint) e deploy (appleboy/ssh-action + docker compose pull &amp;&amp; up --remove-orphans + aguarda healthcheck healthy)."},{"@type":"HowToStep","name":"Validar pós-deploy e notificar","text":"Adicione step de smoke test curl no webhook real, notifique Discord/Slack com link da run e configure alerta de falha com if: always()."}]}]}</script>