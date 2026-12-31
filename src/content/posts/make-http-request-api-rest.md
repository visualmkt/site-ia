---
title: "Make: Como Usar o Módulo HTTP Request para Consumir APIs REST"
description: "Domine o HTTP Request no Make: autenticação, headers, JSON, erros e exemplos para integrar qualquer API REST. Guia completo."
cluster: "make"
formato: "Como fazer/automatizar"
pubDate: 2026-12-31
image: "https://www.automacao.art.br/images/posts/make-http-request-api-rest.jpg"
imageAlt: "Configuração do módulo HTTP Request no Make para POST JSON"
draft: false
---

<h2>Make: como usar o módulo HTTP Request para consumir APIs REST</h2>
<p>Este guia ensina <strong>Make: como usar o módulo HTTP Request para consumir APIs REST</strong> passo a passo: você adiciona o módulo "Make an HTTP request", define a URL base, escolhe o método (GET, POST, PUT, DELETE), insere headers obrigatórios como <code>Content-Type: application/json</code> e autentica via Header ou Query String. Se você está começando agora, veja primeiro <a href="/make-integromat-o-que-e-como-usar">o que é o Make e como usá-lo</a> para entender o básico de cenários e operações.</p>

<p>Com esse módulo você envia payloads JSON brutos, processa respostas com <code>parseJSON()</code>, trata códigos de status (401, 429, 500) e implementa paginação usando Iterator + Router + Sleep — tudo sem escrever código. A documentação oficial do módulo HTTP no Make detalha cada parâmetro avançado: <a href="https://www.make.com/en/help/modules/http-module" target="_blank" rel="noopener noreferrer">Make HTTP Module Reference</a>.</p>

<h2>Como configurar o módulo HTTP Request no Make (Passo a passo direto)</h2>

<p>Adicione um módulo no cenário, busque por "HTTP" e selecione <strong>Make an HTTP request</strong>. Na aba <strong>General</strong>, preencha a <strong>URL</strong> completa (ex: <code>https://api.exemplo.com/v1/recursos</code>) e escolha o <strong>Método</strong> (GET, POST, PUT, PATCH, DELETE).</p>

<p>Vá para a aba <strong>Headers</strong> e adicione <code>Content-Type: application/json</code> (obrigatório para POST/PUT com JSON) e <code>Accept: application/json</code>. Se a API exigir autenticação simples, insira o Header <code>Authorization: Bearer SEU_TOKEN</code> ou <code>X-API-Key: SUA_CHAVE</code> aqui mesmo.</p>

<p>Na aba <strong>Query String</strong> coloque parâmetros de filtro ou paginação (<code>page=1</code>, <code>limit=50</code>). No <strong>Body</strong> (para POST/PUT), marque <strong>Raw</strong> → <strong>JSON (application/json)</strong> e cole o payload bruto, usando variáveis do Make com <code>{{variavel}}</code>. Salve e rode uma vez para ver o bundle de saída.</p>

<ol>
  <li>Adicione módulo <strong>HTTP > Make an HTTP request</strong>.</li>
  <li>Preencha <strong>URL</strong> e <strong>Método</strong> na aba General.</li>
  <li>Adicione <code>Content-Type: application/json</code> e <code>Accept: application/json</code> em Headers.</li>
  <li>Configure autenticação no Header <code>Authorization</code> ou Query String.</li>
  <li>No Body (POST/PUT), selecione Raw → JSON e insira o payload.</li>
  <li>Execute o módulo sozinho (botão direito → "Run this module only") para validar.</li>
</ol>

<p><strong>Dica de quem usa no dia a dia:</strong> ative a opção <strong>Parse response</strong> nas configurações avançadas do módulo (ícone de engrenagem) para o Make tentar converter JSON automaticamente em collections — economiza um módulo <code>parseJSON()</code> separado.</p>

<h2>Entendendo a anatomia da requisição: URL, Métodos e Headers</h2>

<p>A <strong>Base URL</strong> é o domínio raiz da API (<code>https://api.stripe.com/v1</code>); o <strong>Endpoint</strong> é o caminho do recurso (<code>/customers</code>, <code>/charges</code>). No Make você cola tudo no campo URL ou usa variáveis para separar <code>{{baseUrl}}{{endpoint}}</code> e reaproveitar em vários módulos.</p>

<p>Parâmetros de <strong>Query String</strong> vão após <code>?</code> na URL (<code>?status=active&limit=20</code>). No Make use a aba Query String: ela codifica caracteres especiais automaticamente e evita erros de concatenação manual.</p>

<table>
  <thead>
    <tr>
      <th>Método</th>
      <th>Finalidade</th>
      <th>Body permitido?</th>
      <th>Idempotente?</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>GET</td>
      <td>Ler/listar recursos</td>
      <td>Não (ignorado)</td>
      <td>Sim</td>
    </tr>
    <tr>
      <td>POST</td>
      <td>Criar novo recurso</td>
      <td>Sim</td>
      <td>Não</td>
    </tr>
    <tr>
      <td>PUT</td>
      <td>Substituir recurso inteiro</td>
      <td>Sim</td>
      <td>Sim</td>
    </tr>
    <tr>
      <td>PATCH</td>
      <td>Atualização parcial</td>
      <td>Sim</td>
      <td>Não (geralmente)</td>
    </tr>
    <tr>
      <td>DELETE</td>
      <td>Remover recurso</td>
      <td>Raro</td>
      <td>Sim</td>
    </tr>
  </tbody>
</table>

<p>Headers essenciais em toda chamada REST:</p>
<ul>
  <li><code>Content-Type: application/json</code> — diz ao servidor que o corpo é JSON.</li>
  <li><code>Accept: application/json</code> — pede resposta em JSON (evita HTML de erro).</li>
  <li><code>User-Agent: Make/1.0 (seu-app)</code> — boas APIs bloqueiam User-Agent genérico; identifique seu cenário.</li>
</ul>

<p>Headers <strong>globais</strong> (comuns a todos os módulos HTTP do cenário) você configura em <strong>Scenario settings > HTTP headers</strong>. Headers <strong>por módulo</strong> sobrescrevem os globais — use para tokens específicos de cada API.</p>

<p><strong>Curiosidade técnica:</strong> o Make envia <code>Accept-Encoding: gzip, deflate</code> por padrão; se a API responder comprimida, o Make descomprime transparente antes de entregar o bundle — você não precisa tratar isso.</p>

<h2>Autenticação em APIs: API Key, Bearer Token e OAuth 2.0 no Make</h2>

<p><strong>API Key no Header</strong>: adicione Header <code>X-API-Key: {{variables.minhaChave}}</code>. <strong>API Key na Query String</strong>: use a aba Query String com parâmetro <code>api_key={{variables.minhaChave}}</code> — alguns gateways (ex: Google Maps) exigem assim.</p>

<p><strong>Bearer Token (JWT)</strong>: Header <code>Authorization: Bearer {{variables.accessToken}}</code>. Se o token expira (ex: 1h), crie um módulo HTTP anterior que faça POST no endpoint <code>/oauth/token</code> (grant_type=client_credentials), capture <code>access_token</code> com <code>parseJSON()</code> e guarde em <strong>Set Variable</strong> para o módulo principal usar.</p>

<p>Para <strong>OAuth 2.0 Authorization Code</strong> (apps de usuários finais), o Make tem o módulo nativo <strong>HTTP > Get Access Token</strong> que abre o consentimento, troca code por token e faz refresh automático. Configure <code>Client ID</code>, <code>Client Secret</code>, <code>Auth URI</code>, <code>Token URI</code> e <code>Scope</code> nas credenciais do Make (chave inglesa > Connections).</p>

<p><strong>Segurança:</strong> nunca hardcode segredos no campo URL ou Body. Use <strong>Variables (variáveis de ambiente)</strong> do Make: menu esquerdo > Variables > "Add variable" > tipo "Secret". Referencie com <code>{{variables.nome}}</code> — o valor fica mascarado nos logs e no histórico de execuções.</p>

<ul>
  <li>API Key simples → Header ou Query String + Variable.</li>
  <li>Bearer Token estático → Header Authorization + Variable.</li>
  <li>Bearer Token com expiração → Módulo HTTP de login → parseJSON → Set Variable → módulos seguintes.</li>
  <li>OAuth 2.0 completo → Conexão OAuth nativa do Make (Get Access Token).</li>
</ul>

<p><strong>Pulo do gato:</strong> se a API usa <code>Basic Auth</code> (user:pass em Base64), o Make tem campo nativo "Username" e "Password" na aba General do módulo HTTP — ele monta o Header <code>Authorization: Basic ...</code> automaticamente e esconde a senha nos logs.</p>

<h2>Enviando dados (Body) e processando a resposta (JSON Parse)</h2>

<p>Para POST/PUT, na aba <strong>Body</strong> escolha <strong>Raw</strong> → <strong>JSON (application/json)</strong>. Cole o JSON puro e insira variáveis do Make com sintaxe <code>{{campo}}</code>. Exemplo:</p>

<pre><code>{
  "name": "{{1.nomeCliente}}",
  "email": "{{1.emailCliente}}",
  "metadata": {
    "origem": "make_cenario_123"
  }
}</code></pre>

<p>Se a API espera <code>application/x-www-form-urlencoded</code>, mude para <strong>Form Data</strong> e adicione pares chave-valor. Para upload de arquivos, use <strong>Multipart/form-data</strong>: adicione campo do tipo <strong>File</strong> (source: módulo anterior que baixou o arquivo, ex: Google Drive > Download a File) e campos texto normais.</p>

<p>A resposta vem no bundle de saída do módulo HTTP. Se <strong>Parse response</strong> estiver ligado, o Make entrega collections acessíveis direto no mapeamento (<code>2.data.id</code>, <code>2.data.attributes.status</code>). Se vier string bruta, use a função <code>parseJSON({{2.body}})</code> em um módulo <strong>Tools > Set Variable</strong> ou direto no campo do próximo módulo.</p>

<p>Exemplo prático de mapeamento após <code>parseJSON()</code>:</p>
<ol>
  <li>Módulo HTTP Request (retorna bundle 2).</li>
  <li>Tools > Set Variable: <code>nomeVariavel</code> = <code>parseJSON({{2.body}})</code>.</li>
  <li>Módulo seguinte (ex: Google Sheets > Add Row): mapeie <code>{{3.nomeVariavel.data.id}}</code>, <code>{{3.nomeVariavel.data.email}}</code>.</li>
</ol>

<p>Cada <code>parseJSON()</code> conta como operação. No plano Free (1.000 ops/mês) cenários com muitos loops de parse estouram a cota rápido — veja <a href="/como-automatizar-com-make-de-graca">como automatizar com Make de graça</a> para otimizar operações.</p>

<p><strong>Detalhe que só quem testa na prática sabe:</strong> se a API retorna array direto na raiz (<code>[{"id":1},{"id":2}]</code>) e não objeto (<code>{"data":[...]}</code>), o <code>parseJSON()</code> devolve um <strong>Array</strong>, não Collection. Você precisará de um <strong>Iterator</strong> logo após para processar item a item — o Make não itera Collections automaticamente em campos de mapeamento simples.</p>

<h2>Tratamento de erros e códigos de status HTTP no Make</h2>

<p>No módulo HTTP, clique no ícone de engrenagem → <strong>Error Handling</strong> e escolha: <strong>Continue</strong> (ignora erro e passa bundle vazio), <strong>Rollback</strong> (para o cenário e marca como erro) ou <strong>Custom</strong> (define rota alternativa com Router). Para APIs instáveis, use <strong>Break error handler</strong> + <strong>Sleep</strong> (ex: 60s, 120s, 240s) + <strong>Repeat</strong> (máx. 3 tentativas) — isso implementa backoff exponencial nativo sem código.</p>

<table>
  <thead>
    <tr>
      <th>Código</th>
      <th>Significado</th>
      <th>Ação recomendada no Make</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>400</td>
      <td>Payload inválido / validação</td>
      <td>Corrija o JSON; use <code>parseJSON()</code> no body antes de enviar.</td>
    </tr>
    <tr>
      <td>401</td>
      <td>Token expirado / inválido</td>
      <td>Renove token (módulo de login) → Set Variable → repita.</td>
    </tr>
    <tr>
      <td>403</td>
      <td>Permissão negada</td>
      <td>Verifique escopos do token / IP permitido.</td>
    </tr>
    <tr>
      <td>404</td>
      <td>Endpoint / recurso inexistente</td>
      <td>Filtre com Router: se 404, crie ou pule (ex: CEP não encontrado).</td>
    </tr>
    <tr>
      <td>429</td>
      <td>Rate limit excedido</td>
      <td>Sleep + Repeat com backoff; respeite header <code>Retry-After</code>.</td>
    </tr>
    <tr>
      <td>500/502/503</td>
      <td>Erro do servidor da API</td>
      <td>Break error handler + Sleep exponencial (60s → 120s → 240s).</td>
    </tr>
  </tbody>
</table>

<p>Para ler o código de status no fluxo, mapeie <code>{{2.statusCode}}</code> no Router. Se a API retorna erro no body (<code>{"error":"rate_limit"}</code>), use <code>parseJSON({{2.body}}).error</code> no filtro do Router — mais confiável que só o status code.</p>

<p><strong>Curiosidade de produção:</strong> o Make não segue redirect (301/302/307) automaticamente no módulo HTTP; se a API redireciona, você recebe o HTML da página de login. Ative <strong>Follow redirects</strong> nas configurações avançadas (ícone de engrenagem) ou trate o Location header manualmente.</p>

<h2>HTTP Request vs Webhooks vs Módulos Nativos: quando usar cada um</h2>

<p>Módulos nativos (Google Sheets, Slack, Stripe oficial) dão <strong>manutenção zero</strong> — o Make atualiza endpoints, autenticação e campos quando a API muda. Gatilhos nativos (ex: "Watch Rows") disparam <strong>instantâneos</strong> via webhook interno do Make, sem polling. Use sempre que existirem.</p>

<p>O <strong>HTTP Request</strong> entra quando: a API não tem módulo nativo, você precisa de endpoint privado/legado, ou quer chamar um <code>POST /batch</code> que agrupa 100 operações em 1 call (economiza ops). Flexibilidade total, mas você vira dono da manutenção: se a API muda, seu cenário quebra.</p>

<p><strong>Webhooks</strong> (módulo <strong>Webhooks > Custom Webhook</strong>) servem para <strong>tempo real</strong>: a API externa chama <strong>seu</strong> endpoint Make quando algo acontece (pagamento aprovado, lead criado). Elimina polling de 15 em 15 min do plano Free. Exige que a API suporte registrar URL de callback — nem todas suportam.</p>

<table>
  <thead>
    <tr>
      <th>Critério</th>
      <th>Módulo Nativo</th>
      <th>HTTP Request</th>
      <th>Webhook</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Manutenção</td>
      <td>Zero (Make cuida)</td>
      <td>Sua responsabilidade</td>
      <td>Sua responsabilidade</td>
    </tr>
    <tr>
      <td>Latência</td>
      <td>Instantâneo (trigger)</td>
      <td>Polling (mín. 15 min Free)</td>
      <td>Instantâneo (push)</td>
    </tr>
    <tr>
      <td>Autenticação</td>
      <td>Conexão OAuth nativa</td>
      <td>Manual (Headers/Query)</td>
      <td>Validação manual (HMAC/IP)</td>
    </tr>
    <tr>
      <td>Casos ideais</td>
      <td>Apps populares (Sheets, Gmail, HubSpot)</td>
      <td>APIs privadas, batch, endpoints incomuns</td>
      <td>Eventos assíncronos (pagamentos, formulários)</td>
    </tr>
  </tbody>
</table>

<p>No ecossistema de automação, o Make briga com <a href="/make-vs-zapier-qual-escolher">Zapier</a> (mais caro, menos ops), <a href="/power-automate-o-que-e-quando-usar">Power Automate</a> (forte no Microsoft 365) e <a href="/migrar-do-zapier-para-o-n8n-passo-a-passo">n8n</a> (self-host, código aberto). Escolha pelo stack da empresa, não só pelo preço.</p>

<p><strong>Pulo do gato:</strong> ao criar Webhook no Make, ative <strong>Data structure</strong> (defina JSON esperado) — o Make valida payload antes de entrar no cenário e evita bundles quebrados. Teste com <code>curl -X POST "https://hook.eu1.make.com/SEU_ID" -H "Content-Type: application/json" -d '{"teste":1}'</code> antes de apontar a API real.</p>

<h2>Exemplo prático: Consultando CEP via Brasil API (Grátis e Sem Auth)</h2>

<p>Cenário replicável em 4 módulos, sem credenciais, ideal para testar hoje:</p>

<ol>
  <li><strong>HTTP > Make an HTTP request</strong>: Method GET, URL <code>https://brasilapi.com.br/api/cep/v1/{{1.cep}}</code> (cep vem do trigger ou input manual), Headers: <code>Accept: application/json</code>, Parse response: ON.</li>
  <li><strong>Router</strong>: filtro <code>{{2.statusCode}} = 200</code> → caminho sucesso; <code>{{2.statusCode}} = 404</code> → caminho "CEP não encontrado".</li>
  <li><strong>Tools > Set Variable</strong> (caminho sucesso): <code>enderecoFormatado</code> = <code>{{2.data.street}}, {{2.data.neighborhood}} - {{2.data.city}}/{{2.data.state}}</code>.</li>
  <li><strong>Tools > Set Variable</strong> (caminho 404): <code>erroCep</code> = <code>CEP {{1.cep}} não encontrado na base.</code>.</li>
</ol>

<p><strong>Saída esperada (bundle 2.data):</strong></p>
<pre><code>{
  "cep": "01310-100",
  "state": "SP",
  "city": "São Paulo",
  "neighborhood": "Bela Vista",
  "street": "Avenida Paulista",
  "service": "brasilapi"
}</code></pre>

<p>Configure o trigger inicial como <strong>Tools > Basic trigger > Run once</strong> com parâmetro <code>cep=01310100</code> (só números). Rode o cenário: se der 200, você vê <code>enderecoFormatado</code> no bundle 3; se 404, vê <code>erroCep</code> no bundle 4. Capturas sugeridas: aba General do HTTP (URL com variável), aba Headers, configuração do Router com dois filtros, e bundle de saída do Set Variable.</p>

<p><strong>Detalhe que só quem testa vê:</strong> a Brasil API aceita CEP com ou sem hífen, mas retorna sempre com hífen. Se você passar <code>01310100</code> na URL, funciona; se passar <code>01310-100</code>, também. Valide no seu lado com <code>replace({{1.cep}}; "-"; "")</code> antes de montar a URL para garantir.</p>

<h2>Dicas de performance, paginação e limites do plano gratuito</h2>

<p>Paginação <strong>Offset/Limit</strong> (ex: <code>?page=1&limit=100</code>): use <strong>Iterator</strong> (1..totalPages) → <strong>HTTP Request</strong> (URL com <code>{{page}}</code>) → <strong>Sleep 200ms</strong> → <strong>Array Aggregator</strong> no final. Para <strong>Cursor/Next Token</strong> (ex: Stripe, GitHub): <strong>Repeat</strong> (módulo nativo) → HTTP Request → <strong>Set Variable</strong> guarda <code>next_cursor</code> → condição de parada <code>next_cursor empty</code>.</p>

<p>Otimização real: <strong>agrupe chamadas em batch</strong> sempre que a API oferecer <code>POST /batch</code> ou <code>/bulk</code>. Uma chamada criando 100 contatos gasta 1 operação; 100 chamadas individuais gastam 100 ops. No plano Free (1.000 ops/mês, intervalo mínimo 15 min), isso define se o cenário roda o mês todo ou para no dia 10.</p>

<p><strong>Disable Data Loss</strong> (configuração do cenário) mantém bundles de execuções passadas para reprocessamento manual — útil para debug, mas <strong>incha o banco</strong> e conta como armazenamento. Deixe OFF em produção; ligue só quando for investigar erro específico.</p>

<table>
  <thead>
    <tr>
      <th>Limite Plano Free</th>
      <th>Valor</th>
      <th>Impacto prático</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Operações/mês</td>
      <td>1.000</td>
      <td>~33 ops/dia; 1 cenário com loop de 50 itens = 50 ops/execução.</td>
    </tr>
    <tr>
      <td>Intervalo mínimo</td>
      <td>15 min</td>
      <td>Máx. 96 execuções/dia por cenário agendado.</td>
    </tr>
    <tr>
      <td>Cenários ativos</td>
      <td>Ilimitado</td>
      <td>Só ops contam; pode ter 50 cenários parados.</td>
    </tr>
    <tr>
      <td>Histórico de execuções</td>
      <td>40 dias</td>
      <td>Logs somem após 40 dias; exporte se precisar auditoria.</td>
    </tr>
  </tbody>
</table>

<p>Para comparar custos reais com outras plataformas, veja <a href="/zapier-vale-a-pena-precos-e-limites">Zapier vale a pena: preços e limites</a> — o Make Free entrega mais ops que o Zapier Free (100 tasks/mês) e o plano Core (R$ 54/mês ~ 10k ops) costuma sair mais barato que Zapier Starter (US$ 19,99/mês ~ 750 tasks). A documentação oficial de limites do Make está em <a href="https://www.make.com/en/pricing" target="_blank" rel="noopener noreferrer">Make Pricing & Limits</a>.</p>

<p><strong>Curiosidade de quem monitora ops:</strong> cada <code>parseJSON()</code>, <code>toString()</code>, <code>map()</code> em Tools > Set Variable conta como 1 operação. Um Iterator com 100 itens rodando 3 Set Variables = 300 ops, não 100. Use <strong>Array Aggregator</strong> para processar em lote e depois 1 único Set Variable — economiza 99% das ops de transformação.</p>

<h2 id="faq">Perguntas frequentes sobre Make: como usar o módulo HTTP Request para consumir APIs REST</h2>
<h3>Qual a diferença entre o módulo HTTP Request e um Webhook no Make?</h3><p>O HTTP Request é você quem inicia a chamada (pull/polling) para buscar ou enviar dados a uma API externa. O Webhook é a API externa que avisa o Make em tempo real (push) quando um evento ocorre, eliminando a necessidade de agendamentos.</p>
<h3>Como autenticar com Bearer Token no módulo HTTP Request do Make?</h3><p>Adicione o header Authorization com valor Bearer {{variables.seuToken}} na aba Headers do módulo. Se o token expira, crie um módulo HTTP anterior para renovar no endpoint /oauth/token, capture o access_token com parseJSON() e salve em Set Variable para uso nos módulos seguintes.</p>
<h3>Por que meu HTTP Request no Make retorna erro 401 Unauthorized?</h3><p>Erro 401 significa credenciais inválidas ou ausentes: token expirado, API Key incorreta, header Authorization mal formatado (falta 'Bearer '), ou IP não permitido na whitelist da API. Verifique o token atual, regenere se necessário e confira se o header está exatamente como a API exige.</p>
<h3>Como fazer parse do JSON de resposta no Make?</h3><p>Ative a opção 'Parse response' nas configurações avançadas do módulo (ícone de engrenagem) para o Make converter automaticamente em collections. Se vier string bruta, use a função parseJSON({{bundle.body}}) em um módulo Tools > Set Variable para transformar em objeto acessível.</p>
<h3>Posso usar o módulo HTTP Request para APIs GraphQL no Make?</h3><p>Sim. Faça POST no endpoint GraphQL com Content-Type: application/json e body contendo query e variables: {"query": "query { users { id name } }", "variables": {}}. O Make trata como REST comum; a resposta JSON vem no campo data.</p>
<h3>Qual o limite de execuções do módulo HTTP Request no plano grátis do Make?</h3><p>O plano Free tem 1.000 operações/mês e intervalo mínimo de 15 minutos entre execuções agendadas. Cada chamada HTTP, parseJSON, Iterator ou Set Variable conta como 1 operação; loops consomem ops rapidamente — agrupe em batch e use Array Aggregator para economizar.</p>
<h3>Como enviar arquivos (multipart/form-data) pelo HTTP Request no Make?</h3><p>Na aba Body, selecione Multipart/form-data. Adicione campos do tipo File (source: módulo anterior que fornece o arquivo, ex: Google Drive > Download a File) e campos de texto normais. O Make monta o boundary e headers automaticamente.</p>
<h3>O que significa 'Rate Limit' e como lidar com erro 429 no Make?</h3><p>Rate Limit (erro 429) é a API limitando requisições por tempo. No Make, configure Error Handling > Custom > Break error handler, adicione Sleep (ex: 60s, 120s, 240s) e Repeat (máx. 3 tentativas) para backoff exponencial. Respeite o header Retry-After se a API enviar.</p>

<h2>Domine a integração universal no Make</h2><p>O módulo HTTP Request transforma o Make em uma ferramenta sem fronteiras: com ele, qualquer API REST — pública, privada ou legada — vira bloco de automação nativo, bastando dominar URL, headers, autenticação e tratamento de erros.</p><ul><li>Configure URL, método e headers (Content-Type, Accept, Authorization) na aba General e Headers.</li><li>Use Variables (segredos) para API Keys, Bearer Tokens ou credenciais OAuth 2.0 — nunca hardcode.</li><li>Envie JSON no Body (Raw) e processe a resposta com Parse response nativo ou parseJSON().</li><li>Trate erros 401, 429, 5xx com Error Handling custom: Break + Sleep exponencial + Repeat.</li><li>Prefira módulos nativos para apps conhecidos; use HTTP Request para APIs sem conector, batch ou endpoints customizados.</li><li>No plano Free, agrupe chamadas em batch e otimize ops com Array Aggregator para não estourar as 1.000 ops/mês.</li></ul><p>Pronto para conectar o que quiser? Explore mais tutoriais avançados na <a href="/categoria/make">categoria Make</a> e leve suas automações ao próximo nível.</p>

<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"FAQPage","mainEntity":[{"@type":"Question","name":"Qual a diferença entre o módulo HTTP Request e um Webhook no Make?","acceptedAnswer":{"@type":"Answer","text":"O HTTP Request é você quem inicia a chamada (pull/polling) para buscar ou enviar dados a uma API externa. O Webhook é a API externa que avisa o Make em tempo real (push) quando um evento ocorre, eliminando a necessidade de agendamentos."}},{"@type":"Question","name":"Como autenticar com Bearer Token no módulo HTTP Request do Make?","acceptedAnswer":{"@type":"Answer","text":"Adicione o header Authorization com valor Bearer {{variables.seuToken}} na aba Headers do módulo. Se o token expira, crie um módulo HTTP anterior para renovar no endpoint /oauth/token, capture o access_token com parseJSON() e salve em Set Variable para uso nos módulos seguintes."}},{"@type":"Question","name":"Por que meu HTTP Request no Make retorna erro 401 Unauthorized?","acceptedAnswer":{"@type":"Answer","text":"Erro 401 significa credenciais inválidas ou ausentes: token expirado, API Key incorreta, header Authorization mal formatado (falta 'Bearer '), ou IP não permitido na whitelist da API. Verifique o token atual, regenere se necessário e confira se o header está exatamente como a API exige."}},{"@type":"Question","name":"Como fazer parse do JSON de resposta no Make?","acceptedAnswer":{"@type":"Answer","text":"Ative a opção 'Parse response' nas configurações avançadas do módulo (ícone de engrenagem) para o Make converter automaticamente em collections. Se vier string bruta, use a função parseJSON({{bundle.body}}) em um módulo Tools > Set Variable para transformar em objeto acessível."}},{"@type":"Question","name":"Posso usar o módulo HTTP Request para APIs GraphQL no Make?","acceptedAnswer":{"@type":"Answer","text":"Sim. Faça POST no endpoint GraphQL com Content-Type: application/json e body contendo query e variables: {\"query\": \"query { users { id name } }\", \"variables\": {}}. O Make trata como REST comum; a resposta JSON vem no campo data."}},{"@type":"Question","name":"Qual o limite de execuções do módulo HTTP Request no plano grátis do Make?","acceptedAnswer":{"@type":"Answer","text":"O plano Free tem 1.000 operações/mês e intervalo mínimo de 15 minutos entre execuções agendadas. Cada chamada HTTP, parseJSON, Iterator ou Set Variable conta como 1 operação; loops consomem ops rapidamente — agrupe em batch e use Array Aggregator para economizar."}},{"@type":"Question","name":"Como enviar arquivos (multipart/form-data) pelo HTTP Request no Make?","acceptedAnswer":{"@type":"Answer","text":"Na aba Body, selecione Multipart/form-data. Adicione campos do tipo File (source: módulo anterior que fornece o arquivo, ex: Google Drive > Download a File) e campos de texto normais. O Make monta o boundary e headers automaticamente."}},{"@type":"Question","name":"O que significa 'Rate Limit' e como lidar com erro 429 no Make?","acceptedAnswer":{"@type":"Answer","text":"Rate Limit (erro 429) é a API limitando requisições por tempo. No Make, configure Error Handling > Custom > Break error handler, adicione Sleep (ex: 60s, 120s, 240s) e Repeat (máx. 3 tentativas) para backoff exponencial. Respeite o header Retry-After se a API enviar."}}]},{"@type":"Article","headline":"Make: como usar o módulo HTTP Request para consumir APIs REST","description":"Guia completo: configure URL, headers, autenticação, body JSON, trate erros 401/429/5xx e integre qualquer API REST no Make com exemplos práticos.","author":{"@type":"Organization","name":"Automação.art.br"},"publisher":{"@type":"Organization","name":"Automação.art.br"},"inLanguage":"pt-BR"},{"@type":"HowTo","name":"Como configurar e usar o módulo HTTP Request no Make para consumir APIs REST","description":"Passo a passo para adicionar o módulo, configurar URL, método, headers, autenticação, body JSON, processar resposta e tratar erros no Make.","step":[{"@type":"HowToStep","position":1,"name":"Adicionar o módulo HTTP Request","text":"No cenário, clique em adicionar módulo, busque por 'HTTP' e selecione 'Make an HTTP request'."},{"@type":"HowToStep","position":2,"name":"Configurar URL e Método HTTP","text":"Na aba General, insira a URL completa da API (ex: https://api.exemplo.com/v1/recursos) e escolha o método: GET, POST, PUT, PATCH ou DELETE."},{"@type":"HowToStep","position":3,"name":"Definir Headers obrigatórios","text":"Na aba Headers, adicione Content-Type: application/json e Accept: application/json. Inclua Authorization: Bearer {{variables.token}} ou X-API-Key conforme a API."},{"@type":"HowToStep","position":4,"name":"Configurar Query String e Body","text":"Na aba Query String, adicione parâmetros de filtro ou paginação. Para POST/PUT, na aba Body selecione Raw > JSON e insira o payload com variáveis {{variavel}}."},{"@type":"HowToStep","position":5,"name":"Testar e processar a resposta","text":"Execute o módulo sozinho (botão direito > Run this module only). Ative 'Parse response' nas configurações avançadas ou use parseJSON({{body}}) para acessar os dados nos módulos seguintes."},{"@type":"HowToStep","position":6,"name":"Implementar tratamento de erros","text":"No ícone de engrenagem > Error Handling, escolha Custom. Use Router para filtrar statusCode (401, 429, 500). Para 429/5xx, adicione Break error handler + Sleep exponencial + Repeat (máx. 3 tentativas)."}]}]}</script>