---
title: "O que é n8n: Guia Completo para Iniciantes em 2024"
description: "Entenda o que é n8n, preços, fair-code vs Zapier/Make e automações com IA. Guia prático direto ao ponto para brasileiros."
cluster: "n8n"
formato: "o que é"
pubDate: 2027-01-02
image: "https://www.automacao.art.br/images/posts/o-que-e-n8n.jpg"
imageAlt: "Interface do editor visual n8n canvas workflow nodes"
draft: false
---

<h2>O que é n8n: Tudo o que Você Precisa Saber para Começar Hoje</h2>
<p><strong>O que é n8n?</strong> O n8n é uma ferramenta de automação de workflow <strong>fair-code</strong> que combina editor visual com código nativo (JavaScript/TypeScript), permitindo criar integrações complexas sem pagar por execução. Diferente de Zapier ou Make, você roda self-hosted em sua VPS por ~R$ 25-50/mês e escala sem limite de operações. O modelo fair-code libera o código-fonte para uso próprio, mas restringe comercialização do software como serviço — você usa grátis, a n8n GmbH vende o Cloud gerenciado.</p>

<p>Se você já bateu no teto de preço do Zapier (R$ 1.500+/mês para 100k tasks) ou travou no Make com loops e branching difíceis, o n8n resolve: nodes de <code>Function</code> e <code>HTTP Request</code> executam JS puro, webhooks respondem em <100ms e o cluster de IA (LangChain, OpenAI, Vector Store) roda local. Curiosidade de quem usa: o <code>Execute Workflow</code> node chama outros workflows como funções reutilizáveis, eliminando duplicação — recurso que Zapier/Make não têm nativo.</p>

<h2>O que é n8n: Definição Direta e Diferenciais</h2>

<p>O n8n (pronuncia-se "n-eight-n") é uma plataforma de automação de workflow fair-code, visual e extensível via código, lançada em 2019 por Jan Oberhauser em Berlim. O termo <strong>fair-code</strong> significa: código-fonte público (source-available), uso gratuito para automação própria, mas licença <a href="https://docs.n8n.io/" target="_blank" rel="noopener noreferrer">Sustainable Use License</a> impede revenda como SaaS gerenciado por terceiros. Diferente de open-source puro (MIT/Apache), a n8n GmbH mantém controle comercial do Cloud.</p>

<p>Na prática, você arrasta nodes no canvas, conecta saídas em entradas (JSON) e roda. O diferencial técnico: cada node é um módulo TypeScript compilado, o <code>Function</code> node roda <code>async/await</code> com acesso a <code>npm</code> via <code>require()</code> (self-hosted) e o <code>HTTP Request</code> node suporta auth OAuth2, digest, AWS SigV4 nativo — sem gambiarra. Zapier cobra por "task", Make por "operation"; n8n self-hosted custa só a VPS (Hetzner CX22 a €4,51/mês ≈ R$ 27 roda 50k execuções/dia tranquilo).</p>

<p><strong>Comparação rápida:</strong></p>

<ul>
  <li><strong>Zapier:</strong> 6.000+ apps, linear, caro, zero código, cloud-only</li>
  <li><strong>Make:</strong> 1.800+ apps, visual ramificado, operations-based pricing, cloud-only</li>
  <li><strong>n8n:</strong> 400+ nodes oficiais + custom, código nativo, fair-code, self-hosted ou Cloud</li>
</ul>

<p>Link interno: <a href="/n8n-guia-completo-portugues">n8n guia completo em português</a> para aprofundar instalação e casos reais.</p>

<h2>Como o n8n Funciona na Prática: Nodes, Workflows e Execuções</h2>

<p>A arquitetura gira em torno de três conceitos: <strong>Nodes</strong> (unidades de trabalho), <strong>Connections</strong> (fluxo de dados JSON) e <strong>Workflows</strong> (grafo acíclico ou cíclico de nodes). Cada execução cria um <em>Execution</em> imutável com input/output de every node — você inspeciona, re-executa a partir de qualquer node e depura visualmente no canvas (modo escuro nativo, zoom, minimapa).</p>

<p>Nodes se dividem em categorias essenciais:</p>

<table>
  <thead>
    <tr>
      <th>Tipo</th>
      <th>Exemplos</th>
      <th>Quando usar</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Trigger</td>
      <td>Webhook, Cron, n8n Form, IMAP, Redis</td>
      <td>Iniciar workflow por evento externo ou agendamento</td>
    </tr>
    <tr>
      <td>Action</td>
      <td>Google Sheets, Slack, Postgres, Send Email</td>
      <td>Criar, ler, atualizar, deletar em apps externos</td>
    </tr>
    <tr>
      <td>Logic</td>
      <td>IF, Switch, Merge, SplitInBatches, Loop Over Items</td>
      <td>Branching, loops, transformação de arrays</td>
    </tr>
    <tr>
      <td>Code</td>
      <td>Function, Function Item</td>
      <td>JS/TS puro com <code>items</code>, <code>$json</code>, <code>$parameter</code></td>
    </tr>
    <tr>
      <td>AI</td>
      <td>OpenAI, LangChain Agent, Vector Store, Embeddings</td>
      <td>RAG, agents, classification, extraction</td>
    </tr>
  </tbody>
</table>

<p>O <strong>superpoder real</strong>: node <code>Function</code> recebe array <code>items</code> (cada item = 1 linha de dados), você escreve <code>return items.map(i => ({json: {...i.json, novoCampo: i.json.valor * 2}}))</code> e processa 10k itens em milissegundos. Node <code>HTTP Request</code> faz <code>PATCH</code> com body JSON, headers dinâmicos, retry automático (3x com backoff) e streaming de resposta — substitui <code>axios</code> + boilerplate. Curiosidade: o <code>SplitInBatches</code> node evita estouro de memória dividindo 100k itens em lotes de 100 processados sequencialmente — essencial para APIs com rate limit.</p>

<h2>n8n Cloud vs Self-Hosted: Custos, Controle e Decisão</h2>

<table>
  <thead>
    <tr>
      <th>Critério</th>
      <th>n8n Cloud (Starter €20/mês)</th>
      <th>Self-Hosted (VPS Hetzner CX22)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Custo mensal (BRL ~R$ 5,50/€)</td>
      <td>≈ R$ 110</td>
      <td>≈ R$ 27 (VPS) + R$ 15 (backup S3) = R$ 42</td>
    </tr>
    <tr>
      <td>Execuções/mês incluídas</td>
      <td>10.000</td>
      <td>Ilimitadas (hardware é seu)</td>
    </tr>
    <tr>
      <td>Usuários ativos</td>
      <td>5</td>
      <td>Ilimitados</td>
    </tr>
    <tr>
      <td>Manutenção</td>
      <td>Zero (eles cuidam)</td>
      <td>Sua: updates, SSL, backups, monitoring</td>
    </tr>
    <tr>
      <td>Dados</td>
      <td>Servidores EU (Frankfurt)</td>
      <td>Seu servidor, sua jurisdição (LGPD nativo)</td>
    </tr>
    <tr>
      <td>Escalabilidade vertical</td>
      <td>Plano Pro €50 (50k exec)</td>
      <td>Resize VPS em 2 min (CX32 → CX42)</td>
    </tr>
    <tr>
      <td>Queue mode (Redis)</td>
      <td>Não disponível</td>
      <td>Nativo: workers horizontais + Redis</td>
    </tr>
    <tr>
      <td>Versão</td>
      <td>Sempre latest stable</td>
      <td>Você controla (pin version, test before upgrade)</td>
    </tr>
  </tbody>
</table>

<p><strong>Guia de decisão direto:</strong></p>

<ul>
  <li><strong>Escolha Cloud se:</strong> time 100% não-técnico, zero vontade de tocar Linux/Docker, orçamento aprovado para €20-50/mês, conformidade exige SOC2 Type II do vendor.</li>
  <li><strong>Escolha Self-hosted se:</strong> você ou alguém no time sabe <code>docker compose up -d</code>, precisa de queue mode para 100k+ execuções/dia, dados sensíveis não podem sair da VPC, quer pagar R$ 42 fixo pra sempre.</li>
</ul>

<p>Detalhe que só quem opera sabe: no Cloud você <strong>não tem acesso ao filesystem</strong> — não roda binários custom, não salva PDF temporário, não usa <code>ffmpeg</code>. Self-hosted você monta volume <code>/data</code> e roda o que quiser no <code>Function</code> node. Link interno: <a href="/n8n-self-hosted-vs-cloud-precos-diferencas">n8n self-hosted vs cloud preços e diferenças</a>.</p>

<h2>n8n vs Make vs Zapier: Qual Escolher no Brasil Hoje</h2>

<p>Três pilares definem a escolha no contexto brasileiro (câmbio €/R$ 5,50, US$/R$ 5,00):</p>

<table>
  <thead>
    <tr>
      <th>Pilar</th>
      <th>Zapier</th>
      <th>Make</th>
      <th>n8n</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Modelo de preço</td>
      <td>Pay-per-task (R$ 1.500+/mês p/ 100k)</td>
      <td>Pay-per-operation (R$ 500+/mês p/ 100k)</td>
      <td>Fair-code: R$ 0 self-hosted / R$ 110 Cloud</td>
    </tr>
    <tr>
      <td>Flexibilidade técnica</td>
      <td>Linear, Code step limitado (Python/JS sandbox)</td>
      <td>Visual ramificado, functions limitadas</td>
      <td>JS/TS nativo, loops, branching, sub-workflows, queue mode</td>
    </tr>
    <tr>
      <td>Integrações</td>
      <td>6.000+ apps (qualidade varia)</td>
      <td>1.800+ apps (bons mappers)</td>
      <td>400+ nodes oficiais + HTTP Request genérico + custom nodes npm</td>
    </tr>
    <tr>
      <td>IA / Agentes</td>
      <td>Básico (OpenAI actions)</td>
      <td>Módulos HTTP p/ API</td>
      <td>Nativo: LangChain, Vector Store, Agent, Memory, Tools</td>
    </tr>
    <tr>
      <td>Curva de aprendizado</td>
      <td>Baixa (1-2 dias)</td>
      <td>Média (1 semana)</td>
      <td>Média-alta (2-4 semanas p/ dominar Function/Expressions)</td>
    </tr>
    <tr>
      <td>Suporte LGPD</td>
      <td>DPA padrão, dados EUA/EU</td>
      <td>DPA padrão, dados EU</td>
      <td>Self-hosted = dados no Brasil (VPS BR), zero terceiros</td>
    </tr>
  </tbody>
</table>

<p><strong>Veredito por perfil:</strong></p>

<ul>
  <li><strong>No-code puro / Marketing / Vendas:</strong> Zapier (velocidade inicial) ou Make (custo-benefício visual).</li>
  <li><strong>Dev / Tech-savvy / Engenharia de dados:</strong> n8n — código real, versionamento Git (export JSON), CI/CD via API, testes automatizados.</li>
  <li><strong>Escala com custo zero:</strong> n8n self-hosted — 100k execuções/dia na VPS R$ 50/mês, queue mode com 3 workers Redis processa 500 execs/min.</li>
  <li><strong>Time misto (dev + ops):</strong> n8n Cloud para começar, migra self-hosted quando a fatura do Cloud doer.</li>
</ul>

<p>Curiosidade de produção: o n8n exporta workflow como JSON versionável — você faz <code>git diff</code> entre versões, code review no PR e deploy via API <code>POST /workflows</code>. Zapier/Make travam você no UI. Link interno: <a href="/n8n-vs-make-vs-zapier-qual-escolher">n8n vs make vs zapier qual escolher</a>.</p>

<h2>Para Quem o n8n É Indicado (e Para Quem NÃO É)</h2>

<p>O n8n brilha para desenvolvedores, engenheiros de dados e times técnicos que precisam de automações complexas com IA, privacidade total dos dados e custo zero para escalar — self-hosted em VPS brasileira resolve LGPD nativo por ~R$ 42/mês fixo. Se seu time é 100% não-técnico, faz só automações lineares simples (form → planilha → email) ou não tem ninguém pra manter Docker/Linux, Zapier ou Make entregam valor mais rápido no dia 1.</p>

<h3>Perfis ideais para n8n</h3>

<ul>
  <li><strong>Devs / Engenheiros de dados:</strong> Function node roda JS/TS nativo com <code>require()</code> de pacotes npm, versionamento Git do JSON, CI/CD via API REST, testes automatizados com <code>n8n-cli</code>.</li>
  <li><strong>Automação complexa / IA:</strong> Cluster LangChain nativo (Agent, Vector Store, Memory, Tools) cria RAG, chatbots com memória e agents multi-step visualizando o grafo — sem escrever boilerplate de orquestração.</li>
  <li><strong>Privacidade / LGPD estrita:</strong> Self-hosted em VPS no Brasil (Hetzner, Hostinger, Vultr São Paulo) mantém dados na jurisdição nacional, zero subprocessadores, criptografia at-rest no seu disco.</li>
  <li><strong>Escala com orçamento zero:</strong> 100k execuções/dia na VPS CX22 (€4,51/mês ≈ R$ 27), queue mode com 3 workers Redis processa 500 execs/min — custo fixo independe de volume.</li>
</ul>

<h3>Perfis NÃO ideais (evite n8n)</h3>

<ul>
  <li><strong>Time 100% não-técnico sem vontade de aprender JSON/lógica:</strong> Curva de 2-4 semanas pra dominar Expressions, Function node e debug de execuções falhas — Zapier resolve em 1 dia.</li>
  <li><strong>Automações simples lineares (A → B → C):</strong> Zapier tem 6.000+ apps prontos, mappers visuais e zero manutenção; n8n exige HTTP Request genérico pra apps sem node oficial.</li>
  <li><strong>Sem infra pra self-hosted:</strong> Precisa de alguém que saiba <code>docker compose</code>, SSL (Traefik/Caddy), backups S3, monitoring (Uptime Kuma/Prometheus) e updates sem downtime.</li>
  <li><strong>Conformidade exige SOC2 Type II do vendor:</strong> n8n Cloud tem, self-hosted não — você herda a responsabilidade de auditoria.</li>
</ul>

<p>Curiosidade de produção: o <code>Execute Workflow</code> node transforma workflows em funções reutilizáveis com input/output tipado — você cria biblioteca interna de "sub-workflows" (auth, parsing, notificação) e versiona tudo no Git. Zapier/Make não têm equivalente nativo; no Make você usa "Scenario" mas sem tipagem nem versionamento real.</p>

<h2>Primeiros Passos: Como Instalar e Criar seu Primeiro Workflow</h2>

<p>Instale em 5 minutos via Docker Compose (recomendado pra produção), <code>npm</code> (dev local) ou teste o Cloud trial 14 dias grátis — self-hosted em VPS Hetzner CX22 custa R$ 27/mês e roda 50k execuções/dia. Acesse <a href="/como-instalar-o-n8n-de-graca">como instalar o n8n de graça</a> pra comparar métodos ou <a href="/como-instalar-n8n-na-vps-com-docker">como instalar n8n na vps com docker</a> com Traefik + SSL automático.</p>

<h3>1. Instalação rápida (Docker Compose)</h3>

<ol>
  <li>Crie <code>docker-compose.yml</code> com PostgreSQL + Redis (queue mode) + n8n — <strong>resultado:</strong> containers sobem com <code>docker compose up -d</code> e UI abre na porta 5678.</li>
  <li>Configure <code>.env</code> com <code>N8N_ENCRYPTION_KEY</code> (gere com <code>openssl rand -hex 32</code>), <code>DB_POSTGRESDB_*</code>, <code>REDIS_HOST</code> — <strong>resultado:</strong> credenciais criptografadas, execuções persistidas, queue mode ativo.</li>
  <li>Suba Traefik/Caddy na frente com SSL Let's Encrypt automático — <strong>resultado:</strong> HTTPS válido, headers de segurança, rate limit básico.</li>
</ol>

<h3>2. Interface: Canvas, painel nodes, execuções</h3>

<p>Ao abrir <code>https://seu-dominio.com</code>, você vê: <strong>Canvas central</strong> (zoom, minimapa, modo escuro nativo), <strong>Painel esquerdo</strong> (nodes categorizados: Trigger, Action, Logic, Code, AI, Flow), <strong>Painel direito</strong> (config do node selecionado, Expressions editor com autocomplete), <strong>Barra superior</strong> (Save, Execute Workflow, Test URL, Deploy). Aba <strong>Executions</strong> lista histórico imutável — clica em qualquer execução, inspeciona input/output de cada node, re-executa a partir do node que falhou.</p>

<h3>3. Exemplo "Hello World": Webhook → Function (JS) → Resposta / Google Sheets</h3>

<ol>
  <li>Arraste <strong>Webhook</strong> node → método POST, path <code>/hello</code> → <strong>resultado:</strong> URL de teste <code>https://seu-dominio.com/webhook-test/hello</code>.</li>
  <li>Arraste <strong>Function</strong> node → conecte saída do Webhook → código: <code>return [{json: {mensagem: "Olá " + $json.nome + ", workflow rodou!", timestamp: new Date().toISOString()}}]</code> → <strong>resultado:</strong> processa JSON de entrada, adiciona campos, retorna array de items.</li>
  <li>Arraste <strong>Respond to Webhook</strong> node → conecte saída do Function → Status 200, Body: <code>{{$json.mensagem}}</code> → <strong>resultado:</strong> webhook responde sincronamente com seu JSON processado.</li>
  <li>(Opcional) Arraste <strong>Google Sheets</strong> node → OAuth2 credencial → Append row na planilha → <strong>resultado:</strong> cada webhook grava linha com nome, mensagem, timestamp.</li>
  <li>Clique <strong>Save</strong> → <strong>Execute Workflow</strong> → teste via <code>curl -X POST "https://seu-dominio.com/webhook/hello" -H "Content-Type: application/json" -d '{"nome":"Dev"}'</code> → <strong>resultado:</strong> resposta JSON em <100ms, execução aparece no histórico com input/output completo.</li>
</ol>

<p><em>Print sugerido do canvas:</em> Webhook → Function → Respond to Webhook (linha reta) + branch Function → Google Sheets (seta pontilhada). Curiosidade: o botão "Test URL" gera endpoint <code>/webhook-test/</code> que roda no modo debug sem salvar execução — ideal pra desenvolver sem poluir histórico.</p>

<h2>Recursos Avançados: IA Nativa, LangChain e Agentes Autônomos</h2>

<p>O cluster IA do n8n (nodes <strong>OpenAI</strong>, <strong>LangChain</strong>, <strong>Vector Store</strong>, <strong>Agent</strong>, <strong>Memory</strong>, <strong>Tools</strong>) transforma a plataforma em framework de agentes low-code: você monta RAG, chatbots com memória persistente e agents multi-tool arrastando nodes — visualiza o grafo do agente em tempo real, debuga cada step no canvas e versiona tudo como JSON. Diferencial: o <code>LangChain Agent</code> node aceita <code>System Prompt</code>, <code>Tools</code> (outros workflows via <code>Execute Workflow</code>), <code>Memory</code> (buffer, summary, Postgres) e <code>Output Parser</code> nativo — sem escrever <code>AgentExecutor</code> manual.</p>

<h3>Nodes do cluster IA e quando usar cada um</h3>

<table>
  <thead>
    <tr>
      <th>Node</th>
      <th>Função</th>
      <th>Caso de uso real</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>OpenAI / Chat Model</td>
      <td>LLM genérico (GPT-4o, GPT-4o-mini, modelos custom via OpenRouter)</td>
      <td>Classificação, extração, sumarização, geração de código</td>
    </tr>
    <tr>
      <td>Embeddings</td>
      <td>text-embedding-3-small/large, Ollama local, Cohere</td>
      <td>Vectorização de docs pra RAG, busca semântica</td>
    </tr>
    <tr>
      <td>Vector Store</td>
      <td>Qdrant, Pinecone, Weaviate, Supabase pgvector, Chroma (local)</td>
      <td>Armazenamento/retrieval de chunks com metadata + score</td>
    </tr>
    <tr>
      <td>LangChain Agent</td>
      <td>ReAct, OpenAI Functions, Structured Chat agents</td>
      <td>Agent autônomo que decide quais tools chamar</td>
    </tr>
    <tr>
      <td>Memory</td>
      <td>Buffer, Summary, PostgresChatMessageHistory, Redis</td>
      <td>Contexto conversacional persistente entre sessões</td>
    </tr>
    <tr>
      <td>Tool (Workflow)</td>
      <td>Expõe outro workflow como function calling pro agent</td>
      <td>Busca CRM, envia email, consulta API, roda SQL</td>
    </tr>
  </tbody>
</table>

<h3>3 casos de uso em produção</h3>

<ul>
  <li><strong>Chatbot WhatsApp com memória (Evolution API + n8n):</strong> Webhook recebe mensagem → Agent node com Memory (Postgres) + Tools (busca pedidos, consulta estoque, cria ticket) → responde no mesmo webhook. Latência <2s, histórico persistente por <code>sessionId</code>.</li>
  <li><strong>Análise de PDFs jurídicos/contratos (RAG):</strong> Upload → <code>Extract from File</code> node → chunking (RecursiveCharacterTextSplitter 1000/200) → Embeddings (text-embedding-3-small) → Vector Store (Qdrant) → Agent com Tool "search_contracts" responde cláusulas, prazos, multas. Custo: ~R$ 0,02/doc (embeddings) + VPS fixa.</li>
  <li><strong>Automação de pesquisa competitiva:</strong> Cron 6h → Agent com Tools: <code>SerpAPI</code> (busca), <code>Firecrawl</code> (scrape), <code>Summarize</code> (LLM) → salva no Notion/Postgres → alerta Slack se menção negativa. Roda 4x/dia, custo ~R$ 15/mês em APIs.</li>
</ul>

<p>Curiosidade que só quem opera em produção sabe: o node <code>Vector Store</code> suporta <strong>metadata filtering nativo</strong> (ex: <code>where: {cliente_id: "123", tipo: "contrato"}</code>) — você faz RAG multi-tenant seguro sem gambiarra de namespace. E o <code>LangChain Agent</code> expõe <code>intermediateSteps</code> no output da execução — você vê exatamente qual tool o agent chamou, com que args e qual resposta recebeu, step a step, no canvas. Documentação oficial do <a href="https://js.langchain.com/docs/get_started/introduction" target="_blank" rel="noopener noreferrer">LangChain.js</a> detalha os tipos de agent suportados.</p>

<h2>Perguntas frequentes sobre o que é n8n</h2><h3>O n8n é totalmente gratuito?</h3><p>A versão self-hosted é gratuita para uso próprio sob licença fair-code, custando apenas a infraestrutura (VPS a partir de ~R$ 27/mês). O n8n Cloud tem plano pago a partir de €20/mês com 10.000 execuções inclusas.</p><h3>Preciso saber programar para usar o n8n?</h3><p>Não para automações básicas: o editor visual e nodes prontos resolvem muito. Porém, para explorar o potencial total (Function node, Expressions, IA, debugging), conhecimento de JavaScript/TypeScript e JSON é essencial — curva de 2 a 4 semanas.</p><h3>Qual a diferença entre n8n Cloud e self-hosted?</h3><p>Cloud: gerenciado, €20/mês (10k execuções), 5 usuários, dados na EU, sem queue mode. Self-hosted: você gerencia Docker/VPS (~R$ 42/mês), execuções e usuários ilimitados, queue mode nativo, dados no seu servidor (LGPD nativo), acesso a filesystem e binários custom.</p><h3>O n8n substitui o Zapier e o Make?</h3><p>Para times técnicos e automações complexas/IA, sim: custo zero na escala, código nativo, sub-workflows versionáveis e cluster IA nativo. Para times 100% não-técnicos em automações lineares simples, Zapier/Make entregam valor mais rápido no dia 1.</p><h3>Como hospedar o n8n na VPS com Docker?</h3><p>Use Docker Compose com PostgreSQL + Redis (queue mode) + n8n. Configure .env com N8N_ENCRYPTION_KEY (openssl rand -hex 32), credenciais do banco e Redis. Suba Traefik ou Caddy na frente para SSL Let's Encrypt automático e headers de segurança.</p><h3>O n8n suporta agentes de IA e RAG nativamente?</h3><p>Sim. O cluster IA inclui nodes OpenAI, LangChain Agent, Vector Store (Qdrant, Pinecone, pgvector, Chroma), Embeddings, Memory (Buffer, Postgres, Redis) e Tools (workflows como functions). Permite montar RAG multi-tenant, chatbots com memória e agents ReAct visualizando o grafo.</p><h3>É seguro rodar n8n em produção self-hosted?</h3><p>Sim, se seguir boas práticas: VPS isolada, firewall (ufw), SSL/TLS válido (Traefik/Caddy), backups criptografados (S3), encryption key forte, updates controlados (pin version), monitoring (Uptime Kuma/Prometheus) e secrets via variáveis de ambiente — não no JSON do workflow.</p><h3>Quais são os limites do plano gratuito do n8n Cloud?</h3><p>O n8n Cloud não tem plano gratuito permanente; oferece trial de 14 dias. O plano Starter (€20/mês) limita a 10.000 execuções/mês, 5 usuários ativos, sem queue mode, sem acesso a filesystem e dados hospedados em Frankfurt (EU).</p>

<h2>O veredito: n8n é o melhor investimento para automação técnica em 2024</h2><p>O n8n entrega o equilíbrio raro entre poder de desenvolvedor (código nativo, IA, versionamento Git) e custo zero de escala via self-hosted, sendo a escolha óbvia para times técnicos que precisam de controle total, privacidade LGPD nativa e automações complexas sem teto de preço.</p><ul><li><strong>Fair-code real:</strong> use grátis self-hosted, pague só a VPS (~R$ 42/mês com backup S3).</li><li><strong>Código nativo:</strong> Function node com JS/TS, npm, loops, branching, sub-workflows reutilizáveis.</li><li><strong>IA integrada:</strong> LangChain, Agents, RAG, Vector Stores visuais, debugáveis e versionáveis.</li><li><strong>Dados seus:</strong> self-hosted no Brasil resolve LGPD sem subprocessadores terceiros.</li></ul><p>Pronto para começar? Explore nossos <a href="/categoria/n8n">tutoriais práticos de n8n</a> e suba sua primeira automação hoje.</p>

<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"FAQPage","mainEntity":[{"@type":"Question","name":"O n8n é totalmente gratuito?","acceptedAnswer":{"@type":"Answer","text":"A versão self-hosted é gratuita para uso próprio sob licença fair-code, custando apenas a infraestrutura (VPS a partir de ~R$ 27/mês). O n8n Cloud tem plano pago a partir de €20/mês com 10.000 execuções inclusas."}},{"@type":"Question","name":"Preciso saber programar para usar o n8n?","acceptedAnswer":{"@type":"Answer","text":"Não para automações básicas: o editor visual e nodes prontos resolvem muito. Porém, para explorar o potencial total (Function node, Expressions, IA, debugging), conhecimento de JavaScript/TypeScript e JSON é essencial — curva de 2 a 4 semanas."}},{"@type":"Question","name":"Qual a diferença entre n8n Cloud e self-hosted?","acceptedAnswer":{"@type":"Answer","text":"Cloud: gerenciado, €20/mês (10k execuções), 5 usuários, dados na EU, sem queue mode. Self-hosted: você gerencia Docker/VPS (~R$ 42/mês), execuções e usuários ilimitados, queue mode nativo, dados no seu servidor (LGPD nativo), acesso a filesystem e binários custom."}},{"@type":"Question","name":"O n8n substitui o Zapier e o Make?","acceptedAnswer":{"@type":"Answer","text":"Para times técnicos e automações complexas/IA, sim: custo zero na escala, código nativo, sub-workflows versionáveis e cluster IA nativo. Para times 100% não-técnicos em automações lineares simples, Zapier/Make entregam valor mais rápido no dia 1."}},{"@type":"Question","name":"Como hospedar o n8n na VPS com Docker?","acceptedAnswer":{"@type":"Answer","text":"Use Docker Compose com PostgreSQL + Redis (queue mode) + n8n. Configure .env com N8N_ENCRYPTION_KEY (openssl rand -hex 32), credenciais do banco e Redis. Suba Traefik ou Caddy na frente para SSL Let's Encrypt automático e headers de segurança."}},{"@type":"Question","name":"O n8n suporta agentes de IA e RAG nativamente?","acceptedAnswer":{"@type":"Answer","text":"Sim. O cluster IA inclui nodes OpenAI, LangChain Agent, Vector Store (Qdrant, Pinecone, pgvector, Chroma), Embeddings, Memory (Buffer, Postgres, Redis) e Tools (workflows como functions). Permite montar RAG multi-tenant, chatbots com memória e agents ReAct visualizando o grafo."}},{"@type":"Question","name":"É seguro rodar n8n em produção self-hosted?","acceptedAnswer":{"@type":"Answer","text":"Sim, se seguir boas práticas: VPS isolada, firewall (ufw), SSL/TLS válido (Traefik/Caddy), backups criptografados (S3), encryption key forte, updates controlados (pin version), monitoring (Uptime Kuma/Prometheus) e secrets via variáveis de ambiente — não no JSON do workflow."}},{"@type":"Question","name":"Quais são os limites do plano gratuito do n8n Cloud?","acceptedAnswer":{"@type":"Answer","text":"O n8n Cloud não tem plano gratuito permanente; oferece trial de 14 dias. O plano Starter (€20/mês) limita a 10.000 execuções/mês, 5 usuários ativos, sem queue mode, sem acesso a filesystem e dados hospedados em Frankfurt (EU)."}}]},{"@type":"Article","headline":"O que é n8n: Tudo o que Você Precisa Saber para Começar Hoje","description":"Entenda o que é n8n, preços, fair-code vs Zapier/Make e automações com IA. Guia prático direto ao ponto para brasileiros.","author":{"@type":"Organization","name":"automacao.art.br"},"publisher":{"@type":"Organization","name":"automacao.art.br"},"inLanguage":"pt-BR"},{"@type":"HowTo","name":"Como instalar e criar seu primeiro workflow no n8n","description":"Passo a passo para instalar n8n self-hosted via Docker e criar um workflow Hello World com Webhook e Function node.","step":[{"@type":"HowToStep","name":"Instalação via Docker Compose","text":"Crie docker-compose.yml com PostgreSQL, Redis e n8n. Configure .env com chaves de criptografia e credenciais. Suba com docker compose up -d e configure Traefik/Caddy para SSL automático."},{"@type":"HowToStep","name":"Conheça a interface","text":"Acesse a UI na porta 5678. Use o Canvas central para arrastar nodes, painel esquerdo para categorias (Trigger, Action, Code, AI), painel direito para configurações e Expressions, aba Executions para debug visual."},{"@type":"HowToStep","name":"Crie o workflow Hello World","text":"Adicione Webhook (POST /hello) -> Function (JS: return [{json: {mensagem: 'Olá ' + $json.nome}}]) -> Respond to Webhook (Status 200, Body: {{$json.mensagem}}). Opcional: Google Sheets node para gravar. Salve, execute e teste via curl."}]}]}</script>