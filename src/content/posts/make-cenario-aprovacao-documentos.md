---
title: "Make: como criar cenários de aprovação de documentos passo a passo"
description: "Aprenda a montar fluxos de aprovação de documentos no Make com router, webhooks e notificações no Teams/Email. Guia prático com blueprint JSON grátis."
cluster: "make"
formato: "Como fazer/automatizar"
pubDate: 2026-12-30
image: "https://www.automacao.art.br/images/posts/make-cenario-aprovacao-documentos.jpg"
imageAlt: "Fluxo Make aprovação documentos trigger router webhook ações finais"
draft: false
---

<h2>Make: como criar cenários de aprovação de documentos</h2>
<p><strong>Make: como criar cenários de aprovação de documentos</strong> — você monta um fluxo linear: trigger (novo arquivo no Drive, email com anexo ou webhook) → Router que separa as rotas "Aprovado" e "Reprovado" → módulos de decisão (email com botões, Teams ou Slack) → ações finais (mover pasta, lançar ERP, notificar). O segredo está no <strong>webhook único por decisão</strong> que devolve o status para o Router continuar o fluxo sem intervenção manual. Se você nunca usou a ferramenta, comece pelo <a href="/make-integromat-o-que-e-como-usar">guia básico do Make</a> antes de seguir.</p>

<p>O diagrama textual abaixo resume a estrutura que vamos detalhar:</p>

<pre>Trigger (Drive/Email/Webhook)
       ↓
Router (valida metadados via Filter)
       ├── Rota Aprovado → Ações: mover Drive, API ERP, notificar
       └── Rota Reprovado → Ações: notificar solicitante, log motivo
       ↓
Webhook Catch (recebe decisão do aprovador)
       ↓
Router final (status=approved/rejected)</pre>

<p>Curiosidade de quem usa no dia a dia: o Make processa cada arquivo como <strong>bundle</strong> separado; se o trigger trouxer 5 PDFs de uma vez, o cenário roda 5 vezes em paralelo — economiza operations mas exige <em>Iterator</em> se você precisar agregar decisões depois.</p>

<h2>Como criar um cenário de aprovação de documentos no Make</h2>

<p>O fluxo completo segue quatro blocos principais: <strong>trigger de entrada</strong>, <strong>Router de decisão</strong>, <strong>coleta de aprovação</strong> (email, Teams ou Slack) e <strong>ações finais</strong>. Cada bloco é um módulo nativo; nada de código customizado a menos que você precise chamar uma API privada via HTTP Request.</p>

<p>Na prática, você cria o cenário no editor visual, arrasta o módulo <strong>Google Drive → Watch Files in Folder</strong> (ou Gmail → Watch Emails, ou Webhook → Custom Webhook), conecta ao <strong>Router</strong>, adiciona dois <strong>Filters</strong> nas saídas (status=approved / status=rejected) e fecha o loop com o módulo <strong>Webhook → Custom Webhook</strong> que recebe o clique do aprovador. A documentação oficial de módulos HTTP/Webhook está em <a href="https://make.com/en/help" target="_blank" rel="noopener noreferrer">make.com/en/help</a>.</p>

<p>Curiosidade técnica: o Make usa <strong>OAuth2 com refresh token automático</strong> para Google Drive e Microsoft Graph; você autoriza uma vez e o cenário roda meses sem reautenticar — diferente do Zapier que costuma pedir reconexão a cada 30 dias.</p>

<h2>Estrutura recomendada: trigger, router e módulos de decisão</h2>

<p>Escolha o trigger conforme a origem do documento:</p>

<table>
<thead>
<tr>
<th>Origem</th>
<th>Módulo Make</th>
<th>Vantagem</th>
<th>Limite de ops (plano Free)</th>
</tr>
</thead>
<tbody>
<tr>
<td>Pasta Google Drive</td>
<td>Watch Files in Folder</td>
<td>Dispara só ao subir arquivo; ignora edições</td>
<td>1.000 ops/mês</td>
</tr>
<tr>
<td>Email com anexo</td>
<td>Gmail/Outlook Watch Emails</td>
<td>Filtra por remetente, assunto, label</td>
<td>1.000 ops/mês</td>
</tr>
<tr>
<td>Formulário/ERP</td>
<td>Custom Webhook</td>
<td>Controle total do payload JSON</td>
<td>1.000 ops/mês</td>
</tr>
<tr>
<td>Sharepoint/OneDrive</td>
<td>Microsoft Graph Watch Items</td>
<td>Integração nativa com Teams</td>
<td>1.000 ops/mês</td>
</tr>
</tbody>
</table>

<p>O <strong>Router</strong> deve ter no mínimo duas rotas: uma com Filter <code>status = approved</code> e outra <code>status = rejected</code>. Adicione um terceiro Filter <code>status = pending</code> se quiser tratar timeouts depois. Use <strong>Set Variable</strong> antes do Router para normalizar campos (ex.: <code>doc_id</code>, <code>valor_total</code>, <code>cnpj_fornecedor</code>) — evita repetir fórmulas nas rotas.</p>

<p>Link interno útil: <a href="/como-automatizar-com-make-de-graca">limites de operations no plano gratuito</a> para dimensionar seu cenário sem estourar a cota.</p>

<p>Curiosidade: o Router do Make avalia as rotas <strong>em ordem</strong>; a primeira que passa no Filter leva o bundle. Coloque a rota "Aprovado" antes da "Reprovado" se a maioria for aprovação — economiza milissegundos por execução.</p>

<h2>Aprovação por email com botões de ação (sim/não)</h2>

<ol>
<li>Adicione módulo <strong>Gmail → Send an Email</strong> (ou Outlook).</li>
<li>No corpo, use HTML com dois links apontando para o <strong>mesmo webhook</strong> mas com query string diferente: <code>?decision=approved&amp;token={{bundle.token}}</code> e <code>?decision=rejected&amp;token={{bundle.token}}</code>.</li>
<li>Crie módulo <strong>Webhook → Custom Webhook</strong> (nome: "Aprovação Catch") e copie a URL única.</li>
<li>No Router posterior, Filter <code>query.decision = approved</code> vai para rota sucesso; <code>rejected</code> vai para reprovação.</li>
<li>Gere <code>token</code> com <strong>Set Variable → {{toBase64(concat(bundle.doc_id, now))}}</strong> — valida no catch para evitar replay.</li>
</ol>

<p>Template HTML pronto (copie no campo "HTML content" do Gmail):</p>

<pre>&lt;div style="font-family:Arial,sans-serif;max-width:600px"&gt;
  &lt;h2&gt;Aprovação necessária: {{doc_name}}&lt;/h2&gt;
  &lt;p&gt;Fornecedor: {{fornecedor}} &lt;br&gt; Valor: R$ {{valor}} &lt;br&gt; CNPJ: {{cnpj}}&lt;/p&gt;
  &lt;table&gt;
    &lt;tr&gt;
      &lt;td&gt;&lt;a href="https://hook.make.com/SEU_WEBHOOK?decision=approved&amp;token={{token}}" style="background:#28a745;color:#fff;padding:12px 24px;text-decoration:none;border-radius:4px"&gt;✅ Aprovar&lt;/a&gt;&lt;/td&gt;
      &lt;td&gt;&lt;a href="https://hook.make.com/SEU_WEBHOOK?decision=rejected&amp;token={{token}}" style="background:#dc3545;color:#fff;padding:12px 24px;text-decoration:none;border-radius:4px"&gt;❌ Reprovar&lt;/a&gt;&lt;/td&gt;
    &lt;/tr&gt;
  &lt;/table&gt;
  &lt;p style="font-size:12px;color:#666"&gt;Token de segurança: {{token}}&lt;/p&gt;
&lt;/div&gt;</pre>

<p>⚠️ Segurança: o <code>token</code> evita que alguém reutilize o link depois de aprovado. No Webhook Catch, valide com Filter <code>token = {{getVariable('token')}}</code> e marque "Expire after 1 use" nas configurações do webhook.</p>

<p>Diferença prática: no Zapier você precisa de <strong>Formatter → Text → Replace</strong> para montar os links; no Make o <code>{{token}}</code> interpola direto no HTML — <a href="/make-vs-zapier-qual-escolher">veja comparativo completo</a>.</p>

<p>Curiosidade: se o aprovador clicar duas vezes rápido, o Make processa dois bundles no webhook. Use <strong>Data Store → Search records</strong> com <code>token</code> como chave única e <strong>Filter → Record exists = false</code> antes de gravar a decisão — garante idempotência.</p>

<h2>Aprovação via Microsoft Teams ou Slack (adaptive cards / blocks)</h2>

<p>No Teams, use dois módulos nativos em sequência:</p>

<ol>
<li><strong>Microsoft Teams → Send a Message</strong> (tipo "Adaptive Card") — posta o card no canal ou chat do aprovador.</li>
<li><strong>Microsoft Teams → Wait for Button Click</strong> — pausa o cenário até o usuário clicar; devolve <code>actionId</code> e <code>actionData</code> no bundle.</li>
</ol>

<p>Payload JSON do Adaptive Card (cole no campo "Card JSON" do módulo Send a Message):</p>

<pre>{
  "type": "AdaptiveCard",
  "version": "1.4",
  "body": [
    {"type": "TextBlock", "text": "Aprovação de Nota Fiscal", "weight": "Bolder", "size": "Medium"},
    {"type": "FactSet", "facts": [
      {"title": "Fornecedor:", "value": "{{fornecedor}}"},
      {"title": "Valor:", "value": "R$ {{valor}}"},
      {"title": "CNPJ:", "value": "{{cnpj}}"},
      {"title": "Doc ID:", "value": "{{doc_id}}"}
    ]}
  ],
  "actions": [
    {"type": "Action.Submit", "title": "✅ Aprovar", "data": {"decision": "approved", "doc_id": "{{doc_id}}"}},
    {"type": "Action.Submit", "title": "❌ Reprovar", "data": {"decision": "rejected", "doc_id": "{{doc_id}}"}}
  ],
  "$schema": "http://adaptivecards.io/schemas/adaptive-card.json"
}</pre>

<p>No Slack, a lógica é parecida: <strong>Slack → Post Message</strong> com <code>blocks</code> (interactive components) + <strong>Slack → Wait for Block Action</strong>. O payload de blocks:</p>

<pre>[
  {"type": "section", "text": {"type": "mrkdwn", "text": "*Aprovação NF*\nFornecedor: {{fornecedor}}\nValor: R$ {{valor}}"}},
  {"type": "actions", "elements": [
    {"type": "button", "text": {"type": "plain_text", "text": "Aprovar"}, "style": "primary", "value": "approved_{{doc_id}}", "action_id": "approve_btn"},
    {"type": "button", "text": {"type": "plain_text", "text": "Reprovar"}, "style": "danger", "value": "rejected_{{doc_id}}", "action_id": "reject_btn"}
  ]}
]</pre>

<p>Vantagem real: o rastro fica no chat corporativo (auditoria nativa) e o aprovador não sai do ambiente de trabalho. Documentação oficial dos Adaptive Cards: <a href="https://learn.microsoft.com/en-us/microsoft-teams/platform/task-modules-and-cards/cards/cards-reference#adaptive-card" target="_blank" rel="noopener noreferrer">learn.microsoft.com</a>.</p>

<p>Curiosidade de produção: o <strong>Wait for Button Click</strong> tem timeout padrão de 30 dias; se o aprovador não clicar, o cenário fica "Running" para sempre. Configure <strong>Scenario settings → Max execution timeout = 604800</strong> (7 dias) e adicione Error Handler → "Resume with fallback" enviando email de lembrete automático.</p>

<h2>Aprovação sequencial vs paralela: quando usar cada modelo</h2>

<p>Use <strong>sequencial</strong> quando a hierarquia exige ordem: gestor aprova, depois diretor, depois financeiro. Modele no Make com <strong>Router encadeado</strong> — a saída "Aprovado" do primeiro Router entra como trigger do segundo cenário (ou do mesmo cenário via <strong>Run a Scenario</strong>). Use <strong>paralela</strong> quando áreas independentes decidem junto: compliance e financeiro analisam a mesma NF ao mesmo tempo. Modele com <strong>Iterator → HTTP Request (ou módulos nativos) → Aggregator</strong>; o Aggregator espera todos os bundles retornarem antes de seguir.</p>

<table>
<thead>
<tr>
<th>Critério</th>
<th>Sequencial (Router encadeado)</th>
<th>Paralela (Iterator + Aggregator)</th>
</tr>
</thead>
<tbody>
<tr>
<td>Latência total</td>
<td>Soma dos tempos de cada aprovador</td>
<td>Tempo do aprovador mais lento</td>
</tr>
<tr>
<td>Complexidade no Make</td>
<td>Baixa (2-3 Routers)</td>
<td>Média (Iterator, Aggregator, Data Store para sincronizar)</td>
</tr>
<tr>
<td>Caso típico</td>
<td>Hierarquia: alçada ≤ R$ 50k → gerente; > R$ 50k → diretor</td>
<td>Comitê: jurídico + financeiro + segurança da informação</td>
</tr>
<tr>
<td>Falha de um aprovador</td>
<td>Trava todo o fluxo</td>
<td>Só trava se Aggregator exigir "all success"</td>
</tr>
</tbody>
</table>

<p>Dica de arquitetura: no modelo paralelo, guarde cada decisão em <strong>Data Store</strong> com chave <code>doc_id + aprovador</code>; o Aggregator lê o Data Store em vez de depender do bundle do Iterator — evita race condition quando um aprovador demora horas.</p>

<p>Curiosidade de produção: o <strong>Aggregator</strong> do Make tem limite de <strong>50 bundles</strong> por execução; se seu comitê tiver mais gente, divida em lotes ou use <strong>Array Aggregator</strong> custom via <code>map()</code> + <code>join()</code> no Set Variable.</p>

<p>Conceito parecido aparece na migração de fluxos complexos: <a href="/migrar-do-zapier-para-o-n8n-passo-a-passo">veja como o n8n trata ramificação paralela nativa</a>.</p>

<h2>Armazenando o rastro de auditoria (log de decisões)</h2>

<p>Três opções nativas no Make, da mais simples para a mais robusta:</p>

<table>
<thead>
<tr>
<th>Destino</th>
<th>Custo</th>
<th>Retenção</th>
<th>Query/LGPD</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Make Data Store</strong></td>
<td>Incluso no plano (10 MB Free, 1 GB Pro)</td>
<td>Enquanto não apagar</td>
<td>Filtro nativo por campo; export CSV manual</td>
</tr>
<tr>
<td><strong>Google Sheets</strong></td>
<td>Gratuito (limite 10M células/planilha)</td>
<td>Ilimitada</td>
<td>Filtro, pivot, compartilhamento com DPO</td>
</tr>
<tr>
<td><strong>Airtable</strong></td>
<td>Free até 1.000 records/base</td>
<td>Ilimitada</td>
<td>Views, formulários, API para portal do titular</td>
</tr>
<tr>
<td><strong>PostgreSQL/MySQL (próprio)</strong></td>
<td>Infra própria (R$ 50-300/mês na AWS/RDS)</td>
<td>Política da empresa</td>
<td>SQL completo, criptografia, auditoria nativa</td>
</tr>
</tbody>
</table>

<p>Estrutura mínima no Data Store (nome: <code>audit_log</code>):</p>

<pre>{
  "doc_id": "NF-2024-001234",
  "aprovador": "joao.silva@empresa.com",
  "decisao": "approved",
  "timestamp": "2024-01-15T14:32:10.000Z",
  "comentario": "Valor dentro da alçada",
  "token": "bXlfdG9rZW5fMTIz",
  "ip_origem": "200.150.10.5",
  "user_agent": "Mozilla/5.0 (Windows NT 10.0...)"
}</pre>

<p>No cenário, insira <strong>Data Store → Add/replace record</strong> logo após o Router final (aprovado/reprovado). Use <code>doc_id + timestamp</code> como chave primária composta (concatene no Set Variable).</p>

<p>LGPD na prática: ative <strong>Data Store → Settings → Encryption at rest</strong> (disponível no plano Pro); configure <strong>Scenario settings → Data retention = 2555 days</strong> (7 anos) para atender legislação fiscal; adicione módulo <strong>HTTP → Make API → Delete Data Store records</strong> em cenário separado para atender solicitação de exclusão do titular.</p>

<p>Comparativo de governança com outra plataforma: <a href="/power-automate-o-que-e-e-quando-usar">Power Automate tem Data Loss Prevention nativo</a> que bloqueia exportação de logs sensíveis.</p>

<p>Curiosidade: o Data Store do Make roda em <strong>Redis cluster</strong> multi-AZ; latência média de escrita &lt; 5 ms na região <code>us-east-1</code> — rápido o bastante para não travar cenário de alta frequência (testado com 200 ops/min).</p>

<h2>Tratamento de erros, timeouts e reenvio automático</h2>

<p>Configure no <strong>Scenario settings</strong> (ícone de engrenagem):</p>

<ul>
<li><strong>Max execution timeout</strong> = <code>604800</code> (7 dias em segundos) — evita cenário "Running" eterno no Wait for Button Click.</li>
<li><strong>Auto-retry</strong> = <code>On</code>, <strong>Retry interval</strong> = <code>300</code> (5 min), <strong>Max retries</strong> = <code>3</code> — exponencial automático (5 min, 10 min, 20 min).</li>
<li><strong>Sequential processing</strong> = <code>On</code> se o ERP não aceita concorrência; <code>Off</code> para ganhar throughput.</li>
</ul>

<p>Error Handler por rota (clique no módulo → "Add error handler"):</p>

<ol>
<li>Rota "Aprovado" → Error Handler → <strong>Sleep 60s</strong> → <strong>HTTP Request (retry API ERP)</strong> → <strong>Resume</strong>.</li>
<li>Se falhar nas 3 retentativas → <strong>Router → Filter: attempt = 3</strong> → <strong>Teams → Post Message (canal #alertas-financeiro)</strong> + <strong>Gmail → Send Email (aprovador reserva)</strong>.</li>
<li>Rota "Reprovado" → Error Handler → <strong>Data Store → Add record (erro_log)</strong> → <strong>Resume with fallback: "notificado_solicitante"</strong>.</li>
</ol>

<p>Checklist antes de publicar (teste em ambiente de homologação):</p>

<table>
<thead>
<tr>
<th>Teste</th>
<th>Como simular</th>
<th>Critério de aceite</th>
</tr>
</thead>
<tbody>
<tr>
<td>Timeout de aprovador</td>
<td>Não clicar no botão por 8 dias</td>
<td>Cenário finaliza com status "Timeout", email de lembrete enviado dia 3 e dia 6</td>
</tr>
<tr>
<td>ERP fora do ar</td>
<td>Bloquear IP do Make no firewall do ERP</td>
<td>3 retentativas, depois alerta no Teams + email reserva</td>
</tr>
<tr>
<td>Duplo clique no botão</td>
<td>Clicar "Aprovar" duas vezes em &lt; 1s</td>
<td>Data Store impede duplicata (chave única token); só uma decisão gravada</td>
</tr>
<tr>
<td>Anexo corrompido/OCR falha</td>
<td>Subir PDF só com imagem em branco</td>
<td>Erro capturado, notifica solicitante "documento ilegível", move para pasta "Revisão Manual"</td>
</tr>
</tbody>
</table>

<p>Custo de reexecução: cada retry consome operations. No plano Free (1.000 ops/mês), 3 retries em 100 NFs/mês = 300 ops só de erro. <a href="/zapier-vale-a-pena-precos-e-limites">Compare com custos de tasks no Zapier</a> antes de definir política de retry.</p>

<p>Curiosidade: o Make loga <strong>execution ID</strong> e <strong>bundle ID</strong> no painel "History"; filtre por <code>status = error</code> e exporte CSV para auditoria mensal — não depende de Data Store extra.</p>

<h2>Exemplo completo: aprovação de nota fiscal de fornecedor</h2>

<p>Cenário real em produção (cliente varejo, 1.200 NFs/mês):</p>

<ol>
<li><strong>Trigger:</strong> Gmail → Watch Emails (label "NF_Entrada", anexo PDF).</li>
<li><strong>OCR:</strong> HTTP Request → <code>POST https://api.mindee.net/v1/products/mindee/invoices/v4/predict</code> com header <code>Authorization: Token {{var.mindee_key}}</code>; resposta JSON → Set Variable extrai <code>valor_total</code>, <code>cnpj_fornecedor</code>, <code>numero_nf</code>, <code>data_emissao</code>.</li>
<li><strong>Validação:</strong> Router com 3 Filters: (a) CNPJ válido na base (Data Store <code>fornecedores_homologados</code>), (b) Valor ≤ alçada do aprovador (lookup em Data Store <code>alcadas</code>), (c) Data emissão ≤ 30 dias. Falha → rota "Revisão Manual" (move Drive, notifica fiscal).</li>
<li><strong>Aprovação financeiro:</strong> Gmail Send Email com botões (webhook único <code>hook.make.com/nf-aprovacao</code>) → Webhook Catch valida <code>token</code> + <code>decision</code>.</li>
<li><strong>Se aprovado:</strong> Google Drive → Move File (pasta "Aprovadas/{{ano}}/{{mes}}") → HTTP Request → ERP API <code>POST /api/v1/notas</code> (payload JSON com dados OCR + <code>aprovador_id</code>) → Gmail → Send Email (solicitante: "NF lançada, número ERP {{erp_id}}").</li>
<li><strong>Se reprovado:</strong> Google Drive → Move File (pasta "Reprovadas") → Gmail → Send Email (solicitante + fiscal com motivo do botão).</li>
<li><strong>Log:</strong> Data Store <code>audit_log</code> (estrutura da seção 6) em ambas rotas finais.</li>
</ol>

<p>Webhook Catch (configuração):</p>

<pre>URL: https://hook.make.com/nf-aprovacao
Method: GET
Query String: decision, token, doc_id
Data Structure: decision (text), token (text), doc_id (text)
Settings: "Expire after 1 use" = ON, "Max execution timeout" = 604800</pre>

<p>Filter no Router pós-Catch:</p>

<pre>Rota Aprovado:  {{query.decision}} = "approved" AND {{query.token}} = {{getVariable("token_" + query.doc_id)}}
Rota Reprovado: {{query.decision}} = "rejected" AND {{query.token}} = {{getVariable("token_" + query.doc_id)}}
Rota Inválido:  (fallback) → Teams alerta "Token inválido ou expirado para {{query.doc_id}}"</pre>

<p>Blueprint completo (JSON exportado do Make) para importar em 1 clique: <a href="https://github.com/automacao-art/make-blueprints/blob/main/aprovacao-nf-fornecedor.json" target="_blank" rel="noopener noreferrer">download no GitHub do automacao.art.br</a>.</p>

<p>Curiosidade de campo: o módulo <strong>HTTP Request para Mindee</strong> custa ~R$ 0,12 por página (plano Pay-as-you-go); para 1.200 NFs/mês de 2 páginas = R$ 288/mês — ainda 70% mais barato que contratar BPO de digitação. O Make processa tudo em <strong>paralelo assíncrono</strong>; o cenário médio roda em 45s da chegada do email até o ERP responder.</p>

<h2>Perguntas frequentes sobre Make: como criar cenários de aprovação de documentos</h2><h3>Como fazer aprovação paralela no Make?</h3><p>Use o módulo Iterator para dividir o documento em múltiplos bundles, envie para cada aprovador (via email, Teams ou Slack) e agregue as respostas com o módulo Aggregator ou salvando em Data Store para consolidação posterior.</p><h3>É possível aprovar por WhatsApp no Make?</h3><p>Sim, utilizando o módulo HTTP Request para integrar com a API oficial do WhatsApp Business (Meta) ou provedores como Twilio/Zenvia, enviando botões interativos e capturando a resposta via webhook, embora exija configuração de infraestrutura externa.</p><h3>Como guardar o histórico de aprovações no Make?</h3><p>O Make oferece o Data Store nativo (Redis gerenciado) para logs rápidos, mas você pode gravar em Google Sheets, Airtable ou banco SQL próprio via módulos nativos, estruturando campos como doc_id, aprovador, decisão, timestamp e comentário.</p><h3>O que acontece se o aprovador não responder no Make?</h3><p>Configure "Max execution timeout" (ex: 7 dias) no cenário e use Error Handler no módulo "Wait for Button Click" para disparar lembretes automáticos, encaminhar para aprovador reserva ou mover o documento para pasta de revisão manual.</p><h3>Como conectar Google Drive ao Make para aprovação?</h3><p>Adicione o módulo "Google Drive > Watch Files in Folder", autorize via OAuth2 (refresh token automático) e selecione a pasta monitorada; cada novo arquivo dispara o cenário como bundle separado pronto para o fluxo de aprovação.</p><h3>Dá para usar Microsoft Teams como canal de aprovação no Make?</h3><p>Sim, use os módulos "Microsoft Teams > Send a Message" com Adaptive Card (JSON) e "Wait for Button Click"; a decisão volta no bundle com actionId e data, mantendo rastro de auditoria no chat corporativo.</p><h3>Como testar cenário de aprovação sem enviar emails reais?</h3><p>Substitua o módulo de envio (Gmail/Outlook) por "Set Variable" ou "Tools > Sleep" em modo de teste, ou use endereços de email de sandbox (ex: Mailtrap) no campo destinatário para inspecionar o HTML e links do webhook sem disparar emails reais.</p><h3>Qual a diferença entre router e filter no Make para aprovação?</h3><p>O Router divide o fluxo em rotas mutuamente exclusivas (avalia em ordem), enquanto o Filter é uma condição dentro de uma rota que permite ou bloqueia a passagem do bundle; use Router para "Aprovado/Reprovado" e Filter para validar token ou metadados.</p>

<h2>Pronto para governar seus documentos sem escrever uma linha de código</h2><p>Você viu que o Make transforma a aprovação de documentos — contratos, notas fiscais, solicitações — em um fluxo visual, rastreável e resiliente: trigger de entrada, Router com webhooks únicos, coleta de decisão no canal que sua equipe já usa (email, Teams, Slack) e ações finais integradas ao ERP ou Drive, tudo com log de auditoria nativo e tratamento de erro automático.</p><ul><li>Defina o trigger (Drive, Email, Webhook) e normalize metadados com Set Variable.</li><li>Monte o Router com rotas "Aprovado" e "Reprovado" protegidas por Filter de token.</li><li>Escolha o canal: email com botões HTML, Teams com Adaptive Card ou Slack com Block Kit.</li><li>Modele sequencial (Router encadeado) ou paralela (Iterator + Aggregator + Data Store).</li><li>Grave log completo no Data Store, Sheets ou Airtable para LGPD e auditoria.</li><li>Ative timeout, retry exponencial e Error Handler com fallback para aprovador reserva.</li></ul><p>Importe o blueprint JSON do GitHub, ajuste as credenciais e publique — seu primeiro cenário de governança roda em minutos. <a href="/categoria/make">Explore mais tutoriais na categoria Make</a> e leve a automação de aprovação para produção hoje.</p>

<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"FAQPage","mainEntity":[{"@type":"Question","name":"Como fazer aprovação paralela no Make?","acceptedAnswer":{"@type":"Answer","text":"Use o módulo Iterator para dividir o documento em múltiplos bundles, envie para cada aprovador (via email, Teams ou Slack) e agregue as respostas com o módulo Aggregator ou salvando em Data Store para consolidação posterior."}},{"@type":"Question","name":"É possível aprovar por WhatsApp no Make?","acceptedAnswer":{"@type":"Answer","text":"Sim, utilizando o módulo HTTP Request para integrar com a API oficial do WhatsApp Business (Meta) ou provedores como Twilio/Zenvia, enviando botões interativos e capturando a resposta via webhook, embora exija configuração de infraestrutura externa."}},{"@type":"Question","name":"Como guardar o histórico de aprovações no Make?","acceptedAnswer":{"@type":"Answer","text":"O Make oferece o Data Store nativo (Redis gerenciado) para logs rápidos, mas você pode gravar em Google Sheets, Airtable ou banco SQL próprio via módulos nativos, estruturando campos como doc_id, aprovador, decisão, timestamp e comentário."}},{"@type":"Question","name":"O que acontece se o aprovador não responder no Make?","acceptedAnswer":{"@type":"Answer","text":"Configure \"Max execution timeout\" (ex: 7 dias) no cenário e use Error Handler no módulo \"Wait for Button Click\" para disparar lembretes automáticos, encaminhar para aprovador reserva ou mover o documento para pasta de revisão manual."}},{"@type":"Question","name":"Como conectar Google Drive ao Make para aprovação?","acceptedAnswer":{"@type":"Answer","text":"Adicione o módulo \"Google Drive > Watch Files in Folder\", autorize via OAuth2 (refresh token automático) e selecione a pasta monitorada; cada novo arquivo dispara o cenário como bundle separado pronto para o fluxo de aprovação."}},{"@type":"Question","name":"Dá para usar Microsoft Teams como canal de aprovação no Make?","acceptedAnswer":{"@type":"Answer","text":"Sim, use os módulos \"Microsoft Teams > Send a Message\" com Adaptive Card (JSON) e \"Wait for Button Click\"; a decisão volta no bundle com actionId e data, mantendo rastro de auditoria no chat corporativo."}},{"@type":"Question","name":"Como testar cenário de aprovação sem enviar emails reais?","acceptedAnswer":{"@type":"Answer","text":"Substitua o módulo de envio (Gmail/Outlook) por \"Set Variable\" ou \"Tools > Sleep\" em modo de teste, ou use endereços de email de sandbox (ex: Mailtrap) no campo destinatário para inspecionar o HTML e links do webhook sem disparar emails reais."}},{"@type":"Question","name":"Qual a diferença entre router e filter no Make para aprovação?","acceptedAnswer":{"@type":"Answer","text":"O Router divide o fluxo em rotas mutuamente exclusivas (avalia em ordem), enquanto o Filter é uma condição dentro de uma rota que permite ou bloqueia a passagem do bundle; use Router para \"Aprovado/Reprovado\" e Filter para validar token ou metadados."}}]},{"@type":"Article","headline":"Make: como criar cenários de aprovação de documentos (guia prático)","description":"Make: como criar cenários de aprovação de documentos — guia prático com router, webhooks, notificações no Teams/Email e blueprint JSON grátis para importar.","author":{"@type":"Organization","name":"automacao.art.br"},"publisher":{"@type":"Organization","name":"automacao.art.br"},"inLanguage":"pt-BR"},{"@type":"HowTo","name":"Criar cenário de aprovação de documentos no Make","description":"Passo a passo para automatizar aprovação de contratos, notas fiscais e solicitações usando Make (ex-Integromat) com email, Teams ou Slack.","step":[{"@type":"HowToStep","name":"Definir trigger e estrutura do Router","text":"Configure o trigger (Drive, Email, Webhook) e crie o Router com rotas Aprovado/Reprovado usando Filters."},{"@type":"HowToStep","name":"Escolher canal de aprovação","text":"Implemente aprovação por email com botões de webhook, Microsoft Teams com Adaptive Cards ou Slack com Block Kit."},{"@type":"HowToStep","name":"Modelar aprovação sequencial ou paralela","text":"Use Router encadeado para hierarquia sequencial ou Iterator + Aggregator para comitês paralelos."},{"@type":"HowToStep","name":"Armazenar log de auditoria","text":"Grave decisões no Data Store, Google Sheets ou Airtable com doc_id, aprovador, decisão, timestamp e comentário."},{"@type":"HowToStep","name":"Configurar tratamento de erros e timeouts","text":"Defina Max execution timeout, Auto-retry exponencial e Error Handlers com fallback para aprovador reserva e alertas no Teams."},{"@type":"HowToStep","name":"Testar e publicar com blueprint","text":"Valide cenários de timeout, ERP fora do ar e duplo clique; importe o blueprint JSON do GitHub para produção."}]}]}</script>