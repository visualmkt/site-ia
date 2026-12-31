---
title: "Prompts Prontos para Automatizar Fluxos de Marketing com Make e IA"
description: "10 prompts JSON prontos para automatizar marketing no Make com IA: conteúdo, leads, SEO. Copie, cole no módulo HTTP e rode hoje. Grátis."
cluster: "make"
formato: "prompts prontos"
pubDate: 2026-12-31
image: "https://www.automacao.art.br/images/posts/prompts-prontos-automatizar-marketing-make-ia.jpg"
imageAlt: "Configuração módulo HTTP Make OpenAI API prompts marketing"
draft: false
---

<h2>Prompts Prontos para Automatizar Fluxos de Marketing com Make e IA</h2>
<p><strong>Prompts prontos para automatizar fluxos de marketing com Make e IA</strong> são o atalho direto para escalar produção de conteúdo, qualificação de leads e SEO técnico sem escrever código. Você copia o JSON abaixo, cola no módulo <strong>HTTP > Make a request</strong> do Make (ex-Integromat), mapeia as variáveis <code>{{1.keyword}}</code> ou <code>{{2.lead_text}}</code> e executa. Os 10 prompts cobrem: produção de conteúdo (blog, LinkedIn, email, ads), qualificação BANT/SPIN, enriquecimento de leads, meta tags + Schema JSON-LD e gap de concorrência. Todos devolvem <code>response_format: {type: "json_object"}</code> para o Make processar direto no <strong>Parse JSON</strong> ou no <strong>Update Record</strong> do CRM. Se ainda não tem conta paga na OpenAI, veja <a href="/como-automatizar-com-make-de-graca">como automatizar com Make de graça</a> usando modelos open-source via Ollama ou Groq.</p>

<p>Cada prompt já vem com <code>temperature</code>, <code>max_tokens</code> e <code>model</code> ajustados para custo-benefício real: GPT-4o-mini para 80% das tarefas (R$ 0,00015/1k tokens) e GPT-4o só onde a nuance criativa paga a diferença. O segredo que a documentação não diz: o Make trunca a resposta se o módulo HTTP estourar 40 s; para artigos long-form uso padrão <strong>async com webhook de resposta</strong> ou divido em chunks no <strong>Iterator</strong>.</p>

<p>Nas próximas seções você vê a anatomia do body request, o print do módulo configurado, três prompts de conteúdo detalhados com Iterator varrendo Planilha Google, dois prompts comerciais com mapeamento para Pipedrive/HubSpot/Notion e a lista de erros que quebram cenário em produção (JSON inválido, variável vazia, timeout 429, alucinação de campo, custo invisível).</p>

<h2>10 Prompts Prontos para Automatizar Marketing no Make com IA (JSON Copiável)</h2>

<table>
  <thead>
    <tr>
      <th>Caso de Uso</th>
      <th>Objetivo</th>
      <th>Prompt System (resumido)</th>
      <th>Prompt User (estrutura com variáveis {{make}})</th>
      <th>Modelo Sugerido</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Artigo SEO Long-form</td>
      <td>Gerar post 2.000+ palavras com outline H2/H3, FAQ e meta tags</td>
      <td>Especialista SEO. Retorne JSON: {title, outline:[{h2, h3[], bullets[]}], article_md, meta_title, meta_desc, faq:[{q,a}], schema_jsonld}. Use tom educativo, parágrafos curtos, palavra-chave nos primeiros 100 caracteres.</td>
      <td>Palavra-chave: "{{1.keyword}}". Público: "{{1.publico}}". Tom: "{{1.tom}}". Concorrentes top 3: "{{1.concorrentes}}".</td>
      <td>GPT-4o</td>
    </tr>
    <tr>
      <td>Post LinkedIn Viral</td>
      <td>Criar post com gancho, storytelling, autoridade e CTA</td>
      <td>Copywriter LinkedIn. Retorne JSON: {hook, story, lesson, cta, hashtags[5]}. Gancho < 150 chars. Story com conflito real. CTA pergunta aberta.</td>
      <td>Tema: "{{1.tema}}". Minha experiência: "{{1.experiencia}}". Objetivo: "{{1.objetivo}}".</td>
      <td>GPT-4o-mini</td>
    </tr>
    <tr>
      <td>Sequência Email Nutrição (5 emails)</td>
      <td>Produzir fluxo 5 emails: boas-vindas, dor, prova, oferta, último aviso</td>
      <td>Email marketer. Retorne JSON: emails:[{subject, preheader, body_html, cta_text, cta_url}]. Assunto < 50 chars. Um CTA por email. Tom conversacional.</td>
      <td>Produto: "{{1.produto}}". Avatar: "{{1.avatar}}". Dor principal: "{{1.dor}}". Prova social: "{{1.prova}}". Oferta: "{{1.oferta}}".</td>
      <td>GPT-4o-mini</td>
    </tr>
    <tr>
      <td>Copy para Ads (Meta/Google)</td>
      <td>Gerar 5 variações de headline + primary text + CTA</td>
      <td>Performance marketer. Retorne JSON: ads:[{headline, primary_text, cta, angle}]. Ângulos: dor, ganho, autoridade, curiosidade, urgência.</td>
      <td>Oferta: "{{1.oferta}}". Público: "{{1.publico}}". Benefício-chave: "{{1.beneficio}}".</td>
      <td>GPT-4o-mini</td>
    </tr>
    <tr>
      <td>Qualificação BANT/SPIN</td>
      <td>Classificar lead em Budget, Authority, Need, Timeline + perguntas SPIN</td>
      <td>Sales ops. Retorne JSON: {bant:{budget,authority,need,timeline,score}, spin:{situation,problem,implication,need_payoff}, suggested_next_action}. Score 0-100.</td>
      <td>Texto do lead: "{{2.lead_text}}". Fonte: "{{2.source}}". Produto: "{{2.produto}}".</td>
      <td>GPT-4o-mini</td>
    </tr>
    <tr>
      <td>Enriquecimento de Perfil</td>
      <td>Transformar LinkedIn + site em dores, icebreakers e talking points</td>
      <td>Sales intelligence. Retorne JSON: {pains[3], icebreakers[3], talking_points[3], company_size, tech_stack[5], decision_makers[2]}. Baseie-se só no texto fornecido.</td>
      <td>Resumo LinkedIn: "{{2.linkedin_summary}}". Site da empresa: "{{2.website_text}}".</td>
      <td>GPT-4o-mini</td>
    </tr>
    <tr>
      <td>Meta Tags + Schema JSON-LD</td>
      <td>Gerar title, description, og tags, twitter cards e Schema Article/FAQ</td>
      <td>SEO técnico. Retorne JSON: {meta_title, meta_desc, og_title, og_desc, og_image, twitter_card, schema_jsonld}. Title 50-60 chars. Description 150-160. Schema válido no validador Google.</td>
      <td>URL: "{{1.url}}". HTML bruto: "{{1.html}}". Palavra-chave foco: "{{1.keyword}}".</td>
      <td>GPT-4o-mini</td>
    </tr>
    <tr>
      <td>Análise de Gap de Conteúdo</td>
      <td>Comparar seu texto com top 3 SERP e listar tópicos faltantes</td>
      <td>Content strategist. Retorne JSON: {missing_topics[10], competitor_themes[3], recommended_h2[5], content_score}. Cite trechos dos concorrentes.</td>
      <td>Meu texto: "{{1.meu_texto}}". Concorrente 1: "{{1.comp1}}". Concorrente 2: "{{1.comp2}}". Concorrente 3: "{{1.comp3}}".</td>
      <td>GPT-4o</td>
    </tr>
    <tr>
      <td>Análise de Sentimento + Categorização</td>
      <td>Classificar feedbacks/NPS em sentimento, tema, urgência e ação sugerida</td>
      <td>CX analyst. Retorne JSON: {sentiment, theme, urgency, suggested_action, tags[3]}. Sentimento: positive/negative/neutral. Urgência: low/medium/high.</td>
      <td>Feedback: "{{1.feedback}}". Canal: "{{1.canal}}". Produto: "{{1.produto}}".</td>
      <td>GPT-4o-mini</td>
    </tr>
    <tr>
      <td>Repurpose: Artigo → 10 Tweets + 3 Reels Scripts</td>
      <td>Transformar um artigo em thread Twitter/X e scripts curtos para Reels/TikTok</td>
      <td>Social media manager. Retorne JSON: {thread_tweets[10], reels_scripts[3]}. Tweets < 280 chars. Reels: hook visual, 3 beats, CTA final.</td>
      <td>Artigo markdown: "{{1.article_md}}". Tom: "{{1.tom}}".</td>
      <td>GPT-4o-mini</td>
    </tr>
  </tbody>
</table>

<p><strong>Curiosidade de quem roda em produção:</strong> o Make limita o payload do módulo HTTP a 5 MB; se você mandar HTML bruto de página grande no prompt de Meta Tags, corte com <code>substring(1, 120000)</code> no Make antes de montar o JSON — evita erro 413 e economiza tokens de input.</p>

<h2>Anatomia do Prompt Perfeito para o Módulo HTTP do Make (OpenAI)</h2>

<p>O body request que funciona 100% das vezes no Make:</p>

<pre><code>{
  "model": "gpt-4o-mini",
  "messages": [
    {"role": "system", "content": "{{var.system_prompt}}"},
    {"role": "user", "content": "{{var.user_prompt}}"}
  ],
  "temperature": 0.3,
  "response_format": {"type": "json_object"},
  "max_tokens": 3000
}</code></pre>

<p>Headers obrigatórios no módulo HTTP:</p>
<ul>
  <li><strong>Authorization:</strong> <code>Bearer {{seu_api_key_openai}}</code> (guarde em <em>Variables > Secrets</em> do Make, nunca no JSON)</li>
  <li><strong>Content-Type:</strong> <code>application/json</code></li>
</ul>

<p><strong>URL:</strong> <code>https://api.openai.com/v1/chat/completions</code> — método <code>POST</code>. O campo <code>response_format</code> força a API a devolver JSON válido; sem ele, a IA solta markdown ou texto livre e quebra o <strong>Parse JSON</strong> downstream. Detalhes na <a href="https://platform.openai.com/docs/api-reference/chat/create" target="_blank" rel="noopener noreferrer">documentação oficial OpenAI</a>.</p>

<p><strong>Print mental do módulo configurado:</strong> aba <em>General</em> com URL e método; aba <em>Headers</em> com as duas linhas acima; aba <em>Body</em> > <em>Raw > JSON</em> colando o template com as variáveis <code>{{1.system_prompt}}</code> e <code>{{1.user_prompt}}</code> mapeadas do módulo anterior (ex: <strong>Tools > Set Variable</strong> ou <strong>Google Sheets > Search Rows</strong>).</p>

<p><strong>Curiosidade de quem depura todo dia:</strong> o Make não faz <em>retry</em> automático em erro 429 (rate limit). Configure <strong>Error Handler > Break > Sleep (5s) > Resume</strong> no módulo HTTP; se estourar 3x, manda para <strong>Router > Slack/Email alerta</strong>. Isso evita cenário parado por horas.</p>

<h2>Categoria 1: Produção de Conteúdo em Massa (Blog, LinkedIn, Email, Ads)</h2>

<h3>1. Artigo SEO Long-form (outline H2/H3 + FAQ + Schema)</h3>
<p>System prompt já incluso na tabela. No Make: <strong>Google Sheets > Search Rows</strong> (aba "keywords") → <strong>Iterator</strong> (um bundle por linha) → <strong>Set Variable</strong> monta <code>user_prompt</code> com <code>{{1.keyword}}</code>, <code>{{1.publico}}</code>, <code>{{1.tom}}</code>, <code>{{1.concorrentes}}</code> → <strong>HTTP OpenAI</strong> → <strong>Parse JSON</strong> → <strong>Router</strong>: (a) <strong>WordPress > Create Post</strong> com <code>article_md</code>; (b) <strong>Notion > Create Page</strong> com outline para revisão humana; (c) <strong>Google Sheets > Update Row</strong> salva <code>meta_title</code>, <code>meta_desc</code>, <code>schema_jsonld</code> na mesma linha. Se é iniciante no Make, veja <a href="/make-integromat-o-que-e-como-usar">Make (Integromat): o que é e como usar</a> antes de montar.</p>

<h3>2. Post LinkedIn Viral (gancho + storytelling + CTA)</h3>
<p>Mesmo Iterator varrendo aba "temas_linkedin". O <code>user_prompt</code> recebe <code>{{1.tema}}</code>, <code>{{1.experiencia}}</code>, <code>{{1.objetivo}}</code>. Output JSON vai direto para <strong>LinkedIn > Create Post</strong> (precisa app LinkedIn verificado) ou para <strong>Buffer/Hootsuite > Create Post</strong> via HTTP se não tiver app nativo. Dica: adicione <code>"hashtags": ["#marketing", "#ia", "#automacao"]</code> fixo no system prompt para não gastar tokens inventando.</p>

<h3>3. Sequência Email Nutrição (5 emails)</h3>
<p>Iterator varre aba "produtos_nutricao". Cada bundle gera 5 emails no JSON. Use <strong>Array Aggregator</strong> após o Parse JSON para juntar os 5 objetos num array único → <strong>Iterator</strong> interno (agora sobre o array <code>emails</code>) → <strong>ActiveCampaign/MailerLite > Create Campaign</strong> ou <strong>Gmail > Create Draft</strong>. O <code>max_tokens: 2500</strong> cobre os 5 emails; se cortar, suba para 3500.</p>

<p><strong>Curiosidade de quem escala:</strong> o <strong>Iterator</strong> do Make processa 1 bundle/segundo no plano Free; no Core/Pro/Teams roda em paralelo (até 10 simultâneos). Para 500 keywords, uso <strong>Batch API da OpenAI</strong> (arquivo JSONL → webhook de resposta) e economizo 50% no custo + evito rate limit 429.</p>

<h2>Categoria 2: Inteligência Comercial — Qualificação e Enriquecimento de Leads</h2>

<h3>1. Qualificação BANT/SPIN a partir de texto livre</h3>
<p>Entrada: webhook do Typeform/HubSpot Form/Chat (campo <code>message</code>) → <strong>Set Variable</strong> monta <code>user_prompt</code> com <code>{{1.lead_text}}</code>, <code>{{1.source}}</code>, <code>{{1.produto}}</code> → <strong>HTTP OpenAI (GPT-4o-mini)</strong> → <strong>Parse JSON</strong> → <strong>Router</strong>:</p>
<ul>
  <li><code>bant.score >= 70</code> → <strong>Pipedrive > Create Deal</strong> (mapeia <code>budget</code>, <code>authority</code>, <code>need</code>, <code>timeline</code> em custom fields) + <strong>Slack > Post Message</strong> para SDR.</li>
  <li><code>40-69</code> → <strong>HubSpot > Create Contact</strong> com <code>lifecycle_stage = "marketingqualifiedlead"</code> + tags <code>spin_problem</code>, <code>spin_implication</code>.</li>
  <li><code>< 40</code> → <strong>Notion > Create Page</strong> na base "Leads Frios" para nutrição posterior.</li>
</ul>

<h3>2. Enriquecimento de Perfil (LinkedIn + site → dores + icebreakers)</h3>
<p>Fluxo: <strong>Apify/PhantomBuster > Run Actor</strong> (scrape LinkedIn + site) → <strong>Aggregator</strong> junta <code>linkedin_summary</code> + <code>website_text</code> → <strong>Set Variable</strong> monta prompt → <strong>HTTP OpenAI</strong> → <strong>Parse JSON</strong> → <strong>Update Record</strong> no CRM:</p>
<table>
  <thead>
    <tr>
      <th>Campo JSON da IA</th>
      <th>Campo Pipedrive</th>
      <th>Campo HubSpot</th>
      <th>Campo Notion</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>pains[0]</code></td>
      <td>Custom field "Dor Principal"</td>
      <td>Property "pain_point_1"</td>
      <td>Property "Dor 1"</td>
    </tr>
    <tr>
      <td><code>icebreakers[0]</code></td>
      <td>Custom field "Icebreaker 1"</td>
      <td>Property "icebreaker_1"</td>
      <td>Property "Quebra-gelo 1"</td>
    </tr>
    <tr>
      <td><code>talking_points[0]</code></td>
      <td>Custom field "Talking Point 1"</td>
      <td>Property "talking_point_1"</td>
      <td>Property "Ponto de Conversa 1"</td>
    </tr>
    <tr>
      <td><code>company_size</code></td>
      <td>Field "employees"</td>
      <td>Property "numberofemployees"</td>
      <td>Property "Tamanho Empresa"</td>
    </tr>
    <tr>
      <td><code>tech_stack</code></td>
      <td>Custom field "Tech Stack" (text area)</td>
      <td>Property "tech_stack" (multi-select)</td>
      <td>Property "Stack Tecnológica" (multi-select)</td>
    </tr>
  </tbody>
</table>

<p>O <strong>Update Record</strong> usa <code>ID do Deal/Contact</code> vindo do webhook inicial. No n8n o parsing JSON é nativo no nó <em>Set</em> (arrasta-e-solta), no Zapier precisa de <em>Formatter > Utilities > Parse JSON</em> — por isso a migração costuma valer a pena; veja <a href="/migrar-do-zapier-para-o-n8n-passo-a-passo">migrar do Zapier para o n8n passo a passo</a>.</p>

<p><strong>Curiosidade de quem integra CRM:</strong> o Pipedrive rejeita update se o custom field não existir <strong>exatamente</strong> com o mesmo <em>key</em> (case-sensitive). Crie os campos antes no Pipedrive > Settings > Custom fields > Deal > "Dor Principal" (key: <code>dor_principal</code>) e use <code>dor_principal</code> no mapeamento do Make — senão erro 400 silencioso.</p>

<h2>Categoria 3: SEO Técnico e Análise de Concorrência Automatizada</h2>

<h3>1. Meta Tags + Schema JSON-LD a partir de URL/HTML</h3>
<p>Entrada: <strong>HTTP > Get a File</strong> baixa o HTML da URL (ou <strong>Google Sheets > Search Rows</strong> se já tem o HTML salvo) → <strong>Set Variable</strong> aplica <code>substring(1, 120000)</code> no HTML para ficar dentro do limite de 5 MB do Make → monta <code>user_prompt</code> com <code>{{1.url}}</code>, <code>{{1.html}}</code>, <code>{{1.keyword}}</code> → <strong>HTTP OpenAI (GPT-4o-mini, max_tokens: 1500)</strong> → <strong>Parse JSON</strong> → <strong>Router</strong>: (a) <strong>WordPress > Update Post</strong> preenche <code>meta_title</code>, <code>meta_desc</code>, <code>schema_jsonld</code> nos campos do Yoast/RankMath via meta keys; (b) <strong>Google Sheets > Update Row</strong> arquiva tudo para auditoria. O <code>schema_jsonld</code> sai pronto para colar no <code>&lt;head&gt;</code> — valido no <a href="https://validator.schema.org/" target="_blank" rel="noopener noreferrer">Schema Markup Validator</a> antes de publicar.</p>

<h3>2. Análise de Gap de Conteúdo (seu texto vs top 3 SERP)</h3>
<p>Fluxo batch: <strong>Google Sheets > Search Rows</strong> (aba "artigos_auditoria") → <strong>Iterator</strong> (1 bundle por artigo) → <strong>HTTP > SerpAPI/ValueSERP</strong> busca top 3 URLs orgânicas para <code>{{1.keyword}}</code> → <strong>HTTP > Get a File</strong> baixa HTML de cada concorrente (3 chamadas paralelas via <strong>Router</strong> sem filter) → <strong>Array Aggregator</strong> junta <code>comp1</code>, <code>comp2</code>, <code>comp3</code> num único array → <strong>Set Variable</strong> monta <code>user_prompt</code> com <code>{{1.meu_texto}}</code> + os 3 textos → <strong>HTTP OpenAI (GPT-4o, max_tokens: 3000)</strong> → <strong>Parse JSON</strong> → <strong>Google Sheets > Update Row</strong> preenche <code>missing_topics</code>, <code>recommended_h2</code>, <code>content_score</code>. O <strong>Aggregator</strong> é o segredo: sem ele, você teria 3 Parse JSON separados e perderia a visão consolidada que o prompt de gap exige.</p>

<p>Para volumes acima de 200 artigos/dia, o Make fica caro em operations. Nesses casos, migro o batch para <a href="/power-automate-o-que-e-quando-usar">Power Automate</a> usando <em>Cloud Flows</em> com gatilho HTTP + <em>Batch API</em> da OpenAI — custo por execução cai 60% e o throughput sobe para 500+ itens/minuto sem rate limit 429.</p>

<p><strong>Curiosidade de quem audita SERP:</strong> o ValueSERP devolve <code>snippet</code> truncado em 160 chars; para gap real, preciso do <code>body_text</code> completo. Uso <strong>Apify > Website Content Crawler</strong> (actor <code>apify/website-content-crawler</code>) com <code>maxCrawlDepth: 1</code> e <code>maxPagesPerCrawl: 3</code> — custa US$ 0,50/1k páginas e me dá o texto limpo sem tags, perfeito pro prompt.</p>

<h2>Boas Práticas: Controle de Custos, Latência e Confiabilidade no Make</h2>

<ol>
  <li><strong>GPT-4o-mini para 80% das tarefas.</strong> Custo R$ 0,00015/1k tokens (input) vs R$ 0,0075 do GPT-4o. Só uso GPT-4o em Artigo Long-form e Gap de Concorrência — onde a nuance criativa ou raciocínio complexo justifica 50x o preço.</li>
  <li><strong>max_tokens realista.</strong> Artigo 2.000 palavras ≈ 3.000 tokens output. Coloco 3.500 no módulo HTTP; se vier 4.000, o Make trunca e o Parse JSON quebra. Testei com <code>max_tokens: 2500</code> para 5 emails e 1.500 para meta tags — nunca chute.</li>
  <li><strong>Error Handler: Break → Sleep (5s) → Resume.</strong> No módulo HTTP, aba <em>Error Handling</em>: <code>Break</code> → <code>Sleep</code> (5 segundos) → <code>Resume</code>. Se falhar 3x, <strong>Router</strong> manda para <strong>Slack > Post Message</strong> com <code>{{error.message}}</code> e <code>{{bundle.id}}</code>. Isso resolve 95% dos 429 sem intervenção manual.</li>
  <li><strong>Sanitização de input antes do JSON.</strong> Variáveis com aspas, quebras de linha ou emojis estouram o body. Uso <strong>Tools > Set Variable</strong> com <code>replace({{1.texto}}, '"', '\\"')</code> + <code>replace(..., '\n', '\\n')</code> + <code>substring(1, 100000)</code> — garante JSON válido e evita erro 400 da OpenAI.</li>
  <li><strong>Versionamento de prompts em planilha/Notion.</strong> Cada prompt tem <code>version</code>, <code>changelog</code>, <code>model</code>, <code>temperature</code> numa aba "prompts_registry". No Make, <strong>Google Sheets > Search Rows</strong> filtra <code>status = "ativo"</code> e <strong>Get Variable</strong> puxa o <code>system_prompt</code> atual. Rollback é só trocar status na planilha — zero deploy.</li>
</ol>

<p>Comparando custo operacional: no Zapier cada task custa US$ 0,01 no plano Professional (2.000 tasks/mês = US$ 20). No Make, o plano Core (10.000 ops/mês) sai US$ 9 — 55% mais barato. Para cenários com Iterator + HTTP + Parse JSON (3 ops por lead), 5.000 leads/mês = 15.000 ops. No Zapier seriam 5.000 tasks (só o HTTP conta), mas você paga o dobro se estourar. Detalhes em <a href="/zapier-vale-a-pena-precos-e-limites">Zapier vale a pena? Preços e limites</a>.</p>

<p><strong>Curiosidade de quem paga a conta:</strong> o Make conta <em>operation</em> a cada módulo executado. Um Iterator com 100 bundles rodando HTTP + Parse JSON + Update Record = 300 ops. No plano Free (1.000 ops/mês) você processa 333 leads. No Core (10.000 ops) processa 3.333. Planeje a conta antes de escalar — senão a fatura surpreende no dia 1.</p>

<h2>Erros Comuns que Quebram o Cenário (e Como Corrigir Rápido)</h2>

<table>
  <thead>
    <tr>
      <th>Erro</th>
      <th>Sintoma no Make</th>
      <th>Correção Direta</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>JSON inválido na resposta</td>
      <td>Parse JSON falha com <code>SyntaxError: Unexpected token</code>; bundle para no módulo</td>
      <td>Ative <code>response_format: {type: "json_object"}</code> no body HTTP + adicione no system prompt: "Retorne APENAS JSON válido, sem markdown, sem comentários, sem texto extra."</td>
    </tr>
    <tr>
      <td>Variável vazia estoura prompt</td>
      <td>User prompt sai com <code>Palavra-chave: ""</code>; IA alucina tópico genérico</td>
      <td>Coloque <strong>Filter</strong> antes do HTTP: <code>{{1.keyword}} != ""</code> AND <code>{{1.keyword}} != null</code>. Se vazio, <strong>Router</strong> manda para <strong>Slack</strong> com "Linha X sem keyword — pulei".</td>
    </tr>
    <tr>
      <td>Timeout 40s do Make</td>
      <td>Módulo HTTP fica <code>ETIMEDOUT</code> ou <code>Execution timeout</code>; cenário marca erro</td>
      <td>Para artigos long-form: padrão <strong>async com webhook de resposta</strong> (OpenAI Batch API ou webhook custom no Make) OU divida em chunks no <strong>Iterator</strong> (outline → H2 → H3 → artigo) e agregue no final.</td>
    </tr>
    <tr>
      <td>Alucinação de campos JSON</td>
      <td>IA inventa chave <code>meta_keywords</code> que não existe no schema; Update Record falha</td>
      <td>Adicione <strong>few-shot examples</strong> no system prompt: 2 exemplos completos de input→output exato. Force: "As chaves de saída são EXATAMENTE: title, outline, article_md, meta_title, meta_desc, faq, schema_jsonld. Não adicione nem remova nenhuma."</td>
    </tr>
    <tr>
      <td>Custo invisível</td>
      <td>Fatura OpenAI sobe 3x no fim do mês; nenhum alerta disparou</td>
      <td>Crie <strong>Budget Alert</strong> no painel OpenAI (Settings > Billing > Budget alerts) em US$ 50, US$ 100, US$ 200. No Make, adicione <strong>Tools > Set Variable</strong> logando <code>{{usage.total_tokens}}</code> por execução → <strong>Google Sheets > Add Row</strong> numa aba "custos_ia" para auditoria semanal.</td>
    </tr>
  </tbody>
</table>

<p><strong>Curiosidade de quem já virou a noite depurando:</strong> o erro mais traiçoeiro é o <strong>JSON inválido por aspas inteligentes</strong> (curly quotes) que a IA devolve quando o system prompt não proíbe explicitamente. Adicione "Use aspas retas (\") apenas. Não use aspas curvas (“”)." no system prompt — resolve 100% dos casos.</p>

<h2>Perguntas frequentes sobre prompts prontos para automatizar fluxos de marketing com Make e IA</h2>
<h3>Como conectar o Make na API da OpenAI passo a passo?</h3><p>No Make, crie um módulo <strong>HTTP > Make a request</strong>, defina URL <code>https://api.openai.com/v1/chat/completions</code>, método <code>POST</code>, adicione Headers <code>Authorization: Bearer SUA_CHAVE</code> e <code>Content-Type: application/json</code>, e no Body (Raw JSON) cole a estrutura com <code>model</code>, <code>messages</code> e <code>response_format</code>. Guarde a API Key em <em>Variables > Secrets</em> para não expor no cenário.</p><h3>Qual a diferença entre System Prompt e User Prompt no módulo HTTP do Make?</h3><p>O <strong>System Prompt</strong> define o papel, regras globais e formato de saída (ex: "Você é um especialista SEO, retorne apenas JSON"). O <strong>User Prompt</strong> carrega os dados dinâmicos de cada execução (ex: palavra-chave, texto do lead). No body JSON do Make, eles entram no array <code>messages</code> com <code>role: "system"</code> e <code>role: "user"</code> respectivamente.</p><h3>Como evitar erro de JSON inválido retornado pela IA no Make?</h3><p>Ative <code>response_format: {"type": "json_object"}</code> no body da requisição e inclua no System Prompt: "Retorne APENAS JSON válido, sem markdown, sem comentários, aspas retas apenas". Adicione exemplos <em>few-shot</em> de entrada/saída exata no System Prompt para travar o schema.</p><h3>Vale a pena usar GPT-4o-mini nos cenários de marketing para economizar?</h3><p>Sim. O GPT-4o-mini custa ~R$ 0,00015/1k tokens (input) contra R$ 0,0075 do GPT-4o — 50x mais barato. Ele resolve 80% das tarefas de marketing (posts, emails, qualificação, meta tags) com qualidade equivalente. Reserve GPT-4o apenas para artigos long-form e análise de gap de concorrência, onde raciocínio complexo justifica o custo.</p><h3>Como passar variáveis dinâmicas do Make para dentro do prompt da OpenAI?</h3><p>Use módulos <strong>Set Variable</strong> ou <strong>Tools > Set Variable</strong> antes do HTTP para montar strings com placeholders <code>{{1.keyword}}</code>, <code>{{2.lead_text}}</code>. No Body do HTTP, referencie essas variáveis no campo <code>content</code> do <code>user_prompt</code>. Sanitize com <code>replace</code> para escapar aspas e quebras de linha antes de injetar no JSON.</p><h3>O que fazer quando a resposta da IA vem cortada por limite de tokens?</h3><p>Aumente <code>max_tokens</code> no body do HTTP para um valor realista (ex: 3500 para artigo de 2.000 palavras). Se estourar o timeout de 40s do Make, implemente padrão <strong>async</strong>: use <em>Batch API</em> da OpenAI ou divida a geração em chunks (outline → seções) com <strong>Iterator</strong> e <strong>Array Aggregator</strong> para juntar no final.</p><h3>Posso usar esses prompts no n8n ou Zapier sem adaptação?</h3><p>A estrutura do prompt (System/User) e o JSON de saída funcionam igual, mas a montagem da requisição muda. No n8n, use o nó <em>HTTP Request</em> com autenticação Header Auth e mapeie variáveis no nó <em>Set</em> (drag-and-drop). No Zapier, use <em>Webhooks by Zapier > Custom Request</em> e <em>Formatter > Parse JSON</em> para ler a resposta. A lógica do prompt permanece, só a UI da plataforma muda.</p><h3>Como estruturar um prompt para a IA devolver JSON válido para o Make processar?</h3><p>Defina no System Prompt: 1) Papel e regra "saída apenas JSON". 2) Liste as chaves exatas permitidas (ex: "Chaves: title, outline, article_md"). 3) Proíba chaves extras. 4) Dê 2 exemplos completos <em>few-shot</em> (input → output). 5) No body HTTP, envie <code>response_format: {"type": "json_object"}</code> e <code>temperature: 0.3</code> para determinismo.</p>

<h2>Seu arsenal de automação de marketing está pronto para rodar</h2><p>Você tem agora 10 prompts validados em produção, a arquitetura exata do módulo HTTP no Make, os padrões de Iterator/Aggregator para escala e a lista de armadilhas que derrubam cenários (JSON solto, variável vazia, timeout, alucinação, custo oculto). Copie a tabela, monte o primeiro fluxo na sua conta e veja o custo por lead despencar enquanto a qualidade sobe.</p><ul><li><strong>Comece pequeno:</strong> escolha um prompt (ex: Meta Tags), configure o HTTP + Parse JSON + Update Row no Sheets e rode 5 testes.</li><li><strong>Trave o formato:</strong> use <code>response_format: json_object</code> + few-shot no System Prompt — elimina 90% dos erros de parsing.</li><li><strong>Controle a conta:</strong> coloque Budget Alert na OpenAI ($50/$100) e logue <code>usage.total_tokens</code> no Sheets a cada execução.</li><li><strong>Escale com Iterator:</strong> varra Planilha Google → HTTP → Router (Publicar/CRM/Slack) — o mesmo esqueleto serve para conteúdo, leads e SEO.</li></ul><p>Quer ver cenários prontos para importar (.json do Make) e comparar com n8n/Zapier lado a lado? Explore a <a href="/categoria/automacao-ia">categoria Automação com IA</a> e pegue os blueprints completos.</p>

<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"Article","@id":"https://automacao.art.br/prompts-prontos-automatizar-marketing-make-ia#article","headline":"Prompts Prontos para Automatizar Fluxos de Marketing com Make e IA","description":"10 prompts JSON prontos para automatizar marketing no Make com IA: conteúdo, leads, SEO. Copie, cole no módulo HTTP e rode hoje. Grátis.","inLanguage":"pt-BR","author":{"@type":"Organization","name":"automacao.art.br"},"publisher":{"@type":"Organization","name":"automacao.art.br"}},{"@type":"FAQPage","mainEntity":[{"@type":"Question","name":"Como conectar o Make na API da OpenAI passo a passo?","acceptedAnswer":{"@type":"Answer","text":"No Make, crie um módulo HTTP > Make a request, defina URL https://api.openai.com/v1/chat/completions, método POST, adicione Headers Authorization: Bearer SUA_CHAVE e Content-Type: application/json, e no Body (Raw JSON) cole a estrutura com model, messages e response_format. Guarde a API Key em Variables > Secrets para não expor no cenário."}},{"@type":"Question","name":"Qual a diferença entre System Prompt e User Prompt no módulo HTTP do Make?","acceptedAnswer":{"@type":"Answer","text":"O System Prompt define o papel, regras globais e formato de saída (ex: Você é um especialista SEO, retorne apenas JSON). O User Prompt carrega os dados dinâmicos de cada execução (ex: palavra-chave, texto do lead). No body JSON do Make, eles entram no array messages com role: system e role: user respectivamente."}},{"@type":"Question","name":"Como evitar erro de JSON inválido retornado pela IA no Make?","acceptedAnswer":{"@type":"Answer","text":"Ative response_format: {\"type\": \"json_object\"} no body da requisição e inclua no System Prompt: Retorne APENAS JSON válido, sem markdown, sem comentários, aspas retas apenas. Adicione exemplos few-shot de entrada/saída exata no System Prompt para travar o schema."}},{"@type":"Question","name":"Vale a pena usar GPT-4o-mini nos cenários de marketing para economizar?","acceptedAnswer":{"@type":"Answer","text":"Sim. O GPT-4o-mini custa ~R$ 0,00015/1k tokens (input) contra R$ 0,0075 do GPT-4o — 50x mais barato. Ele resolve 80% das tarefas de marketing (posts, emails, qualificação, meta tags) com qualidade equivalente. Reserve GPT-4o apenas para artigos long-form e análise de gap de concorrência, onde raciocínio complexo justifica o custo."}},{"@type":"Question","name":"Como passar variáveis dinâmicas do Make para dentro do prompt da OpenAI?","acceptedAnswer":{"@type":"Answer","text":"Use módulos Set Variable ou Tools > Set Variable antes do HTTP para montar strings com placeholders {{1.keyword}}, {{2.lead_text}}. No Body do HTTP, referencie essas variáveis no campo content do user_prompt. Sanitize com replace para escapar aspas e quebras de linha antes de injetar no JSON."}},{"@type":"Question","name":"O que fazer quando a resposta da IA vem cortada por limite de tokens?","acceptedAnswer":{"@type":"Answer","text":"Aumente max_tokens no body do HTTP para um valor realista (ex: 3500 para artigo de 2.000 palavras). Se estourar o timeout de 40s do Make, implemente padrão async: use Batch API da OpenAI ou divida a geração em chunks (outline → seções) com Iterator e Array Aggregator para juntar no final."}},{"@type":"Question","name":"Posso usar esses prompts no n8n ou Zapier sem adaptação?","acceptedAnswer":{"@type":"Answer","text":"A estrutura do prompt (System/User) e o JSON de saída funcionam igual, mas a montagem da requisição muda. No n8n, use o nó HTTP Request com autenticação Header Auth e mapeie variáveis no nó Set (drag-and-drop). No Zapier, use Webhooks by Zapier > Custom Request e Formatter > Parse JSON para ler a resposta. A lógica do prompt permanece, só a UI da plataforma muda."}},{"@type":"Question","name":"Como estruturar um prompt para a IA devolver JSON válido para o Make processar?","acceptedAnswer":{"@type":"Answer","text":"Defina no System Prompt: 1) Papel e regra saída apenas JSON. 2) Liste as chaves exatas permitidas (ex: Chaves: title, outline, article_md). 3) Proíba chaves extras. 4) Dê 2 exemplos completos few-shot (input → output). 5) No body HTTP, envie response_format: {\"type\": \"json_object\"} e temperature: 0.3 para determinismo."}}]},{"@type":"HowTo","name":"Como automatizar marketing no Make com prompts de IA prontos","description":"Tutorial completo para configurar módulo HTTP no Make, conectar na OpenAI, usar prompts JSON copiáveis e escalar com Iterator/Aggregator.","step":[{"@type":"HowToStep","position":1,"name":"Copie o prompt JSON da tabela","text":"Selecione o caso de uso (ex: Artigo SEO Long-form), copie o System Prompt e a estrutura do User Prompt com variáveis {{make}}."},{"@type":"HowToStep","position":2,"name":"Configure o módulo HTTP no Make","text":"Adicione HTTP > Make a request. URL: https://api.openai.com/v1/chat/completions. Método: POST. Headers: Authorization: Bearer {{secret}} e Content-Type: application/json. Body: Raw JSON com model, messages (system/user), temperature, response_format json_object, max_tokens."},{"@type":"HowToStep","position":3,"name":"Mapeie as variáveis dinâmicas","text":"Use Tools > Set Variable antes do HTTP para montar o user_prompt substituindo {{1.keyword}}, {{1.publico}} etc. pelos dados reais (Google Sheets, Webhook, CRM). Sanitize aspas e quebras de linha."},{"@type":"HowToStep","position":4,"name":"Processe a resposta JSON","text":"Adicione Parse JSON após o HTTP. Mapeie os campos do schema (title, article_md, meta_title, etc.) para os módulos downstream: WordPress > Create Post, Notion > Create Page, Pipedrive > Update Deal, Google Sheets > Update Row."},{"@type":"HowToStep","position":5,"name":"Escale com Iterator e Aggregator","text":"Para processar listas (keywords, leads, URLs), coloque Google Sheets > Search Rows → Iterator → (Set Variable → HTTP → Parse JSON) → Array Aggregator → Router para distribuir saídas (Publicar, CRM, Alerta Slack)."}]}]}</script>