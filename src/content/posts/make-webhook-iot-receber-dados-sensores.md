---
title: "Make Webhook IoT: Receba Dados de Sensores (ESP32/Arduino) Passo a Passo"
description: "Webhooks no Make para IoT: receba dados do ESP32/Arduino via HTTPS. Código, segurança, JSON parse, armazenamento e arquitetura MQTT/n8n. Passo a passo."
cluster: "make"
formato: "Como fazer/automatizar"
pubDate: 2026-12-31
image: "https://www.automacao.art.br/images/posts/make-webhook-iot-receber-dados-sensores.jpg"
imageAlt: "Criação de webhook customizado no Make para IoT"
draft: false
---

<h2>Make: uso de webhooks para receber dados de dispositivos IoT</h2>
<p>O <strong>Make: uso de webhooks para receber dados de dispositivos IoT</strong> permite receber dados de dispositivos IoT (ESP32, Arduino, Raspberry Pi) em tempo real via HTTP POST sem precisar de servidor próprio: você cria um endpoint público no Make, o dispositivo envia JSON para essa URL e o cenário processa, armazena ou encaminha os dados automaticamente. Diferente de polling, o webhook é passivo — o Make espera a chamada e executa o fluxo apenas quando o sensor transmite, economizando operations e latência.</p>
<p>Este guia cobre da criação do webhook à segurança, passando pelo código no hardware, estrutura de dados, testes locais e arquiteturas avançadas com MQTT ou n8n. Você verá exemplos reais que uso em produção com sensores de temperatura, umidade e energia.</p>

<h2>Como criar um webhook no Make para receber dados de IoT</h2>
<ol>
  <li>Abra o cenário, clique em <strong>Adicionar módulo</strong> → busque <strong>Webhooks</strong> → escolha <strong>Custom Webhook</strong>.</li>
  <li>Clique em <strong>Add</strong> → dê um nome (ex.: <code>sensor-temperatura</code>) → confirme em <strong>Save</strong>.</li>
  <li>Copie a <strong>Webhook URL</strong> gerada (formato <code>https://hook.make.com/xxxxxxxx</code>) — é esse endpoint que o ESP32 vai chamar.</li>
  <li>No campo <strong>Data Structure</strong>, deixe vazio por enquanto; vamos preencher automaticamente após o primeiro envio real (veja seção 3).</li>
  <li>Ative o cenário (<strong>Scheduling</strong> → <strong>On demand</strong> ou <strong>Immediately</strong>) e clique em <strong>Run once</strong> para colocar o webhook em escuta.</li>
</ol>
<p><strong>Curiosidade de quem usa:</strong> o Make mantém o webhook ativo por 30 dias sem chamadas; depois ele expira e a URL muda. Agende um ping semanal (via cron no próprio Make) se o dispositivo ficar offline por longos períodos.</p>
<p>Iniciante no Make? Veja <a href="/make-integromat-o-que-e-como-usar">o que é o Make (antigo Integromat) e como usar</a> antes de continuar.</p>

<h2>Configurando o dispositivo (ESP32/Arduino) para enviar JSON via HTTP POST</h2>
<p>Use <code>WiFiClientSecure</code> (obrigatório: o Make só aceita HTTPS) com <code>HTTPClient</code>. O exemplo abaixo lê um DHT22 e envia a cada 60 s:</p>
<pre><code>#include &lt;WiFi.h&gt;
#include &lt;WiFiClientSecure.h&gt;
#include &lt;HTTPClient.h&gt;
#include &lt;ArduinoJson.h&gt;
#include &lt;DHT.h&gt;

const char* ssid = "SUA_REDE";
const char* pass = "SUA_SENHA";
const char* webhookUrl = "https://hook.make.com/SEU_ID_AQUI";
const char* token = "SEU_TOKEN_SECRETO"; // veja seção 4

#define DHTPIN 4
#define DHTTYPE DHT22
DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, pass);
  while (WiFi.status() != WL_CONNECTED) { delay(500); }
  dht.begin();
}

void loop() {
  float t = dht.readTemperature();
  float h = dht.readHumidity();
  if (isnan(t) || isnan(h)) return;

  WiFiClientSecure client;
  client.setInsecure(); // só para teste; em produção use CA cert do Make
  HTTPClient http;
  http.begin(client, String(webhookUrl) + "?token=" + token);
  http.addHeader("Content-Type", "application/json");

  StaticJsonDocument&lt;256&gt; doc;
  doc["device_id"] = "esp32-sala-01";
  doc["temperatura"] = round(t * 100) / 100.0;
  doc["umidade"] = round(h * 100) / 100.0;
  doc["timestamp"] = millis(); // ou NTP se tiver RTC

  String payload;
  serializeJson(doc, payload);
  int code = http.POST(payload);
  Serial.printf("HTTP %d: %s\n", code, http.getString().c_str());
  http.end();
  delay(60000);
}</code></pre>
<p><strong>Detalhes que a doc não diz:</strong> <code>client.setInsecure()</code> ignora validação de certificado — funciona, mas expõe a MITM. Em produção, embarque o root CA da Let's Encrypt (ISRG Root X1) no flash do ESP32 (<code>client.setCACert(root_ca)</code>).</p>

<table>
  <thead>
    <tr><th>Critério</th><th>HTTP</th><th>HTTPS (obrigatório no Make)</th></tr>
  </thead>
  <tbody>
    <tr><td>Porta</td><td>80</td><td>443</td></tr>
    <tr><td>Criptografia</td><td>Nenhuma</td><td>TLS 1.2/1.3</td></tr>
    <tr><td>Certificado no device</td><td>Não</td><td>Sim (root CA)</td></tr>
    <tr><td>Make aceita?</td><td><strong>Não</strong></td><td><strong>Sim</strong></td></tr>
    <tr><td>Overhead RAM (ESP32)</td><td>~2 KB</td><td>~12 KB</td></tr>
  </tbody>
</table>
<p>No plano gratuito do Make, cada execução de webhook conta como 1 operation. Veja <a href="/como-automatizar-com-make-de-graca">como automatizar com Make de graça</a> para entender limites e otimizar frequência de envio.</p>

<h2>Definindo a Data Structure (Estrutura de Dados) no Make para parse automático</h2>
<p>Após o primeiro envio real do ESP32 (com o cenário rodando em <strong>Run once</strong>), volte ao módulo Webhook → clique em <strong>Re-determine data structure</strong>. O Make inspeciona o payload recebido e gera a estrutura automaticamente.</p>
<p>Exemplo de estrutura gerada para o JSON acima:</p>
<table>
  <thead>
    <tr><th>Campo</th><th>Tipo</th><th>Exemplo</th><th>Uso recomendado</th></tr>
  </thead>
  <tbody>
    <tr><td>device_id</td><td>Text</td><td>esp32-sala-01</td><td>Filtro/roteamento por dispositivo</td></tr>
    <tr><td>temperatura</td><td>Number</td><td>23.45</td><td>Comparações numéricas (&gt; 30)</td></tr>
    <tr><td>umidade</td><td>Number</td><td>62.1</td><td>Alertas por threshold</td></tr>
    <tr><td>timestamp</td><td>Number</td><td>1723456789000</td><td>Ordenação, deduplicação</td></tr>
  </tbody>
</table>
<p><strong>Dica de quem apanha:</strong> se você mandar <code>"temperatura": "23.45"</code> (string), o Make tipa como Text e você não consegue usar operadores <code>&gt;</code>, <code>&lt;</code> nos filters. Force <code>Number</code> no ArduinoJson (<code>doc["temperatura"] = t;</code> sem aspas) ou edite manualmente a Data Structure no Make clicando no ícone de lápis ao lado do campo.</p>

<h2>Segurança do webhook: tokens, headers secretos e IP allowlist</h2>
<p>O endpoint do Make é público; qualquer um que descubra a URL pode injetar dados. Três camadas práticas para dispositivos constrained:</p>

<h3>Método 1 — Query string token (mais simples no ESP32)</h3>
<p>Adicione <code>?token=abc123</code> na URL do webhook. No Make, use um módulo <strong>Router</strong> com filter: <code>query.token = "abc123"</code>. Se falhar, retorna 401 e para a execução.</p>

<h3>Método 2 — Header customizado (X-Device-Secret)</h3>
<p>No Arduino: <code>http.addHeader("X-Device-Secret", "segredo-do-dispositivo");</code>. No Make, o header chega em <code>headers["x-device-secret"]</code> (case-insensitive). Valide no Router antes de processar.</p>

<h3>Método 3 — Campo "secret" dentro do JSON</h3>
<p>Inclua <code>"secret": "xyz789"</code> no payload. Filter no Router: <code>body.secret = "xyz789"</code>. Vantagem: não aparece em logs de proxy/load balancer.</p>

<p><strong>Boas práticas para ESP32/Arduino:</strong></p>
<ul>
  <li>Armazene o segredo em <code>Preferences</code> (NVS) ou <code>LittleFS</code>, não no código.</li>
  <li>Rotacione tokens via OTA a cada 30-90 dias.</li>
  <li>Se o dispositivo tem IP fixo (ex.: rede corporativa), combine com IP allowlist no firewall de borda — o Make não tem allowlist nativa no webhook.</li>
</ul>
<p>Documentação oficial de referência: <a href="https://www.make.com/en/help/webhooks/webhook-security" target="_blank" rel="noopener noreferrer">Webhook security no Make</a>.</p>

<h2>Processando e armazenando os dados: Data Store, Google Sheets ou Banco de Dados</h2>
<p>O Make oferece três caminhos nativos para persistir o que vem do webhook. Escolha pelo volume, latência aceitável e quem vai consumir depois.</p>

<h3>1) Make Data Store — rápido, interno, sem dependência externa</h3>
<p>Adicione o módulo <strong>Data Store → Add/replace a record</strong>. Chave primária: <code>device_id + timestamp</code> (concatene no módulo <strong>Set variable</strong>). Valor: o JSON inteiro ou campos separados. Limite do plano free: 5.000 records, 5 MB total. Ideal para buffers de até 10k eventos/dia antes de flush para banco real.</p>

<h3>2) Google Sheets — visualização grátis, compartilhável</h3>
<p>Módulo <strong>Google Sheets → Add a row</strong>. Mapeie colunas: <code>A=device_id | B=temperatura | C=umidade | D=timestamp (epoch) | E=received_at ({{now}})</code>. Use <strong>Router</strong> após o webhook: ramo A → Sheets (sucesso), ramo B → Data Store (fallback se Sheets der erro 429/500). O Sheets aceita ~60 req/min por projeto; acima disso, batch com <strong>Array aggregator</strong> + <strong>Batch update</strong>.</p>

<h3>3) Supabase/PostgreSQL — escala e SQL real</h3>
<p>Módulo <strong>HTTP → Make a request</strong> (ou <strong>PostgreSQL</strong> nativo se IP fixo). Exemplo de body para Supabase REST:</p>
<pre><code>{
  "device_id": "{{1.device_id}}",
  "temperatura": "{{1.temperatura}}",
  "umidade": "{{1.umidade}}",
  "ts": "{{1.timestamp}}",
  "received_at": "now()"
}</code></pre>
<p>Header <code>apikey</code> + <code>Authorization: Bearer {{var.supabase_key}}</code>. Tabela com índice em <code>(device_id, ts)</code> e <code>timescaledb</code> habilitado se for série temporal pesada.</p>

<h3>Fluxo com Router, tratamento de erro e retry</h3>
<ol>
  <li><strong>Webhook</strong> recebe → <strong>Router</strong> com 3 rotas (Data Store, Sheets, Supabase).</li>
  <li>Cada rota: módulo de escrita → <strong>Error handler</strong> (ícone de engrenagem no módulo) → <strong>Resume</strong> → <strong>Sleep 60s</strong> → <strong>Retry once</strong>.</li>
  <li>Se falhar nas 2 tentativas: <strong>Data Store → Add record</strong> na tabela <code>dead_letter</code> com <code>payload</code>, <code>error_msg</code>, <code>tentativas</code>.</li>
  <li>Cenário separado (schedule 5 min) lê <code>dead_letter</code>, reenvia e marca <code>resolvido=true</code>.</li>
</ol>
<p><strong>Curiosidade de produção:</strong> o Make Data Store não tem TTL nativo. Crie um cenário agendado (diário 03:00) com <strong>Data Store → Search records</strong> (filter <code>timestamp &lt; {{addDays(now; -30)}}</code>) → <strong>Delete record</strong> em loop. Evita estourar a cota de 5 MB silenciosamente.</p>
<p>Para cargas pesadas que excedem operations do Make, veja <a href="/migrar-do-zapier-para-o-n8n-passo-a-passo">migrar do Zapier para o n8n passo a passo</a> — o n8n self-hosted processa milhares de eventos/s sem contador de operations.</p>

<h2>Testando localmente com ngrok ou Cloudflare Tunnel antes do deploy no hardware</h2>
<p>Gravar no ESP32, flashear, abrir Serial Monitor, ver falha de certificado, corrigir, reflashar... perde 20 min por ciclo. Simule no PC primeiro: o webhook do Make chama <strong>seu localhost</strong> via túnel público, você inspeciona payload, headers, resposta e ajusta o cenário em segundos.</p>

<h3>ngrok (mais rápido para teste único)</h3>
<ol>
  <li><code>ngrok http 3000</code> → copia a URL <code>https://abc123.ngrok-free.app</code>.</li>
  <li>No Make, edite o webhook → cole a URL do ngrok no campo <strong>Custom webhook URL</strong> (ou crie novo webhook apontando pro túnel).</li>
  <li>Rode <code>node mock-sensor.js</code> ou <code>python mock.py</code> enviando POST para <code>http://localhost:3000/webhook</code>.</li>
  <li>Veja o request no painel do ngrok (porta 4040) e a execução no Make em tempo real.</li>
</ol>

<h3>Cloudflare Tunnel (grátis, persistente, sem limite de 2h)</h3>
<ol>
  <li><code>cloudflared tunnel --url http://localhost:3000</code> → URL <code>https://xyz.trycloudflare.com</code>.</li>
  <li>Funciona atrás de CGNAT, sem conta paga. Fica ativo enquanto o terminal aberto.</li>
  <li>Use <code>cloudflared service install</code> se quiser rodar como serviço no Raspberry Pi de desenvolvimento.</li>
</ol>

<h3>Simulando edge cases com Postman/Insomnia</h3>
<p>Crie uma collection com 6 requests:</p>
<table>
  <thead>
    <tr><th>Cenário</th><th>Body</th><th>O que valida no Make</th></tr>
  </thead>
  <tbody>
    <tr><td>Payload ideal</td><td>JSON completo (seção 2)</td><td>Data Structure mapeia tudo, filters numéricos funcionam</td></tr>
    <tr><td>Campo nulo</td><td><code>{"temperatura": null}</code></td><td>Router não quebra, fallback para valor default</td></tr>
    <tr><td>String longa</td><td><code>{"device_id": "a".repeat(500)}</code></td><td>Data Store trunc? Sheets corta? Supabase erro 22001?</td></tr>
    <tr><td>Encoding errado</td><td>Content-Type text/plain + JSON</td><td>Make retorna 400? Parse falha silenciosa?</td></tr>
    <tr><td>Timestamp futuro</td><td><code>"timestamp": 9999999999999</code></td><td>Ordenação, deduplicação, alertas de clock drift</td></tr>
    <tr><td>Array em vez de objeto</td><td><code>[{"t":23},{"h":60}]</code></td><td>Data Structure quebra? Iterator necessário?</td></tr>
  </tbody>
</table>
<p><strong>Detalhe que economiza horas:</strong> o ngrok free muda a URL a cada reinício. Configure <code>ngrok config add-authtoken &lt;token&gt;</code> + <code>ngrok http --domain=seu-subdominio.ngrok-free.app 3000</code> (grátis com conta) para URL fixa entre sessões.</p>

<h2>Limites, erros comuns e troubleshooting (429, 408, payload malformado)</h2>
<p>O Make devolve HTTP padrão, mas o corpo da resposta varia. Ative <strong>Store incomplete executions</strong> no cenário (configurações → Advanced) — toda falha fica visível na aba <strong>Incomplete executions</strong> com payload bruto, headers e stack trace.</p>

<table>
  <thead>
    <tr><th>Código</th><th>Causa típica no IoT</th><th>Resolução prática</th></tr>
  </thead>
  <tbody>
    <tr><td>400</td><td>JSON inválido (vírgula extra, aspas smart, BOM)</td><td>Valide no device com <code>serializeJson(doc, Serial)</code> antes de enviar; use <code>ArduinoJson 7+</code></td></tr>
    <tr><td>401</td><td>Token ausente/errado no query/header/body</td><td>Logue <code>http.getString()</code> no ESP32; confira case-insensitive dos headers no Make</td></tr>
    <tr><td>408</td><td>Timeout do Make (40 s) — cenário demora demais</td><td>Mova processamento pesado para cenário assíncrono (webhook → Data Store → cenário 2 agenda)</td></tr>
    <tr><td>429</td><td>Rate limit plano free (300 req/min por IP, 1000 req/min global)</td><td>Backoff exponencial no device (60s → 120s → 240s); agrupe leituras em batch JSON array</td></tr>
    <tr><td>502</td><td>Bad gateway — Make indisponível ou upstream do módulo (Sheets, Supabase)</td><td>Retry automático no Error handler; se persistir, salve em dead_letter local (LittleFS)</td></tr>
    <tr><td>504</td><td>Gateway timeout — módulo HTTP externo não respondeu em 40 s</td><td>Aumente timeout no módulo HTTP (até 300 s); ou use webhook assíncrono + callback</td></tr>
  </tbody>
</table>

<h3>Checklist de debug rápido</h3>
<ul>
  <li><strong>Incomplete executions</strong> ativo? → veja payload exato que chegou.</li>
  <li><strong>Data Structure</strong> travada em versão antiga? → <strong>Re-determine</strong> após mudança de firmware.</li>
  <li><strong>Router filters</strong> case-sensitive? → <code>headers["x-device-secret"]</code> vs <code>headers["X-Device-Secret"]</code>.</li>
  <li><strong>Operations</strong> estourando? → <a href="/make-vs-zapier-qual-escolher">Make vs Zapier: qual escolher</a> compara limites de webhook (Make free: 10k ops/mês; Zapier free: 100 tasks/mês — 100x diferença).</li>
</ul>
<p><strong>Curiosidade de quem monitora:</strong> o Make não loga o IP de origem do webhook nos execution logs. Para auditoria, adicione <code>client.setHeader("X-Forwarded-For", WiFi.localIP().toString())</code> no ESP32 (header customizado) e capture no Make via <code>headers["x-forwarded-for"]</code>.</p>

<h2>Arquitetura avançada: Webhook → Make → MQTT Broker / Home Assistant / n8n</h2>
<p>O Make brilha como <strong>ponte de entrada</strong> (HTTPS público, auth, parse, retry) e <strong>roteador leve</strong>. Não use como motor de processamento contínuo ou broker de estado — delegue isso a quem faz nativamente.</p>

<h3>Padrão: Webhook → Make → MQTT (Mosquitto/EMQX) → Home Assistant</h3>
<ol>
  <li>Webhook recebe JSON do ESP32.</li>
  <li>Módulo <strong>MQTT → Publish</strong> (Make tem app nativo MQTT desde 2023).</li>
  <li>Topic: <code>sensors/{{1.device_id}}/climate</code> | Payload: <code>{{toJson(1)}}</code> | QoS 1, Retain true.</li>
  <li>Home Assistant (MQTT Discovery) cria entities automaticamente: <code>sensor.esp32_sala_01_temperature</code>, <code>sensor.esp32_sala_01_humidity</code>.</li>
  <li>Make retorna <code>200 OK</code> pro ESP32 em <200 ms — dispositivo dorme, broker segura estado.</li>
</ol>

<h3>Padrão: Webhook → Make → n8n self-hosted (processamento pesado, zero operations)</h3>
<ol>
  <li>Make valida token, parse, enriquece (geoIP, device registry no Data Store).</li>
  <li>Módulo <strong>HTTP → Make a request</strong> → POST para <code>https://n8n.seu-dominio.com/webhook/iot-ingest</code>.</li>
  <li>n8n faz: agregação por hora, ML anomaly detection (Python node), write no TimescaleDB, alerta no Telegram/Slack.</li>
  <li>Custo: VPS 2 vCPU 4 GB RAM (~R$ 60/mês na Hetzner) roda 50k events/min sem contador de operations.</li>
</ol>

<h3>Quando NÃO usar Make no meio</h3>
<ul>
  <li>Stream contínuo > 100 msg/s por dispositivo — use MQTT direto do ESP32 (lib <code>PubSubClient</code> ou <code>AsyncMqttClient</code>).</li>
  <li>Comando/controle bidirecional (liga relé, muda setpoint) — latência do webhook + polling do Make > 5 s; MQTT subscrição nativa resolve em <100 ms.</li>
  <li>Dispositivo sem TLS (ESP8266 antigo, Arduino Uno + W5500) — Make não aceita HTTP plano; use n8n/nginx reverse proxy com terminação TLS na borda.</li>
</ul>

<p><strong>Curiosidade de arquitetura:</strong> o app MQTT nativo do Make mantém conexão persistente por cenário ativo. Se você tem 50 cenários publicando no mesmo broker, abre 50 conexões TCP. Em broker shared (CloudMQTT free, EMQX Cloud free), o limite costuma ser 100 conexões. Consolide publicadores em 1 cenário "gateway" que lê do Data Store e publica em lote a cada 10 s.</p>
<p>Para comparar as duas plataformas no papel de orquestrador pesado, veja o cluster <a href="/make-vs-n8n">Make vs n8n</a> — lá tem benchmarks reais de throughput, custos de VPS e curva de aprendizado.</p>

<p>Documentação oficial do app MQTT no Make: <a href="https://www.make.com/en/help/apps/mqtt" target="_blank" rel="noopener noreferrer">MQTT app no Make</a>.</p>

<h2>Perguntas frequentes sobre Make: uso de webhooks para receber dados de dispositivos IoT</h2><h3>O que é um webhook no Make e como ele difere de polling?</h3><p>Webhook no Make é um endpoint HTTP passivo que executa o cenário apenas quando recebe uma requisição POST, diferentemente do polling onde o Make consultaria ativamente o dispositivo em intervalos fixos. Isso economiza operations e reduz latência, pois o fluxo roda sob demanda do sensor.</p><h3>Como enviar dados do ESP32 para o Make via webhook?</h3><p>No ESP32, use <code>WiFiClientSecure</code> + <code>HTTPClient</code> para fazer POST HTTPS na URL do webhook (<code>https://hook.make.com/...</code>) com header <code>Content-Type: application/json</code> e corpo JSON serializado (ex: via ArduinoJson). O Make exige TLS 1.2+, então HTTP plano não funciona.</p><h3>Qual a estrutura JSON ideal para receber no webhook do Make?</h3><p>A estrutura ideal usa tipos numéricos para métricas (temperatura, umidade) e texto para identificadores (device_id), enviando timestamp em epoch milliseconds; no Make, use "Re-determine data structure" após o primeiro envio real para gerar o mapeamento automático.</p><h3>Como proteger meu webhook do Make contra acessos não autorizados?</h3><p>Combine três camadas: token na query string (<code>?token=xxx</code>), header customizado (<code>X-Device-Secret</code>) e campo <code>secret</code> no JSON; valide tudo no módulo Router com filters antes de processar, e guarde segredos no NVS/LittleFS do dispositivo, rotacionando via OTA.</p><h3>O Make suporta webhooks para protocolos MQTT diretamente?</h3><p>O Make não recebe MQTT diretamente no webhook HTTP, mas possui app nativo MQTT para <em>publicar</em> em brokers (Mosquitto, EMQX) após processar o webhook; para ingestão MQTT nativa, use broker externo ou n8n/Node-RED na borda.</p><h3>Como testar o webhook do Make antes de conectar o hardware?</h3><p>Use <code>ngrok</code> ou <code>Cloudflare Tunnel</code> para expor um servidor local (ex: porta 3000) e aponte o webhook do Make para essa URL temporária; simule payloads com Postman/Insomnia testando edge cases (nulos, strings longas, encoding) antes de gravar no hardware.</p><h3>Existe limite de requisições nos webhooks do plano gratuito do Make?</h3><p>Sim, o plano gratuito limita a ~300 requisições/min por IP e 1.000/min global, além de 10.000 operations/mês; implemente backoff exponencial no dispositivo e agrupe leituras em batch para não estourar a cota.</p><h3>Como lidar com falhas de entrega de dados do dispositivo IoT no Make?</h3><p>Ative "Store incomplete executions" no cenário para inspecionar falhas; use Error Handler com "Resume" + "Sleep" + "Retry" nas rotas de escrita e, se persistir, salve o payload em uma tabela <code>dead_letter</code> no Data Store para reprocessamento posterior via cenário agendado.</p>

<h2>Próximos passos: do sensor ao dashboard em minutos</h2><p>Você tem agora o caminho completo: criar o webhook no Make, gravar o firmware seguro no ESP32 com HTTPS e JSON tipado, validar a estrutura de dados com um clique, proteger a entrada com tokens em camadas e escolher onde persistir — Data Store para buffer rápido, Sheets para visualização imediata ou Supabase/PostgreSQL para escala. Testou local com ngrok/Cloudflare? O deploy no hardware vira rotina de minutos, não horas de debug.</p><ul><li><strong>Crie</strong> o Custom Webhook e copie a URL HTTPS.</li><li><strong>Programe</strong> o ESP32 com <code>WiFiClientSecure</code> + ArduinoJson (tipos Number!).</li><li><strong>Proteja</strong> com token na query, header secreto e campo no JSON validados no Router.</li><li><strong>Armazene</strong> no Data Store (buffer), Google Sheets (visão) ou Supabase (SQL/escala).</li><li><strong>Teste</strong> tudo no PC via túnel + Postman antes de flashear.</li><li><strong>Escale</strong> publicando no MQTT para Home Assistant ou encaminhando para n8n self-hosted sem contador de operations.</li></ul><p>Quer ver mais automações reais com sensores, energia e presença? Explore a categoria <a href="/categoria/automacao-iot">Automação IoT</a> ou <a href="/categoria/make-integromat">Make/Integromat</a>.</p>

<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"FAQPage","mainEntity":[{"@type":"Question","name":"O que é um webhook no Make e como ele difere de polling?","acceptedAnswer":{"@type":"Answer","text":"Webhook no Make é um endpoint HTTP passivo que executa o cenário apenas quando recebe uma requisição POST, diferentemente do polling onde o Make consultaria ativamente o dispositivo em intervalos fixos. Isso economiza operations e reduz latência, pois o fluxo roda sob demanda do sensor."}},{"@type":"Question","name":"Como enviar dados do ESP32 para o Make via webhook?","acceptedAnswer":{"@type":"Answer","text":"No ESP32, use WiFiClientSecure + HTTPClient para fazer POST HTTPS na URL do webhook (https://hook.make.com/...) com header Content-Type: application/json e corpo JSON serializado (ex: via ArduinoJson). O Make exige TLS 1.2+, então HTTP plano não funciona."}},{"@type":"Question","name":"Qual a estrutura JSON ideal para receber no webhook do Make?","acceptedAnswer":{"@type":"Answer","text":"A estrutura ideal usa tipos numéricos para métricas (temperatura, umidade) e texto para identificadores (device_id), enviando timestamp em epoch milliseconds; no Make, use Re-determine data structure após o primeiro envio real para gerar o mapeamento automático."}},{"@type":"Question","name":"Como proteger meu webhook do Make contra acessos não autorizados?","acceptedAnswer":{"@type":"Answer","text":"Combine três camadas: token na query string (?token=xxx), header customizado (X-Device-Secret) e campo secret no JSON; valide tudo no módulo Router com filters antes de processar, e guarde segredos no NVS/LittleFS do dispositivo, rotacionando via OTA."}},{"@type":"Question","name":"O Make suporta webhooks para protocolos MQTT diretamente?","acceptedAnswer":{"@type":"Answer","text":"O Make não recebe MQTT diretamente no webhook HTTP, mas possui app nativo MQTT para publicar em brokers (Mosquitto, EMQX) após processar o webhook; para ingestão MQTT nativa, use broker externo ou n8n/Node-RED na borda."}},{"@type":"Question","name":"Como testar o webhook do Make antes de conectar o hardware?","acceptedAnswer":{"@type":"Answer","text":"Use ngrok ou Cloudflare Tunnel para expor um servidor local (ex: porta 3000) e aponte o webhook do Make para essa URL temporária; simule payloads com Postman/Insomnia testando edge cases (nulos, strings longas, encoding) antes de gravar no hardware."}},{"@type":"Question","name":"Existe limite de requisições nos webhooks do plano gratuito do Make?","acceptedAnswer":{"@type":"Answer","text":"Sim, o plano gratuito limita a ~300 requisições/min por IP e 1.000/min global, além de 10.000 operations/mês; implemente backoff exponencial no dispositivo e agrupe leituras em batch para não estourar a cota."}},{"@type":"Question","name":"Como lidar com falhas de entrega de dados do dispositivo IoT no Make?","acceptedAnswer":{"@type":"Answer","text":"Ative Store incomplete executions no cenário para inspecionar falhas; use Error Handler com Resume + Sleep + Retry nas rotas de escrita e, se persistir, salve o payload em uma tabela dead_letter no Data Store para reprocessamento posterior via cenário agendado."}}]},{"@type":"Article","headline":"Make: uso de webhooks para receber dados de dispositivos IoT","description":"Make: uso de webhooks para receber dados de dispositivos IoT: receba dados do ESP32/Arduino via HTTPS. Código, segurança, JSON parse, armazenamento e arquitetura MQTT/n8n. Passo a passo.","author":{"@type":"Organization","name":"automacao.art.br"},"publisher":{"@type":"Organization","name":"automacao.art.br"},"inLanguage":"pt-BR"},{"@type":"HowTo","name":"Make: uso de webhooks para receber dados de dispositivos IoT","description":"Make: uso de webhooks para receber dados de dispositivos IoT: receba dados do ESP32/Arduino via HTTPS. Código, segurança, JSON parse, armazenamento e arquitetura MQTT/n8n. Passo a passo.","step":[{"@type":"HowToStep","name":"Criar o webhook no Make","text":"Adicione módulo Webhooks > Custom Webhook, nomeie, salve, copie a URL HTTPS e rode Run once para ativar escuta."},{"@type":"HowToStep","name":"Configurar o ESP32/Arduino para envio HTTPS","text":"Use WiFiClientSecure + HTTPClient + ArduinoJson. Envie POST com Content-Type: application/json para a URL do webhook com token na query string. Valide certificado TLS em produção."},{"@type":"HowToStep","name":"Definir Data Structure no Make","text":"Após primeiro envio real, clique Re-determine data structure no módulo Webhook. Ajuste tipos: Number para métricas, Text para IDs."},{"@type":"HowToStep","name":"Implementar segurança em camadas","text":"Valide token (query), header X-Device-Secret e campo secret no JSON via Router filters antes de qualquer processamento."},{"@type":"HowToStep","name":"Escolher e configurar armazenamento","text":"Roteie via Router para Data Store (buffer), Google Sheets (visualização) ou Supabase/PostgreSQL (escala). Implemente Error Handler com retry e dead-letter."},{"@type":"HowToStep","name":"Testar localmente com túnel público","text":"Use ngrok ou Cloudflare Tunnel para expor localhost. Simule payloads normais e edge cases com Postman/Insomnia antes do deploy no hardware."},{"@type":"HowToStep","name":"Monitorar limites e erros","text":"Ative Store incomplete executions. Trate 429 (backoff), 408 (mova processamento pesado), 400 (valide JSON no device), 502/504 (retry + dead-letter)."},{"@type":"HowToStep","name":"Arquitetura avançada: ponte para MQTT/n8n","text":"Use app MQTT nativo para publicar no broker (Home Assistant) ou HTTP Request para n8n self-hosted processar pesado sem custos de operations."}]}]}</script>