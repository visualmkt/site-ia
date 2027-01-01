---
title: "Quanto Custa Rodar o n8n na Nuvem com Docker? Preços 2024"
description: "Custo real do n8n self-hosted com Docker: VPS, hidden costs, provedores BR, arquitetura produção e calculadora. Compare e decida entre self-hosted ou n8n Cloud."
cluster: "n8n"
formato: "quanto custa"
pubDate: 2027-01-01
image: "https://www.automacao.art.br/images/posts/quanto-custa-rodar-n8n-nuvem-docker.jpg"
imageAlt: "Comparativo preços VPS n8n Docker 2024 AWS DigitalOcean Hetzner Vultr Contabo"
draft: false
---

<h2>Quanto Custa Rodar o n8n na Nuvem com Docker? Guia de Preços 2024</h2>
  <p>Rodar o n8n na nuvem com Docker custa entre R$ 25 e R$ 180 por mês na maioria dos provedores, dependendo de RAM, vCPU e tráfego. Uma VPS de 2 vCPU / 4 GB RAM / 80 GB SSD — o mínimo confortável para produção — sai por volta de R$ 55–75 em Vultr, DigitalOcean ou AWS Lightsail (São Paulo). Hetzner e Contabo entregam o mesmo hardware por R$ 30–45, mas exigem pagamento em dólar/euro e têm latência maior do Brasil.</p>

  <p>O segredo que a maioria ignora: o custo da VPS é só 60% da conta. Domínio (R$ 40/ano), backup externo (R$ 10–30/mês no Wasabi/S3), tempo de manutenção (2–4h/mês) e IP fixo (grátis na Lightsail, cobrado à parte na DigitalOcean) somam R$ 80–150 extras. Se você valoriza sua hora técnica em R$ 100, o self-hosted passa de R$ 200/mês rápido — aí o n8n Cloud (US$ 20–50) começa a fazer sentido.</p>

  <h2>Quanto custa rodar o n8n na nuvem com Docker? Resposta direta por provedor</h2>

  <table>
    <thead>
      <tr>
        <th>Provedor</th>
        <th>vCPU</th>
        <th>RAM</th>
        <th>SSD</th>
        <th>Transferência</th>
        <th>Preço USD</th>
        <th>Preço BRL*</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>AWS Lightsail</td>
        <td>2</td>
        <td>4 GB</td>
        <td>80 GB</td>
        <td>4 TB</td>
        <td>US$ 20</td>
        <td>R$ 105</td>
      </tr>
      <tr>
        <td>DigitalOcean (São Paulo)</td>
        <td>2</td>
        <td>4 GB</td>
        <td>80 GB</td>
        <td>4 TB</td>
        <td>US$ 24</td>
        <td>R$ 126</td>
      </tr>
      <tr>
        <td>Vultr (São Paulo)</td>
        <td>2</td>
        <td>4 GB</td>
        <td>80 GB</td>
        <td>3 TB</td>
        <td>US$ 18</td>
        <td>R$ 95</td>
      </tr>
      <tr>
        <td>Hetzner CX42</td>
        <td>4</td>
        <td>8 GB</td>
        <td>160 GB</td>
        <td>20 TB</td>
        <td>€ 16,40</td>
        <td>R$ 90</td>
      </tr>
      <tr>
        <td>Contabo VPS M</td>
        <td>4</td>
        <td>8 GB</td>
        <td>200 GB</td>
        <td>32 TB</td>
        <td>€ 8,99</td>
        <td>R$ 49</td>
      </tr>
    </tbody>
  </table>

  <p>*Cotação aproximada: US$ 1 = R$ 5,25 | € 1 = R$ 5,50 (set/2024). Preços sem impostos — adicione IOF (5,38%) no cartão internacional ou use provedor com faturamento em BRL.</p>

  <p>Specs mínimas reais para produção: 2 vCPU, 4 GB RAM, 80 GB SSD. Com 1 vCPU / 2 GB RAM (Lightsail US$ 10, Vultr US$ 10) o n8n sobe, mas qualquer workflow com loop ou processamento de arquivo derruba o container. Curiosidade de quem opera: o n8n em SQLite trava em concorrência acima de 5 execuções simultâneas — PostgreSQL resolve, mas consome +512 MB RAM só dele.</p>

  <p>Veja o passo a passo completo em <a href="https://automacao.art.br/n8n/instalar-n8n-na-vps-com-docker/">como instalar n8n na VPS com Docker</a>. Consulte a tabela oficial de preços da <a href="https://aws.amazon.com/pt/lightsail/pricing/" target="_blank" rel="noopener noreferrer">AWS Lightsail</a> para valores atualizados.</p>

  <h2>O que define o custo real: specs, tráfego e add-ons</h2>

  <p>vCPU define quantos workflows rodam em paralelo sem travar. 2 vCPU aguenta 10–15 execuções simultâneas leves; 4 vCPU dobra a capacidade. RAM é o gargalo: n8n + PostgreSQL + Redis + Nginx Proxy Manager consomem 1,8–2,2 GB em idle. Com 4 GB você tem folga para picos; com 2 GB entra em swap e a latência dispara.</p>

  <p>Disco SSD de 80 GB dura anos só com logs e banco. O perigo é backup local: um dump diário de 500 MB enche 20 GB em 40 dias. Transferência mensal de 3–4 TB cobre 99% dos casos — webhooks recebendo 10k requisições/dia de 50 KB cada gastam ~15 GB/mês. IP fixo custa US$ 3,60/mês na DigitalOcean (grátis na Lightsail e Vultr).</p>

  <p>SQLite vem no container e não custa nada, mas falha em concorrência e corrompe em reinicialização forçada. PostgreSQL adiciona ~512 MB RAM e exige volume persistente, mas suporta 100+ execuções paralelas e permite backup point-in-time. Redis (opcional) entra quando você usa fila de execuções (<code>EXECUTIONS_MODE=queue</code>) — mais 100–200 MB RAM, evita perda de jobs se o worker cai.</p>

  <p>Curiosidade de produção: ative <code>N8N_PAYLOAD_SIZE_MAX=100</code> (MB) no .env se recebe arquivos grandes; o padrão 16 MB corta uploads silenciosamente. Leia a comparação completa em <a href="https://automacao.art.br/n8n/n8n-self-hosted-vs-cloud/">n8n self-hosted vs cloud: preços e diferenças</a>.</p>

  <h2>Cenários de uso e estimativa mensal em reais</h2>

  <table>
    <thead>
      <tr>
        <th>Item</th>
        <th>Hobby / Estudos</th>
        <th>Pequeno Negócio</th>
        <th>Agência / Scale</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Perfil</td>
        <td>Até 5 workflows, &lt;50 execs/dia</td>
        <td>10–50 workflows, 500–5k execs/dia</td>
        <td>100+ workflows, 10k+ execs/dia, multi-tenant</td>
      </tr>
      <tr>
        <td>VPS recomendada</td>
        <td>1 vCPU / 2 GB / 40 GB (Lightsail US$ 10)</td>
        <td>2 vCPU / 4 GB / 80 GB (Vultr US$ 18)</td>
        <td>4 vCPU / 8 GB / 160 GB (Hetzner € 16,40) ou 2x VPS</td>
      </tr>
      <tr>
        <td>Custo VPS/mês (BRL)</td>
        <td>R$ 55</td>
        <td>R$ 95</td>
        <td>R$ 90 (Hetzner) a R$ 190 (2x Vultr)</td>
      </tr>
      <tr>
        <td>Domínio (.com.br)</td>
        <td>R$ 3,30</td>
        <td>R$ 3,30</td>
        <td>R$ 3,30</td>
      </tr>
      <tr>
        <td>Backup externo (Wasabi 1 TB)</td>
        <td>R$ 0 (manual local)</td>
        <td>R$ 35</td>
        <td>R$ 70</td>
      </tr>
      <tr>
        <td>Monitoramento (Uptime Kuma self-hosted)</td>
        <td>R$ 0</td>
        <td>R$ 0</td>
        <td>R$ 0</td>
      </tr>
      <tr>
        <td>Tempo técnico (2h/mês × R$ 100/h)</td>
        <td>R$ 200</td>
        <td>R$ 200</td>
        <td>R$ 400 (4h/mês)</td>
      </tr>
      <tr>
        <td><strong>Total estimado/mês</strong></td>
        <td><strong>R$ 258</strong></td>
        <td><strong>R$ 333</strong></td>
        <td><strong>R$ 563–763</strong></td>
      </tr>
    </tbody>
  </table>

  <p>No hobby, o tempo técnico domina a conta — por isso muitos migram para n8n Cloud (US$ 20 = R$ 105) e economizam 60%. No pequeno negócio, self-hosted ainda vence se você ou sua equipe já gerencia servidores. Na agência, o custo de engenharia passa de R$ 1.000/mês fácil; Kubernetes ou n8n Cloud Enterprise viram opção racional.</p>

  <p>Dá para rodar "de graça" no free tier da Oracle Cloud (4 ARM vCPU / 24 GB RAM) ou no trial de 12 meses da AWS Lightsail — veja <a href="https://automacao.art.br/n8n/instalar-n8n-de-graca/">como instalar o n8n de graça</a>. Curiosidade: a Oracle ARM roda n8n via emulação x86 (qemu) no container padrão; use imagem <code>n8nio/n8n:latest-alpine</code> nativa ARM e ganha 30% performance.</p>

  <h2>Provedores recomendados no Brasil: latência, suporte e moeda</h2>

  <table>
    <thead>
      <tr>
        <th>Provedor</th>
        <th>Latência BR (ms)</th>
        <th>Pagamento</th>
        <th>Suporte PT</th>
        <th>Prós</th>
        <th>Contras</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Vultr (São Paulo)</td>
        <td>5–15</td>
        <td>Cartão internacional (USD)</td>
        <td>Não</td>
        <td>IP fixo grátis, rede 10 Gbps, deploy rápido</td>
        <td>IOF no cartão, sem faturamento BRL</td>
      </tr>
      <tr>
        <td>DigitalOcean (São Paulo)</td>
        <td>5–15</td>
        <td>Cartão internacional (USD)</td>
        <td>Não</td>
        <td>Painel excelente, marketplace apps, docs ótimas</td>
        <td>IP fixo cobrado à parte, mais caro que Vultr</td>
      </tr>
      <tr>
        <td>AWS Lightsail (São Paulo)</td>
        <td>5–15</td>
        <td>Boleto/PIX via AWS Brasil (BRL)</td>
        <td>Sim (AWS Support)</td>
        <td>Fatura em reais, IP fixo grátis, integração ecossistema AWS</td>
        <td>Rede limitada a 4 TB, painel mais simples</td>
      </tr>
      <tr>
        <td>Hetzner (Nuremberg/Falkenstein)</td>
        <td>180–220</td>
        <td>Cartão internacional (EUR) / PayPal</td>
        <td>Não</td>
        <td>Melhor hardware/preço, tráfego 20 TB, CPU dedicado</td>
        <td>Latência alta, sem DC no Brasil, burocracia KYC</td>
      </tr>
      <tr>
        <td>Contabo (Munique/Nuremberg)</td>
        <td>180–220</td>
        <td>Cartão internacional (EUR) / PayPal</td>
        <td>Não</td>
        <td>Preço imbatível, muito disco, tráfego 32 TB</td>
        <td>Suporte lento, setup manual, CPU shared, latência</td>
      </tr>
    </tbody>
  </table>

  <p>Para 90% dos brasileiros, a escolha prática é: <strong>Lightsail se quer fatura em BRL e zero IOF</strong>, <strong>Vultr se aceita cartão internacional e quer o melhor custo/latência</strong>. Hetzner e Contabo só valem se você coloca Cloudflare Proxy (orange cloud) na frente — a latência de 200 ms cai para 30–50 ms no cache, mas webhooks dinâmicos ainda batem no servidor alemão.</p>

  <p>Curiosidade de quem migrou: a DigitalOcean cobra US$ 0,01/GB de tráfego excedente; a Lightsail corta a porta após 4 TB (precisa abrir ticket). Vultr avisa por e-mail e cobra US$ 0,01/GB só após 2x o limite. Leia o <a href="https://automacao.art.br/n8n/n8n-guia-completo/">guia completo do n8n em português</a> para ver benchmarks reais de latência por região.</p>

  <h2>Arquitetura de produção barata: Docker Compose + Nginx + SSL</h2>

  <p>O stack mínimo que roda em 4 GB RAM sem swap: n8n + PostgreSQL + Nginx Proxy Manager. Redis entra só se você ativa <code>EXECUTIONS_MODE=queue</code> para filas pesadas. Let's Encrypt renova certificado automático via NPM — zero custo, zero toque manual.</p>

  <p>Cada container tem perfil de recurso previsível. n8n (Node.js) consome 400–600 MB RAM em idle, sobe para 1–1,5 GB sob carga com arquivos. PostgreSQL 16-alpine fixa em ~350 MB RAM + 50 MB shared buffers. Redis 7-alpine usa 30–80 MB. Nginx Proxy Manager (nginx + SQLite) roda em 40–60 MB. Total idle real: 1,1–1,3 GB — sobra folga para picos em 4 GB.</p>

  <ol>
    <li>Crie rede Docker isolada: <code>docker network create n8n-net</code> — containers não expõem portas no host.</li>
    <li>Suba PostgreSQL com volume persistente e healthcheck — n8n espera banco pronto antes de migrar schema.</li>
    <li>Suba Redis (opcional) com <code>maxmemory 256mb</code> e política <code>allkeys-lru</code> — evita OOM em filas longas.</li>
    <li>Suba n8n apontando <code>DB_POSTGRESDB_HOST=postgres</code> e <code>EXECUTIONS_MODE=queue</code> se usar Redis.</li>
    <li>Suba Nginx Proxy Manager na porta 80/443 do host — gerencia SSL, redirecionamento e headers de proxy via UI.</li>
    <li>Acesse <code>https://seu-dominio.com</code>, complete setup do n8n e configure email SMTP no <code>.env</code>.</li>
  </ol>

  <pre><code>version: '3.8'

services:
  postgres:
    image: postgres:16-alpine
    container_name: n8n-postgres
    environment:
      POSTGRES_USER: n8n
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: n8n
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U n8n"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks: [n8n-net]
    deploy:
      resources:
        limits:
          memory: 512M

  redis:
    image: redis:7-alpine
    container_name: n8n-redis
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - redis_data:/data
    networks: [n8n-net]
    deploy:
      resources:
        limits:
          memory: 256M

  n8n:
    image: n8nio/n8n:latest
    container_name: n8n-app
    environment:
      DB_TYPE: postgresdb
      DB_POSTGRESDB_HOST: postgres
      DB_POSTGRESDB_PORT: 5432
      DB_POSTGRESDB_DATABASE: n8n
      DB_POSTGRESDB_USER: n8n
      DB_POSTGRESDB_PASSWORD: ${POSTGRES_PASSWORD}
      N8N_HOST: ${DOMAIN}
      N8N_PORT: 5678
      N8N_PROTOCOL: https
      WEBHOOK_URL: https://${DOMAIN}/
      EXECUTIONS_MODE: queue
      QUEUE_BULL_REDIS_HOST: redis
      QUEUE_BULL_REDIS_PORT: 6379
      N8N_PAYLOAD_SIZE_MAX: 100
      GENERIC_TIMEZONE: America/Sao_Paulo
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started
    networks: [n8n-net]
    deploy:
      resources:
        limits:
          memory: 1.5G

  npm:
    image: jc21/nginx-proxy-manager:latest
    container_name: n8n-npm
    ports:
      - "80:80"
      - "443:443"
      - "81:81"
    volumes:
      - npm_data:/data
      - npm_letsencrypt:/etc/letsencrypt
    networks: [n8n-net]
    deploy:
      resources:
        limits:
          memory: 128M

volumes:
  postgres_data:
  redis_data:
  n8n_data:
  npm_data:
  npm_letsencrypt:

networks:
  n8n-net:
    driver: bridge</code></pre>

  <p>Curiosidade de produção: o healthcheck do PostgreSQL evita que o n8n tente rodar migrações antes do banco aceitar conexões — sem isso, container reinicia em loop nos primeiros 30 segundos. Entenda os conceitos base em <a href="https://automacao.art.br/n8n/o-que-e-n8n/">o que é n8n e como funciona</a>. Consulte a referência oficial do <a href="https://docs.docker.com/compose/compose-file/" target="_blank" rel="noopener noreferrer">Docker Compose file specification</a> para opções avançadas de deploy.</p>

  <h2>Custos ocultos: manutenção, backup, monitoramento, escala</h2>

  <p>O que não aparece na fatura da VPS: 2–4 horas/mês de atualizações (OS, Docker, n8n, PostgreSQL), rotação de logs, troubleshooting de webhook que parou de chegar. Backup automatizado no Wasabi custa US$ 6,99/TB/mês — 500 GB de dump + arquivos = ~R$ 35/mês. Uptime Kuma self-hosted monitora endpoint <code>/healthz</code> a cada 30s e alerta no Telegram/Slack — roda no mesmo Docker host, custo zero extra.</p>

  <p>Escala vertical (mais RAM/vCPU na mesma VPS) resolve até ~200 execuções simultâneas. Passou disso, o gargalo vira I/O de disco e lock do PostgreSQL — escala horizontal com worker separado (<code>EXECUTIONS_MODE=queue</code> + múltiplos containers n8n worker) exige load balancer e sessão sticky no Redis. Kubernetes (k3s na VPS ou EKS/GKE) entra quando você precisa de rolling update, auto-scaling e isolamento de tenant — custo operacional sobe 3x, mas downtime cai para minutos.</p>

  <ul>
    <li>Atualização mensal: <code>docker compose pull &amp;&amp; docker compose up -d</code> — 15 min se não quebra migration.</li>
    <li>Backup diário: script <code>pg_dump | gzip | aws s3 cp - s3://bucket/backups/</code> — testa restore trimestral.</li>
    <li>Monitoramento: Uptime Kuma + Portainer Agent — alerta se container para ou CPU &gt; 80% por 5 min.</li>
    <li>Log aggregation: Loki + Promtail (sidecar) — 200 MB RAM, busca full-text em <code>stderr</code> do n8n.</li>
  </ul>

  <p>Migre para n8n Cloud quando: tempo técnico &gt; R$ 300/mês, equipe não tem SRE, ou compliance exige SOC2/ISO sem você manter infra. Kubernetes faz sentido acima de 500 execuções/minuto sustentadas ou multi-tenant com isolamento de rede — antes disso, é overengineering caro. Compare TCO com alternativas no-code em <a href="https://automacao.art.br/n8n/n8n-vs-make-vs-zapier/">n8n vs Make vs Zapier: qual escolher</a>.</p>

  <h2>Calculadora rápida: insira seus números e veja o custo</h2>

  <p>Responda 5 perguntas e some os valores — leva 2 minutos. Cada resposta aponta para uma faixa de specs e provedor. No final, o checklist decide self-hosted vs cloud.</p>

  <table>
    <thead>
      <tr>
        <th>Pergunta</th>
        <th>Sua resposta</th>
        <th>Pontos</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Execuções/dia (média)</td>
        <td><input type="number" id="execs" placeholder="ex: 500" style="width:80px"></td>
        <td id="p1">0</td>
      </tr>
      <tr>
        <td>Workflows ativos simultâneos</td>
        <td><input type="number" id="wfs" placeholder="ex: 20" style="width:80px"></td>
        <td id="p2">0</td>
      </tr>
      <tr>
        <td>Complexidade (1=simples HTTP, 3=arquivos+loops+IA)</td>
        <td><select id="complex" style="width:100%"><option value="1">1 - Leve</option><option value="2">2 - Média</option><option value="3">3 - Pesada</option></select></td>
        <td id="p3">0</td>
      </tr>
      <tr>
        <td>Equipe técnica interna? (0=não, 1=sim)</td>
        <td><select id="team" style="width:100%"><option value="0">Não</option><option value="1">Sim</option></select></td>
        <td id="p4">0</td>
      </tr>
      <tr>
        <td>Prefere fatura em BRL? (0=não, 1=sim)</td>
        <td><select id="brl" style="width:100%"><option value="0">Não</option><option value="1">Sim</option></select></td>
        <td id="p5">0</td>
      </tr>
    </tbody>
  </table>

  <button onclick="calcular()" style="margin:1rem 0;padding:0.5rem 1rem;background:#0066cc;color:#fff;border:none;border-radius:4px;cursor:pointer">Calcular custo estimado</button>

  <div id="resultado" style="display:none;margin-top:1rem;padding:1rem;background:#f5f5f5;border-radius:4px;"></div>

  <script>
  function calcular() {
    const execs = parseInt(document.getElementById('execs').value) || 0;
    const wfs = parseInt(document.getElementById('wfs').value) || 0;
    const complex = parseInt(document.getElementById('complex').value);
    const team = parseInt(document.getElementById('team').value);
    const brl = parseInt(document.getElementById('brl').value);

    let vcpu = 2, ram = 4, storage = 80, provider = 'Vultr', vpsCost = 95;
    let backupCost = 0, timeCost = team ? 200 : 400;

    if (execs < 50 && wfs < 5 && complex === 1) { vcpu = 1; ram = 2; storage = 40; vpsCost = 55; }
    else if (execs > 5000 || wfs > 50 || complex === 3) { vcpu = 4; ram = 8; storage = 160; vpsCost = 90; provider = 'Hetzner'; }
    else if (execs > 10000) { vcpu = 8; ram = 16; storage = 320; vpsCost = 190; provider = '2x Vultr'; }

    if (execs > 1000) backupCost = 35;
    if (execs > 5000) backupCost = 70;

    const domainCost = 3.30;
    const total = vpsCost + domainCost + backupCost + timeCost;
    const cloudCost = 105; // n8n Cloud Starter US$ 20

    let rec = total < cloudCost ? 'Self-hosted compensa' : 'n8n Cloud sai mais barato';
    if (!team) rec = 'n8n Cloud recomendado (sem equipe técnica)';

    document.getElementById('resultado').style.display = 'block';
    document.getElementById('resultado').innerHTML = `
      <strong>Specs sugeridas:</strong> ${vcpu} vCPU / ${ram} GB RAM / ${storage} GB SSD<br>
      <strong>Provedor:</strong> ${provider} — R$ ${vpsCost}/mês<br>
      <strong>Backup externo:</strong> R$ ${backupCost}/mês<br>
      <strong>Domínio:</strong> R$ ${domainCost}/mês<br>
      <strong>Tempo técnico:</strong> R$ ${timeCost}/mês<br>
      <hr style="margin:0.5rem 0">
      <strong>Total self-hosted/mês: R$ ${total}</strong><br>
      <strong>n8n Cloud Starter: R$ ${cloudCost}/mês</strong><br>
      <em>${rec}</em>
    `;
  }
  </script>

  <h3>Checklist de decisão: self-hosted vs cloud</h3>

  <ul>
    <li><input type="checkbox" id="c1"> Tenho/linux sei gerenciar VPS (SSH, Docker, firewall, updates)</li>
    <li><input type="checkbox" id="c2"> Execuções &lt; 5.000/dia OU equipe técnica dedicada</li>
    <li><input type="checkbox" id="c3"> Preciso de customização profunda (nodes custom, binary data, webhook raw)</li>
    <li><input type="checkbox" id="c4"> Compliance permite dados em VPS própria (LGPD, setor financeiro/saúde)</li>
    <li><input type="checkbox" id="c5"> Orçamento mensal &lt; R$ 400 incluindo tempo técnico</li>
  </ul>

  <p>Se marcou 4 ou 5: self-hosted. Se marcou 2 ou menos: n8n Cloud. 3 pontos: teste self-hosted por 30 dias no free tier da Oracle Cloud — se der certo, migra para VPS paga. Curiosidade: o n8n Cloud Enterprise (US$ 500+/mês) inclui SSO, audit log e SLA 99,9% — self-hosted atinge isso só com Kubernetes + equipe 24/7.</p>

  <h2>Perguntas frequentes sobre quanto custa rodar o n8n na nuvem com Docker?</h2>
  <h3>Qual a VPS mais barata que roda n8n com Docker?</h3>
  <p>A Contabo VPS M (4 vCPU, 8 GB RAM, 200 GB SSD) custa cerca de R$ 49/mês (€ 8,99) e roda n8n em produção com folga. Para latência baixa no Brasil, a Vultr em São Paulo (2 vCPU, 4 GB, 80 GB) sai por R$ 95/mês (US$ 18) com IP fixo grátis.</p>
  <h3>Preciso de PostgreSQL separado ou o SQLite basta?</h3>
  <p>SQLite serve apenas para testes e hobby (até 5 execuções simultâneas). Em produção, PostgreSQL é obrigatório: suporta 100+ execuções paralelas, backup point-in-time e não corrompe em reinicialização forçada. O custo extra é ~512 MB de RAM.</p>
  <h3>O n8n Cloud sai mais caro que self-hosted na VPS?</h3>
  <p>Depende do perfil. No hobby (R$ 258/mês com tempo técnico), o n8n Cloud Starter (R$ 105/mês) sai 60% mais barato. No pequeno negócio (R$ 333/mês), self-hosted compensa se a equipe já gerencia servidores. Na agência (R$ 563+), o Cloud Enterprise ou Kubernetes viram racionais.</p>
  <h3>Como calcular custo por execução de workflow?</h3>
  <p>Some VPS + backup + domínio + tempo técnico mensal e divida pelo total de execuções do mês. Exemplo: R$ 333 / 15.000 execuções = R$ 0,022 por execução. Use a calculadora do artigo inserindo execuções/dia, complexidade e se tem equipe técnica para obter specs e custo total.</p>
  <h3>Dá para rodar n8n grátis na nuvem de verdade?</h3>
  <p>Sim, no Oracle Cloud Free Tier (4 ARM vCPU, 24 GB RAM) ou no trial de 12 meses da AWS Lightsail. Na Oracle, use a imagem <code>n8nio/n8n:latest-alpine</code> nativa ARM para ganhar 30% de performance sobre a emulação x86.</p>
  <h3>Qual provedor tem melhor custo-benefício no Brasil?</h3>
  <p>Para 90% dos casos: AWS Lightsail se quer fatura em BRL (boleto/PIX) e zero IOF; Vultr São Paulo se aceita cartão internacional e quer menor latência (5–15 ms) com IP fixo grátis. Hetzner/Contabo só valem com Cloudflare Proxy na frente.</p>
  <h3>Preciso de Redis para fila de execuções?</h3>
  <p>Só se ativar <code>EXECUTIONS_MODE=queue</code> para workloads pesadas (arquivos, loops, IA) ou alta concorrência. Redis consome 100–200 MB RAM e evita perda de jobs se o worker cai. Em workloads leves, o modo padrão (main) dispensa Redis.</p>
  <h3>Como monitorar custos da VPS do n8n?</h3>
  <p>Use alertas de orçamento no painel do provedor (AWS Budgets, Vultr Alerts). Para custos ocultos, registre horas de manutenção em planilha (atualizações, troubleshooting, backup). Uptime Kuma + Portainer monitoram saúde da aplicação; Loki + Promtail agregam logs para debug rápido.</p>

  <h2>O veredito: self-hosted é investimento, não despesa</h2>
  <p>Rodar n8n na própria VPS dá controle total, privacidade de dados e custo previsível — mas cobra tempo de engenharia todo mês. Se sua equipe já opera containers, a conta fecha abaixo do n8n Cloud a partir de 5.000 execuções/dia. Se não tem SRE interno, o managed cloud paga-se em horas poupadas na primeira semana.</p>
  <ul>
    <li><strong>VPS de entrada (2 vCPU/4 GB):</strong> R$ 55–105/mês conforme provedor e moeda</li>
    <li><strong>Custo real produção (com backup, domínio, tempo):</strong> R$ 258–763/mês por perfil</li>
    <li><strong>Ponto de virada para n8n Cloud:</strong> tempo técnico &gt; R$ 300/mês ou equipe sem Linux/Docker</li>
    <li><strong>Arquitetura recomendada:</strong> Docker Compose + PostgreSQL + Nginx Proxy Manager + Let's Encrypt</li>
    <li><strong>Escala:</strong> vertical até ~200 execuções simultâneas; horizontal com workers + Redis + load balancer</li>
  </ul>
  <p>Pronto para subir sua instância? Explore a <a href="https://automacao.art.br/n8n/">categoria completa de n8n</a> com guias de instalação, otimização e comparações com Make e Zapier.</p>

