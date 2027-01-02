---
title: "Erros comuns ao conectar n8n com SQL (PostgreSQL/MySQL) e soluções"
description: "Corrija erros n8n + PostgreSQL/MySQL: ECONNREFUSED, SSL, timeout, pool, timezone e IP Cloud. Guia prático com fixes testados e docker-compose pronto."
cluster: "ferramentas"
formato: "erros comuns"
pubDate: 2027-01-02
image: "https://www.automacao.art.br/images/posts/erros-conexao-n8n-sql-postgresql-mysql.jpg"
imageAlt: "Configuração de credenciais PostgreSQL no n8n com SSL mode require"
draft: false
---

<p>Este guia aborda os <strong>erros comuns ao conectar n8n com bancos SQL (PostgreSQL, MySQL) e como resolvê-los</strong>: <strong>ECONNREFUSED</strong> (host/porta errados ou container isolado), <strong>SSL required</strong> (banco exige criptografia e node está em <code>disable</code>), <strong>Auth failed</strong> (senha/usuário incorretos ou <code>caching_sha2_password</code> no MySQL 8), <strong>Host Docker</strong> (usar <code>localhost</code> em vez de <code>host.docker.internal</code> ou rede compartilhada), <strong>Timeout</strong> (pool padrão 10 conexões estoura em workflows paralelos), <strong>Timezone</strong> (container em UTC, banco em America/Sao_Paulo quebra agendamentos), <strong>Pool exhaustion</strong> (não liberar conexões ociosas) e <strong>IP n8n Cloud</strong> (banco só aceita localhost, sem allowlist dos IPs fixos da n8n). Cada um tem fix direto na tabela abaixo.</p>

<p>Você roda n8n self-hosted no Docker ou na n8n Cloud e o workflow trava no node Postgres/MySQL com erro vermelho. A causa quase sempre é rede, SSL ou credencial — não o SQL em si. Este guia vai do erro na tela à correção no <code>docker-compose.yml</code> ou na UI de credenciais, com comandos testados no dia a dia.</p>

<h2>Erros comuns ao conectar n8n com bancos SQL (PostgreSQL, MySQL) e como resolvê-los</h2>

<table>
  <thead>
    <tr>
      <th>Erro</th>
      <th>Causa Provável</th>
      <th>Fix Rápido</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>ECONNREFUSED 127.0.0.1:5432</code></td>
      <td>n8n no container tenta <code>localhost</code> do próprio container, não do host</td>
      <td>Use <code>host.docker.internal</code> (Mac/Win) ou coloque ambos na mesma <code>network</code> Docker</td>
    </tr>
    <tr>
      <td><code>SSL connection required</code></td>
      <td>Banco gerenciado (RDS, Cloud SQL, Neon) exige SSL; node está em <code>disable</code></td>
      <td>Altere SSL Mode para <code>require</code> ou <code>verify-ca</code> na credencial</td>
    </tr>
    <tr>
      <td><code>Authentication failed</code></td>
      <td>Senha errada, usuário sem grant, ou MySQL 8 usa <code>caching_sha2_password</code></td>
      <td>Crie usuário com <code>mysql_native_password</code> ou atualize driver do node</td>
    </tr>
    <tr>
      <td><code>ENOTFOUND host.docker.internal</code></td>
      <td>Linux não resolve <code>host.docker.internal</code> por padrão</td>
      <td>Adicione <code>extra_hosts: - "host.docker.internal:host-gateway"</code> no compose</td>
    </tr>
    <tr>
      <td><code>ETIMEDOUT</code> / <code>Connection terminated</code></td>
      <td>Pool size 10 estourado, firewall bloqueia, ou <code>connectionTimeout</code> curto</td>
      <td>Aumente <code>poolSize</code> no node, libere conexões, abra porta 5432/3306 no SG</td>
    </tr>
    <tr>
      <td>Agendamento roda 3h antes/depois</td>
      <td>Container n8n em UTC, banco em <code>America/Sao_Paulo</code> (ou vice-versa)</td>
      <td>Defina <code>TZ=America/Sao_Paulo</code> no <code>environment</code> do container n8n</td>
    </tr>
    <tr>
      <td><code>too many connections</code></td>
      <td>Workflows paralelos abrem conexões e não fecham (idle timeout infinito)</td>
      <td>Configure <code>idleTimeout: 30000</code> e <code>connectionTimeout: 10000</code> no node</td>
    </tr>
    <tr>
      <td>n8n Cloud: <code>ECONNREFUSED</code> em IP público</td>
      <td>Banco só escuta localhost ou SG não libera IPs da n8n Cloud</td>
      <td>Adicione IPs fixos da n8n Cloud no allowlist (ver painel Cloud → Settings → IP Allowlist)</td>
    </tr>
  </tbody>
</table>

<p><strong>Curiosidade de quem usa:</strong> no Linux, <code>host.docker.internal</code> não existe nativamente — o truque <code>host-gateway</code> só funciona no Docker 20.04+. Em versões antigas, você precisa criar a rede <code>bridge</code> manual e usar o IP do gateway (geralmente 172.17.0.1).</p>

<blockquote>
  <p>Quer documentar o fix? Use IA para gerar o runbook — <a href="https://automacao.art.br/ferramentas/ia-para-transcrever-audio-em-texto-gratis/" target="_blank" rel="noopener noreferrer">ia para transcrever áudio em texto grátis</a> transforma sua explicação verbal em markdown pronto pro Notion.</p>
</blockquote>

<h2>Rede e hospedagem: o inimigo invisível (Docker, localhost, Cloud)</h2>

<p>O erro <code>ECONNREFUSED</code> quase sempre é rede, não credencial. No Docker, <code>localhost</code> dentro do container n8n aponta para o próprio container — o Postgres está em outro container ou no host. Três soluções reais: (1) mesma rede Docker (<code>networks: - minha-rede</code> nos dois services), (2) <code>network_mode: host</code> no n8n (perde isolamento, ganha acesso direto ao host), (3) <code>extra_hosts: - "host.docker.internal:host-gateway"</code> no compose para resolver o host da máquina.</p>

<p>Na n8n Cloud, seu banco precisa de IP público ou VPN. A n8n Cloud usa IPs fixos de saída (ex.: <code>34.198.0.0/16</code>, <code>52.20.0.0/16</code> — confira no painel Cloud → Settings → IP Allowlist). Adicione esses CIDRs no Security Group do RDS, no firewall do VPS ou no <code>pg_hba.conf</code> do Postgres self-hosted. Sem isso, o handshake TCP nem chega no banco.</p>

<ul>
  <li>Checklist de conectividade (rode no host ou no container n8n com <code>docker exec -it n8n sh</code>):</li>
  <li><code>nc -zv host.docker.internal 5432</code> — deve retornar <code>succeeded!</code></li>
  <li><code>telnet host.docker.internal 5432</code> — conexão abre, digite <code>Ctrl+]</code> depois <code>quit</code></li>
  <li><code>psql "postgresql://user:pass@host.docker.internal:5432/db?sslmode=require"</code> — valida SSL + auth de uma vez</li>
  <li>Se <code>nc</code> falha: firewall do host (ufw/iptables), SG da nuvem, ou Postgres escutando só <code>127.0.0.1</code> (altere <code>listen_addresses = '*'</code> no <code>postgresql.conf</code>)</li>
</ul>

<p><strong>Curiosidade de quem usa:</strong> o health check <code>/healthz</code> do n8n responde 200 mesmo se o banco de dados do n8n (onde ficam workflows/credenciais) estiver fora — ele só checa se o processo Node sobe. Para validar a conexão real do workflow, use o node Postgres com <code>SELECT 1</code>.</p>

<p>Referência oficial de variáveis de ambiente para banco: <a href="https://docs.n8n.io/hosting/configuration/database/" target="_blank" rel="noopener noreferrer">documentação n8n database configuration</a>.</p>

<h2>Credenciais, SSL e modos de autenticação que travam a conexão</h2>

<p>O campo <strong>SSL Mode</strong> na credencial do n8n aceita cinco valores: <code>disable</code> (sem criptografia, só para dev local), <code>prefer</code> (tenta SSL, cai para plain se falhar — perigoso), <code>require</code> (exige SSL, não valida CA — padrão para RDS/Cloud SQL), <code>verify-ca</code> (valida certificado contra CA raiz) e <code>verify-full</code> (valida CA + hostname no cert). Para bancos gerenciados (Neon, Supabase, RDS, PlanetScale), use <code>require</code> ou <code>verify-ca</code> com o bundle CA do provedor.</p>

<p>MySQL 8+ usa <code>caching_sha2_password</code> por padrão; o driver <code>mysql2</code> do n8n suporta, mas versões antigas do node MySQL no n8n (<code>@n8n/n8n-nodes-base.mysql</code> antes da v1.19) falham com <code>ER_NOT_SUPPORTED_AUTH_MODE</code>. Fix: crie o usuário com <code>IDENTIFIED WITH mysql_native_password BY 'senha'</code> ou atualize o n8n para versão ≥ 1.19. No Postgres, <code>scram-sha-256</code> é padrão desde a v14 — o driver <code>pg</code> do n8n já lida nativamente.</p>

<p>Variáveis de ambiente que o n8n lê no startup (úteis para CI/CD ou docker-compose):</p>

<table>
  <thead>
    <tr>
      <th>Variável</th>
      <th>Banco</th>
      <th>Exemplo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>DB_POSTGRESDB_HOST</code></td>
      <td>PostgreSQL</td>
      <td><code>host.docker.internal</code></td>
    </tr>
    <tr>
      <td><code>DB_POSTGRESDB_PORT</code></td>
      <td>PostgreSQL</td>
      <td><code>5432</code></td>
    </tr>
    <tr>
      <td><code>DB_POSTGRESDB_DATABASE</code></td>
      <td>PostgreSQL</td>
      <td><code>n8n</code></td>
    </tr>
    <tr>
      <td><code>DB_POSTGRESDB_USER</code></td>
      <td>PostgreSQL</td>
      <td><code>n8n</code></td>
    </tr>
    <tr>
      <td><code>DB_POSTGRESDB_PASSWORD</code></td>
      <td>PostgreSQL</td>
      <td><code>senha_forte_123</code></td>
    </tr>
    <tr>
      <td><code>DB_MYSQLDB_HOST</code></td>
      <td>MySQL</td>
      <td><code>host.docker.internal</code></td>
    </tr>
    <tr>
      <td><code>DB_MYSQLDB_PORT</code></td>
      <td>MySQL</td>
      <td><code>3306</code></td>
    </tr>
    <tr>
      <td><code>DB_MYSQLDB_DATABASE</code></td>
      <td>MySQL</td>
      <td><code>n8n</code></td>
    </tr>
    <tr>
      <td><code>DB_MYSQLDB_USER</code></td>
      <td>MySQL</td>
      <td><code>n8n</code></td>
    </tr>
    <tr>
      <td><code>DB_MYSQLDB_PASSWORD</code></td>
      <td>MySQL</td>
      <td><code>senha_forte_123</code></td>
    </tr>
  </tbody>
</table>

<p><strong>Curiosidade de quem usa:</strong> se você define <code>DB_POSTGRESDB_SSL_MODE=require</code> no <code>.env</code>, o n8n ignora o campo SSL Mode da UI de credenciais — a variável vence. Isso é ótimo para padronizar staging/prod, mas confunde quando você muda na UI e não vê efeito. Sempre cheque <code>docker exec n8n env | grep DB_</code> antes de xingar o driver.</p>

<h2>Timeouts, pool de conexões e fuso horário: erros que aparecem depois que "funciona"</h2>

<p>O workflow roda uma vez e você acha que está tudo certo — até rodar em paralelo ou agendar para madrugada. O pool padrão do node Postgres/MySQL no n8n é 10 conexões; workflows simultâneos estouram esse limite e travam com <code>ETIMEDOUT</code> ou <code>Connection terminated unexpectedly</code>. Configure <code>poolSize: 20</code>, <code>connectionTimeout: 10000</code> e <code>idleTimeout: 30000</code> direto nas opções do node ou via variável <code>DB_POSTGRESDB_POOL_SIZE=20</code> no compose.</p>

<p>O fuso horário é o segundo assassino silencioso. O container n8n sobe em UTC por padrão; se o banco ou o agendamento do workflow usa <code>America/Sao_Paulo</code>, seus <code>cron</code> rodam 3 horas adiantados/atrasados (4 no horário de verão). Defina <code>TZ=America/Sao_Paulo</code> no <code>environment</code> do container n8n <strong>e</strong> no service do Postgres/MySQL para alinhar <code>NOW()</code>, <code>CURRENT_TIMESTAMP</code> e triggers de agendamento.</p>

<table>
  <thead>
    <tr>
      <th>Parâmetro</th>
      <th>Valor Recomendado</th>
      <th>Onde Definir</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>poolSize</code></td>
      <td>20–50 (conforme concorrência)</td>
      <td>Node UI → Options ou <code>DB_POSTGRESDB_POOL_SIZE</code></td>
    </tr>
    <tr>
      <td><code>connectionTimeout</code></td>
      <td>10000 ms</td>
      <td>Node UI → Options</td>
    </tr>
    <tr>
      <td><code>idleTimeout</code></td>
      <td>30000 ms</td>
      <td>Node UI → Options</td>
    </tr>
    <tr>
      <td><code>TZ</code></td>
      <td><code>America/Sao_Paulo</code></td>
      <td><code>environment:</code> no docker-compose (n8n + banco)</td>
    </tr>
  </tbody>
</table>

<p>Exemplo de <code>docker-compose.yml</code> com pool e timezone alinhados:</p>

<pre><code>services:
  n8n:
    image: n8nio/n8n:latest
    environment:
      - TZ=America/Sao_Paulo
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8n
      - DB_POSTGRESDB_PASSWORD=senha_forte_123
      - DB_POSTGRESDB_POOL_SIZE=20
    networks:
      - minha-rede
    depends_on:
      - postgres

  postgres:
    image: postgres:16
    environment:
      - TZ=America/Sao_Paulo
      - POSTGRES_DB=n8n
      - POSTGRES_USER=n8n
      - POSTGRES_PASSWORD=senha_forte_123
    networks:
      - minha-rede
    volumes:
      - pgdata:/var/lib/postgresql/data

networks:
  minha-rede:

volumes:
  pgdata:
</code></pre>

<p><strong>Curiosidade de quem usa:</strong> o <code>idleTimeout</code> do node n8n fecha conexões ociosas <strong>após</strong> o tempo definido, mas o Postgres tem <code>idle_in_transaction_session_timeout</code> (padrão 0 = infinito). Se seu workflow abre transação e trava antes do <code>COMMIT</code>, a conexão fica presa no banco mesmo o node achando que liberou. Configure <code>idle_in_transaction_session_timeout = 30000</code> no <code>postgresql.conf</code> para espelhar o node.</p>

<h2>Como depurar sem chutar: logs, queries de teste e health check</h2>

<p>Não adivinhe — isole a variável. A depuração sistemática leva 5 minutos e evita horas de "já tentei tudo". Siga esta ordem exata: (1) logs do container n8n, (2) query canônica no node, (3) endpoint de health, (4) cliente externo da mesma rede. Se um passo passa, o problema está no seguinte.</p>

<ol>
  <li><strong>Logs do container:</strong> <code>docker logs -f n8n --tail 100</code> — procure <code>ECONNREFUSED</code>, <code>SSL</code>, <code>password authentication failed</code> ou <code>pool exhausted</code> no stderr. Resultado esperado: erro exato na tela, não "falhou".</li>
  <li><strong>Query de teste no node:</strong> arraste um node Postgres/MySQL, operação <code>Execute Query</code>, cole <code>SELECT 1 AS ok, NOW() AS server_time, version()</code>. Execute. Resultado esperado: retorna 1 linha com <code>ok=1</code>, horário do banco e versão — valida rede, SSL, auth e fuso de uma vez.</li>
  <li><strong>Health check n8n:</strong> <code>curl -s http://localhost:5678/healthz</code> — deve retornar <code>ok</code>. Atenção: esse endpoint <strong>não</strong> valida conexão do workflow com seu banco de dados externo, só o processo Node e o banco interno do n8n (workflows/credenciais).</li>
  <li><strong>Cliente externo na mesma rede:</strong> rode <code>docker run --rm --network minha-rede postgres:16 psql "postgresql://user:pass@postgres:5432/db?sslmode=require"</code> ou use DBeaver/TablePlus apontando para <code>host.docker.internal:5432</code> (Mac/Win) ou IP do gateway Docker (Linux). Resultado esperado: conecta e roda <code>SELECT 1</code>. Se falha aqui, o problema é rede/firewall/SG — não o n8n.</li>
</ol>

<p>Dica de documentação: <a href="https://automacao.art.br/ferramentas/melhores-ias-para-gerar-imagem-gratis/" target="_blank" rel="noopener noreferrer">gere diagramas de arquitetura da sua stack para documentar</a> — um diagrama simples (n8n → network → Postgres → SG) resolve discussões de "onde está o firewall" em segundos.</p>

<p><strong>Curiosidade de quem usa:</strong> o log <code>docker logs n8n</code> mostra <code>POST /webhook/xyz 200 45ms</code> mas <strong>não</strong> loga queries SQL executadas pelos nodes. Para ver o SQL real, ative <code>DEBUG=n8n:*</code> no <code>environment</code> do compose (cuidado: loga credenciais em texto plano) ou use <code>log_statement = 'all'</code> temporário no <code>postgresql.conf</code> do banco alvo.</p>

<h2>Boas práticas para evitar regressão: IaC, secrets e CI/CD</h2>

<p>O que funciona no seu laptop quebra no staging porque a credencial estava "salva no workflow" em vez do Credential Store do n8n, ou o <code>.env</code> tinha senha hardcoded. Armazene <strong>todas</strong> as credenciais no n8n (Credentials → New → PostgreSQL/MySQL) e referencie pelo nome no node — nunca cole host/user/password no JSON do workflow. Versione <code>docker-compose.yml</code> e <code>.env.example</code> (sem valores reais) no Git; o <code>.env</code> real fica no gerenciador de secrets do CI/CD (GitHub Secrets, GitLab CI Variables, AWS Parameter Store).</p>

<p>Pipeline mínimo no GitHub Actions para testar conexão em staging a cada PR:</p>

<pre><code>name: Test DB Connection
on: [pull_request]
jobs:
  db-check:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: n8n_test
          POSTGRES_USER: n8n
          POSTGRES_PASSWORD: test123
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U n8n"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - name: Test connection
        run: |
          docker run --rm --network host \
            postgres:16 pg_isready -h localhost -p 5432 -U n8n
      - name: Run migration (se usa)
        run: docker run --rm --network host -v $(pwd)/migrations:/migrations ...
</code></pre>

<p>Para apresentar a arquitetura ao cliente ou gestor: <a href="https://automacao.art.br/ferramentas/ia-para-criar-apresentacoes-prontas/" target="_blank" rel="noopener noreferrer">ia para criar apresentações prontas</a> transforma seu diagrama + decisão de SSL/pool/TZ em slides profissionais em minutos — evita "me explica de novo por que precisamos de VPC".</p>

<table>
  <thead>
    <tr>
      <th>Prática</th>
      <th>Onde Aplicar</th>
      <th>Ferramenta Sugerida</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Credential Store n8n</td>
      <td>Todas credenciais DB/API</td>
      <td>UI n8n → Credentials</td>
    </tr>
    <tr>
      <td>.env.example versionado</td>
      <td>Repo Git (sem secrets)</td>
      <td>GitHub/GitLab</td>
    </tr>
    <tr>
      <td>Secrets no CI/CD</td>
      <td>Pipeline staging/prod</td>
      <td>GitHub Secrets, AWS SSM, Vault</td>
    </tr>
    <tr>
      <td>Teste de conexão no PR</td>
      <td>GitHub Actions / GitLab CI</td>
      <td>pg_isready, mysqladmin ping</td>
    </tr>
    <tr>
      <td>Diagrama de rede versionado</td>
      <td>Docs/Arquitetura</td>
      <td>Mermaid, Excalidraw, IA imagem</td>
    </tr>
  </tbody>
</table>

<p><strong>Curiosidade de quem usa:</strong> o n8n criptografa credenciais no banco interno usando <code>N8N_ENCRYPTION_KEY</code> (gere com <code>openssl rand -hex 32</code>). Se você perde essa key <strong>todas</strong> credenciais salvam no n8n viram lixo irrecuperável — versione a key no gerenciador de secrets da organização, nunca no repo. Em disaster recovery, restauro do dump do Postgres do n8n <strong>só funciona</strong> se a <code>N8N_ENCRYPTION_KEY</code> for a mesma do backup.</p>

<h2>Perguntas frequentes sobre Erros comuns ao conectar n8n com bancos SQL (PostgreSQL, MySQL) e como resolvê-los</h2>
<h3>Por que o n8n não conecta no PostgreSQL local via Docker?</h3><p>O container n8n usa <code>localhost</code> para se referir a si mesmo, não ao host da máquina. Use <code>host.docker.internal</code> (Mac/Windows) ou coloque ambos os containers na mesma rede Docker (<code>networks:</code> no compose) para que o n8n alcance o Postgres pelo nome do serviço.</p><h3>Como resolver erro SSL connection required no MySQL do n8n?</h3><p>Bancos gerenciados (RDS, Cloud SQL, PlanetScale) exigem TLS. Na credencial MySQL do n8n, altere o campo <strong>SSL Mode</strong> de <code>disable</code> para <code>require</code> ou <code>verify-ca</code> e, se necessário, faça upload do bundle CA do provedor.</p><h3>O que significa ECONNREFUSED 127.0.0.1:5432 no n8n?</h3><p>Significa que o n8n tentou abrir TCP na porta 5432 do próprio container (<code>127.0.0.1</code>) e nada estava escutando. Corrija o host da credencial para o IP do host Docker (<code>host.docker.internal</code> ou <code>host-gateway</code>) ou use o nome do serviço Postgres na rede compartilhada.</p><h3>Como configurar credenciais de banco de dados no n8n corretamente?</h3><p>Crie a credencial em <strong>Credentials → New → PostgreSQL/MySQL</strong>, preencha host, porta, database, user, password e defina o <strong>SSL Mode</strong> conforme o provedor (geralmente <code>require</code>). Nunca cole segredos direto no workflow; referencie a credencial pelo nome no node.</p><h3>n8n Cloud consegue acessar meu banco local ou só IP público?</h3><p>Só IP público ou VPN. A n8n Cloud sai por IPs fixos (ex.: <code>34.198.0.0/16</code>, <code>52.20.0.0/16</code> — veja em Cloud → Settings → IP Allowlist). Adicione esses CIDRs no Security Group do RDS, firewall do VPS ou <code>pg_hba.conf</code> do Postgres self-hosted.</p><h3>Como aumentar o timeout de conexão do node Postgres no n8n?</h3><p>No node Postgres, abra <strong>Options</strong> e defina <code>connectionTimeout: 10000</code> (ms) e <code>idleTimeout: 30000</code>. Para pool, use <code>poolSize: 20</code> ou mais. Também pode setar via variável <code>DB_POSTGRESDB_POOL_SIZE=20</code> no <code>docker-compose.yml</code>.</p><h3>Erro 'database does not exist' no n8n: o que verificar?</h3><p>Confira se o <code>DB_POSTGRESDB_DATABASE</code> (ou campo Database na credencial) existe exatamente com esse nome no servidor (case-sensitive no Postgres). Verifique se o usuário tem <code>CONNECT</code> privilege e se o <code>search_path</code> inclui o schema alvo.</p><h3>Precisa de SSL mode 'require' ou 'verify-ca' no n8n?</h3><p>Para bancos gerenciados (Neon, Supabase, RDS, Cloud SQL), <code>require</code> costuma bastar — criptografa sem validar CA. Use <code>verify-ca</code> se o provedor exige validação do certificado contra a CA raiz (fornece bundle .pem). Evite <code>disable</code> em produção e <code>prefer</code> (downgrade silencioso).</p>

<h2>Conexão estável: o alicerce de toda automação confiável</h2><p>Erros de rede, SSL e pool não são "bugs do n8n" — são decisões de infraestrutura que aparecem no log do workflow. Padronize host, TLS, timezone e limites de conexão no <code>docker-compose.yml</code> e nas credenciais da UI; versionie tudo e teste no CI antes de subir para produção. Quando o handshake TCP fecha sem erro, o resto (SQL, transformações, webhooks) flui.</p><ul><li><strong>Host Docker:</strong> rede compartilhada ou <code>host.docker.internal:host-gateway</code> no compose.</li><li><strong>SSL:</strong> <code>require</code> ou <code>verify-ca</code> para bancos gerenciados; <code>disable</code> só em dev local.</li><li><strong>Pool & Timeouts:</strong> <code>poolSize 20+</code>, <code>connectionTimeout 10s</code>, <code>idleTimeout 30s</code> no node e <code>idle_in_transaction_session_timeout</code> no Postgres.</li><li><strong>Timezone:</strong> <code>TZ=America/Sao_Paulo</code> no container n8n <em>e</em> no banco.</li><li><strong>n8n Cloud:</strong> allowlist dos IPs fixos no SG/firewall do banco.</li><li><strong>Secrets:</strong> só no Credential Store do n8n + gerenciador de secrets do CI/CD; <code>N8N_ENCRYPTION_KEY</code> versionada fora do repo.</li></ul><p>Quer levar suas automações para o próximo nível? Explore a categoria <a href="/categoria/automacoes/" target="_blank" rel="noopener noreferrer">Automações</a> e veja padrões prontos de workflows resilientes, observabilidade e deploy contínuo.</p>

<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"Article","@id":"https://automacao.art.br/erros-comuns-ao-conectar-n8n-com-bancos-sql-postgresql-mysql-e-como-resolve-los/","headline":"Erros comuns ao conectar n8n com bancos SQL (PostgreSQL, MySQL) e como resolvê-los","description":"Erros comuns ao conectar n8n com bancos SQL (PostgreSQL, MySQL) e como resolvê-los: SSL, timeout, ECONNREFUSED, pool, timezone. Guia prático c/ docker-compose.","inLanguage":"pt-BR","author":{"@type":"Organization","name":"automacao.art.br"},"publisher":{"@type":"Organization","name":"automacao.art.br"},"mainEntityOfPage":{"@type":"WebPage","@id":"https://automacao.art.br/erros-comuns-ao-conectar-n8n-com-bancos-sql-postgresql-mysql-e-como-resolve-los/"}},{"@type":"FAQPage","mainEntity":[{"@type":"Question","name":"Por que o n8n não conecta no PostgreSQL local via Docker?","acceptedAnswer":{"@type":"Answer","text":"O container n8n usa localhost para se referir a si mesmo, não ao host da máquina. Use host.docker.internal (Mac/Windows) ou coloque ambos os containers na mesma rede Docker (networks: no compose) para que o n8n alcance o Postgres pelo nome do serviço."}},{"@type":"Question","name":"Como resolver erro SSL connection required no MySQL do n8n?","acceptedAnswer":{"@type":"Answer","text":"Bancos gerenciados (RDS, Cloud SQL, PlanetScale) exigem TLS. Na credencial MySQL do n8n, altere o campo SSL Mode de disable para require ou verify-ca e, se necessário, faça upload do bundle CA do provedor."}},{"@type":"Question","name":"O que significa ECONNREFUSED 127.0.0.1:5432 no n8n?","acceptedAnswer":{"@type":"Answer","text":"Significa que o n8n tentou abrir TCP na porta 5432 do próprio container (127.0.0.1) e nada estava escutando. Corrija o host da credencial para o IP do host Docker (host.docker.internal ou host-gateway) ou use o nome do serviço Postgres na rede compartilhada."}},{"@type":"Question","name":"Como configurar credenciais de banco de dados no n8n corretamente?","acceptedAnswer":{"@type":"Answer","text":"Crie a credencial em Credentials → New → PostgreSQL/MySQL, preencha host, porta, database, user, password e defina o SSL Mode conforme o provedor (geralmente require). Nunca cole segredos direto no workflow; referencie a credencial pelo nome no node."}},{"@type":"Question","name":"n8n Cloud consegue acessar meu banco local ou só IP público?","acceptedAnswer":{"@type":"Answer","text":"Só IP público ou VPN. A n8n Cloud sai por IPs fixos (ex.: 34.198.0.0/16, 52.20.0.0/16 — veja em Cloud → Settings → IP Allowlist). Adicione esses CIDRs no Security Group do RDS, firewall do VPS ou pg_hba.conf do Postgres self-hosted."}},{"@type":"Question","name":"Como aumentar o timeout de conexão do node Postgres no n8n?","acceptedAnswer":{"@type":"Answer","text":"No node Postgres, abra Options e defina connectionTimeout: 10000 (ms) e idleTimeout: 30000. Para pool, use poolSize: 20 ou mais. Também pode setar via variável DB_POSTGRESDB_POOL_SIZE=20 no docker-compose.yml."}},{"@type":"Question","name":"Erro 'database does not exist' no n8n: o que verificar?","acceptedAnswer":{"@type":"Answer","text":"Confira se o DB_POSTGRESDB_DATABASE (ou campo Database na credencial) existe exatamente com esse nome no servidor (case-sensitive no Postgres). Verifique se o usuário tem CONNECT privilege e se o search_path inclui o schema alvo."}},{"@type":"Question","name":"Precisa de SSL mode 'require' ou 'verify-ca' no n8n?","acceptedAnswer":{"@type":"Answer","text":"Para bancos gerenciados (Neon, Supabase, RDS, Cloud SQL), require costuma bastar — criptografa sem validar CA. Use verify-ca se o provedor exige validação do certificado contra a CA raiz (fornece bundle .pem). Evite disable em produção e prefer (downgrade silencioso)."}}]}]}</script>