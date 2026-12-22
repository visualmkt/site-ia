---
title: "Quem criou a internet: a história da ARPANET explicada"
description: "Descubra quem criou a internet: da ARPANET 1969 a TCP/IP, Web e chegada ao Brasil. História técnica para quem automatiza com IA."
cluster: "historia"
formato: "história da tecnologia"
pubDate: 2026-12-22
image: "https://www.automacao.art.br/images/posts/quem-criou-internet-historia-arpnet.jpg"
imageAlt: "Mapa da ARPANET 1969 com nós iniciais"
draft: false
---

<article>
<h2>Quem criou a internet: a história da ARPANET</h2>
<p>A internet não tem um único inventor: quem criou a internet a história da arpanet começa com a ARPANET, rede financiada pelo DARPA dos EUA que ativou seu primeiro nó na UCLA em 29 de outubro de 1969. A comutação de pacotes — base técnica da rede — foi concebida independentemente por Paul Baran (RAND), Donald Davies (NPL) e Leonard Kleinrock (UCLA). Larry Roberts transformou a teoria em arquitetura prática ao liderar o projeto da ARPANET.</p>

<p>Entender essa origem muda como você projeta automações hoje: cada webhook, API ou agente IA roda sobre protocolos decididos há 50 anos por engenheiros que otimizavam latência em links de 50 kbps. A história não é curiosidade — é debug de arquitetura.</p>

<h2>Quem criou a internet? A origem da ARPANET</h2>

<p>A ARPANET entrou no ar com quatro nós: UCLA, Stanford Research Institute, UC Santa Barbara e Universidade de Utah. O primeiro pacote cruzou a rede às 22h30 do dia 29/10/1969 — a mensagem "LOGIN" travou no "LO" porque o sistema caiu após duas letras. Kleinrock mediu o atraso de 0,5 segundo e provou que comutação de pacotes funcionava em escala real.</p>

<p>Roberts contratou a BBN Technologies para construir os IMPs (Interface Message Processors), os primeiros roteadores da história. Cada IMP custava US$ 80 mil em 1969 (≈ R$ 600 mil hoje) e processava 50 kbps. A curiosidade que só quem opera rede sabe: o IMP 1 na UCLA ainda existe no Museu de História da Computação em Mountain View, com a placa original de interface serial RS-232C que você pode fotografar.</p>

<p>O DARPA financiou tudo porque queria comunicação militar sobrevivente a ataques nucleares — daí a topologia em malha sem centro único. Essa decisão arquitetural de 1969 ainda dita como você desenha tolerância a falhas em <a href="https://automacao.art.br/historia/historia-da-automacao/">automação industrial moderna</a>. Leia mais na <a href="https://pt.wikipedia.org/wiki/ARPANET" target="_blank" rel="noopener noreferrer">Wikipedia sobre ARPANET</a>.</p>

<h2>Os pais da internet: Vint Cerf, Bob Kahn e a criação do TCP/IP</h2>

<p>Vint Cerf e Bob Kahn publicaram "A Protocol for Packet Network Intercommunication" em maio de 1974 na IEEE Transactions on Communications. O artigo definiu TCP (Transmission Control Program) — depois dividido em TCP e IP — para interconectar redes heterogêneas: ARPANET, SATNET, PRNET. A RFC 675 (dez/1974) foi a primeira especificação; as RFC 791 (IP) e RFC 793 (TCP) de setembro de 1981 viraram padrão obrigatório.</p>

<p>O "flag day" de 1º de janeiro de 1983 migrou toda a ARPANET do NCP para TCP/IP em 24 horas — sem downtime planejado. Cerf e Kahn escreveram o rascunho do cabeçalho TCP em um guardanapo de papel durante um voo; o campo "window size" de 16 bits limitava janela a 64 KB, gargalo que só o RFC 1323 (1992) resolveu com window scaling. Hoje você ajusta isso no <code>sysctl net.ipv4.tcp_window_scaling</code> sem saber que nasceu de uma conta de guardanapo.</p>

<p>Os fundamentos teóricos vêm de <a href="https://automacao.art.br/historia/quem-foi-alan-turing/">Alan Turing</a> e sua máquina universal — a ideia de que um protocolo genérico roda sobre qualquer hardware. O <a href="https://automacao.art.br/historia/teste-de-turing-o-que-e/">teste de Turing</a> também ecoa na camada de aplicação: você confia no HTTP porque o handshake TCP garante entrega ordenada, não porque "parece humano".</p>

<h2>Da ARPANET à NSFNET: a expansão da rede acadêmica</h2>

<p>A NSFNET entrou em operação em 1986 com backbone de 56 kbps ligando seis centros de supercomputação (San Diego, Illinois, Pittsburgh, Cornell, Princeton, Michigan). Em 1988 subiu para T1 (1,544 Mbps) e em 1991 para T3 (44,736 Mbps) — velocidade que permitiu o tráfego da World Wide Web. A política de "uso aceitável" da NSF proibia comércio; a liberação comercial só veio em 1995 quando a NSF desligou o backbone e passou para provedores privados.</p>

<table>
<tr><th>Ano</th><th>Marco</th><th>Detalhe técnico</th></tr>
<tr><td>1969</td><td>ARPANET online</td><td>4 nós, 50 kbps, NCP</td></tr>
<tr><td>1974</td><td>TCP/IP proposto</td><td>Cerf/Kahn RFC 675</td></tr>
<tr><td>1983</td><td>Flag day TCP/IP</td><td>Migração NCP→TCP/IP</td></tr>
<tr><td>1986</td><td>NSFNET ativa</td><td>56 kbps, 6 supercomputadores</td></tr>
</table>

<p>Programadoras como <a href="https://automacao.art.br/historia/quem-foi-grace-hopper/">Grace Hopper</a> já padronizavam compiladores (COBOL) e ferramentas de rede na década de 70 — o primeiro "ping" moderno (ICMP echo) surgiu em 1983 por Mike Muuss, mas a cultura de RFCs abertos e revisão por pares deve muito ao modelo de colaboração que Hopper defendia no CODASYL. Curiosidade de operador: o backbone NSFNET usava roteadores Fuzzball (PDP-11 modificados) que você configurava via console serial a 9600 baud — sem SSH, sem web interface, só terminal burro e café forte.</p>

<h2>O nascimento da World Wide Web: Tim Berners-Lee e o CERN</h2>

<p>Tim Berners-Lee entregou a proposta "Information Management: A Proposal" em março de 1989 no CERN. Em dezembro de 1990 rodou o primeiro navegador/editor WorldWideWeb (mais tarde renomeado Nexus) em um NeXTcube — o mesmo hardware que Steve Jobs vendia por US$ 6.500. O primeiro servidor HTTP ouvia na porta 80 em <code>info.cern.ch</code>; a primeira página explicava o próprio projeto e ainda está no ar no mesmo endereço.</p>

<p>Três invenções simultâneas: HTML (marcação baseada em SGML), HTTP/0.9 (uma linha: <code>GET /pagina.html</code>), e URI (então chamado UDIs). A Web não é a Internet — a Internet é a camada de transporte (TCP/IP, cabos, roteadores); a Web é uma aplicação que roda sobre ela, igual a e-mail (SMTP) ou transferência de arquivos (FTP). Confundir as duas faz você culpar "a internet" quando o problema é certificado TLS expirado no servidor web.</p>

<p>O navegador Mosaic 1.0 (NCSA, janeiro de 1993) popularizou imagens inline com a tag <code>&lt;img&gt;</code> — antes, imagens abriam em janela separada. Marc Andreessen, autor do Mosaic, fundou a Netscape em abril de 1994; o IPO em agosto de 1995 valia US$ 2,9 bi e iniciou a bolha pontocom. <a href="https://automacao.art.br/historia/quem-foi-ada-lovelace/">Ada Lovelace</a> previu em 1843 que máquinas manipulariam símbolos, não só números — o HTML é exatamente isso: símbolos estruturados que navegadores transformam em interface. Curiosidade de quem viu o Mosaic rodar: ele travava se a tag <code>&lt;img&gt;</code> não tivesse <code>HEIGHT</code> e <code>WIDTH</code> — o layout engine não fazia reflow progressivo, então a página "piscava" a cada imagem carregada.</p>

<h2>Como a internet chegou ao Brasil: marcos e infraestrutura</h2>

<p>A primeira conexão TCP/IP do Brasil entrou no ar em 13 de junho de 1991: um link de 64 kbps entre a FAPESP (São Paulo) e a Universidade de Maryland (EUA), operado pela RNP (Rede Nacional de Pesquisa). O domínio <code>.br</code> foi delegado ao Comitê Gestor da Internet no Brasil (CGI.br) em 1995; o primeiro registro foi <code>hp.com.br</code> em 18 de abril de 1995, seguido por <code>usp.br</code> e <code>unicamp.br</code> no mesmo mês.</p>

<p>A liberação comercial ocorreu em maio de 1995 com a Portaria 1.063 do Ministério das Comunicações, autorizando provedores privados (BSB, Mandic, UOL, iG) a vender acesso discado. Em 1996 o backbone da RNP migrou para 2 Mbps (E1) ligando 12 capitais; hoje o backbone acadêmico roda a 100 Gbps com anéis de proteção óptica. A latência São Paulo–Nova York caiu de 350 ms (1991, via satélite Intelsat) para 110 ms (2024, cabos submarinos Seabras-1 e BRUSA).</p>

<table>
<tr><th>Ano</th><th>Marco brasileiro</th><th>Detalhe técnico</th></tr>
<tr><td>1991</td><td>Primeiro link TCP/IP</td><td>FAPESP–Maryland, 64 kbps</td></tr>
<tr><td>1995</td><td>Domínio .br delegado</td><td>Primeiro registro: hp.com.br</td></tr>
<tr><td>1995</td><td>Liberação comercial</td><td>Portaria 1.063, provedores discados</td></tr>
<tr><td>1996</td><td>Backbone RNP 2 Mbps</td><td>12 capitais, E1</td></tr>
<tr><td>2000</td><td>IX.br ativo</td><td>Ponto de troca de tráfego em SP</td></tr>
<tr><td>2012</td><td>Marco Civil da Internet</td><td>Lei 12.965, neutralidade de rede</td></tr>
<tr><td>2020</td><td>Backbone 100 Gbps</td><td>Anéis ópticos, 27 PoPs</td></tr>
</table>

<p>Curiosidade de quem operou provedor nos anos 90: o primeiro modem bancário no Brasil foi um USRobotics Courier V.34 de 28,8 kbps que custava R$ 1.200 (≈ US$ 1.100) — você configurava <code>AT&F&C1&D2S0=1</code> no HyperTerminal e rezava para a linha telefônica não ter ruído. A chegada da internet coincidiu com os primeiros experimentos de redes neurais no país; veja a <a href="https://automacao.art.br/historia/linha-do-tempo-da-inteligencia-artificial/">linha do tempo da inteligência artificial</a> para cruzar as datas.</p>

<h2>Linha do tempo resumida: marcos decisivos da internet</h2>

<p>Dez eventos que definiram a arquitetura que você usa hoje em webhooks, APIs e agentes autônomos.</p>

<table>
<tr><th>Ano</th><th>Evento</th><th>Impacto técnico direto</th></tr>
<tr><td>1969</td><td>ARPANET online</td><td>Primeira comutação de pacotes em produção</td></tr>
<tr><td>1974</td><td>TCP/IP proposto (RFC 675)</td><td>Interconexão de redes heterogêneas</td></tr>
<tr><td>1983</td><td>Flag day TCP/IP + DNS (RFC 882/883)</td><td>Fim do NCP, nascimento de nomes legíveis</td></tr>
<tr><td>1986</td><td>NSFNET ativa</td><td>Backbone acadêmico que escalou para a Web</td></tr>
<tr><td>1990</td><td>World Wide Web (CERN)</td><td>HTTP/HTML/URI — aplicação sobre TCP/IP</td></tr>
<tr><td>1993</td><td>Mosaic 1.0 (NCSA)</td><td>Imagens inline, popularização gráfica</td></tr>
<tr><td>1994</td><td>Netscape Navigator + SSL 2.0</td><td>Comércio eletrônico viável (HTTPS)</td></tr>
<tr><td>1998</td><td>Google fundado</td><td>Indexação em escala, PageRank</td></tr>
<tr><td>2004</td><td>Facebook / Web 2.0</td><td>Conteúdo gerado por usuário, APIs abertas</td></tr>
<tr><td>2008</td><td>IPv6 + IoT explode</td><td>Endereçamento para bilhões de dispositivos</td></tr>
</table>

<p>O paralelismo com a automação industrial é direto: cada salto de protocolo (NCP→TCP/IP, HTTP/0.9→HTTP/2, IPv4→IPv6) equivale a trocar o barramento de uma fábrica sem parar a esteira. Veja a <a href="https://automacao.art.br/historia/historia-da-automacao/">história da automação da máquina a vapor à IA</a> para comparar as curvas de adoção.</p>

<h2>Por que entender a história da internet importa para automação e IA</h2>

<p>Cada webhook que você dispara no n8n, cada chamada de API a um LLM na nuvem, cada agente que faz <code>function calling</code> roda sobre decisões de 1974: janela de congestionamento TCP, handshake de três vias, MTU de 1.500 bytes. Se você ignora o <code>TCP_NODELAY</code> (desliga algoritmo de Nagle), seu webhook de 200 bytes espera 40 ms desnecessários — em 1.000 chamadas/dia são 40 segundos de latência pura que somam 20 horas/mês.</p>

<p>Exemplo prático: você integra um agente IA via HTTP POST JSON para <code>https://api.openai.com/v1/chat/completions</code>. O payload de 4 KB fragmenta em 3 pacotes TCP; se o servidor tem <code>tcp_sack=1</code> (RFC 2018) e o link tem 0,5% de perda, a retransmissão seletiva evita reenviar os 3 pacotes — só o perdido. Sem SACK, o RTO (Retransmission Timeout) dobra a cada falha (exponential backoff) e seu <code>timeout: 30s</code> no n8n estoura antes da resposta chegar.</p>

<ul>
<li>Configure <code>sysctl net.ipv4.tcp_sack=1</code> no host que origina webhooks — ganho imediato em redes instáveis.</li>
<li>Use <code>Connection: keep-alive</code> e HTTP/2 multiplexado: evita handshake TLS novo a cada request (1-RTT TLS 1.3 = ~30 ms a menos).</li>
<li>Defina <code>Content-Length</code> ou <code>Transfer-Encoding: chunked</code> — sem isso, o servidor não sabe onde o body termina e segura a conexão.</li>
<li>Monitore <code>tcpretrans</code> e <code>tcpoutoforder</code> no <code>netstat -s</code>: picos indicam MTU errado (PPPoE costuma exigir 1.492).</li>
</ul>

<p>Curiosidade de quem debuga isso em produção: o cabeçalho <code>X-Forwarded-For</code> que seu load balancer injeta foi padronizado informalmente em 1999 pelo Squid Cache — não existe RFC oficial, mas todo WAF e rate-limiter confia nele. Se você roda agentes IA que chamam ferramentas externas via <code>function calling</code>, a cadeia de confiança TCP→TLS→HTTP→JSON→schema validation é a mesma pilha que o Mosaic usava em 1993, só que com <code>application/json</code> no lugar de <code>text/html</code>. Para cruzar a evolução dos modelos que hoje rodam nessas APIs, consulte a <a href="https://automacao.art.br/historia/linha-do-tempo-da-inteligencia-artificial/">linha do tempo da inteligência artificial</a>; para ver como a automação industrial passou pelos mesmos ciclos de padronização de protocolo, leia a <a href="https://automacao.art.br/historia/historia-da-automacao/">história da automação da máquina a vapor à IA</a>.</p>

<h2>Perguntas frequentes sobre quem criou a internet a história da arpanet</h2>
<h3>Quem são considerados os pais da internet?</h3><p>Vint Cerf e Bob Kahn são reconhecidos como os pais da internet por criarem o protocolo TCP/IP em 1974, que permitiu interconectar redes heterogêneas. Leonard Kleinrock, Larry Roberts, Paul Baran e Donald Davies também são pioneiros fundamentais pela teoria e implementação da comutação de pacotes.</p>
<h3>O que foi a ARPANET e quando surgiu?</h3><p>A ARPANET foi a primeira rede de comutação de pacotes operacional, financiada pelo DARPA dos EUA, com seu primeiro nó ativado na UCLA em 29 de outubro de 1969. Ela conectou inicialmente quatro universidades e serviu como bancada de testes para os protocolos que viriam a formar a internet moderna.</p>
<h3>Qual a diferença entre ARPANET e a World Wide Web?</h3><p>A ARPANET é a infraestrutura de rede (camada de transporte baseada em TCP/IP), enquanto a World Wide Web é uma aplicação que roda sobre essa infraestrutura, criada por Tim Berners-Lee em 1990 no CERN usando HTTP, HTML e URIs. A internet existe desde 1969; a Web só surgiu 21 anos depois.</p>
<h3>Como o TCP/IP permitiu a expansão da rede?</h3><p>O TCP/IP criou um padrão universal de endereçamento e roteamento que permitiu interconectar redes fisicamente diferentes (ARPANET, SATNET, PRNET, depois NSFNET e redes comerciais). A migração obrigatória de 1º de janeiro de 1983 ("flag day") estabeleceu o TCP/IP como língua comum, viabilizando a internet global.</p>
<h3>Quando a internet chegou ao Brasil?</h3><p>O primeiro link TCP/IP do Brasil entrou em operação em 13 de junho de 1991, conectando a FAPESP em São Paulo à Universidade de Maryland nos EUA a 64 kbps. O domínio .br foi delegado em 1995 e o acesso comercial liberado no mesmo ano pela Portaria 1.063.</p>
<h3>Por que a história da internet é relevante para automação e IA?</h3><p>Decisões de 1974 (janela TCP, handshake de três vias, MTU 1500 bytes) ditam a latência e confiabilidade de cada webhook, API e chamada a LLM hoje. Conhecer a pilha TCP→TLS→HTTP→JSON permite otimizar timeouts, keep-alive, SACK e multiplexação HTTP/2, reduzindo falhas em agentes autônomos.</p>
<h3>Quais foram os principais marcos da evolução da internet?</h3><p>ARPANET 1969 (primeira comutação de pacotes), TCP/IP 1974/1983 (protocolo universal), DNS 1983 (nomes legíveis), NSFNET 1986 (backbone acadêmico), World Wide Web 1990 (HTTP/HTML), Mosaic 1993 (navegador gráfico), Netscape/SSL 1994 (comércio seguro), Google 1998 (busca em escala), Web 2.0 2004 (APIs abertas), IPv6/IoT 2008 (bilhões de dispositivos).</p>

<h2>A rede que aprendeu a se consertar sozinha</h2>
<p>Da mensagem "LO" truncada em 1969 aos agentes de IA que orquestram milhares de APIs por segundo, a internet evoluiu mantendo o mesmo princípio: protocolos abertos, tolerância a falhas e interoperabilidade acima de vendor lock-in. Cada camada — TCP, IP, DNS, HTTP, TLS — foi um acordo social codificado em RFCs, não um decreto corporativo.</p>
<ul>
<li><strong>1969:</strong> ARPANET prova que comutação de pacotes funciona em produção.</li>
<li><strong>1974/1983:</strong> TCP/IP vira língua universal das redes heterogêneas.</li>
<li><strong>1990/1993:</strong> Web e Mosaic transformam infraestrutura em interface humana.</li>
<li><strong>1991/1995:</strong> Brasil conecta-se e abre para o comércio.</li>
<li><strong>Hoje:</strong> Sua automação roda sobre decisões de 50 anos atrás — conhecê-las é vantagem competitiva.</li>
</ul>
<p>Quer ver como a automação industrial passou pelos mesmos ciclos de padronização? Explore a <a href="/historia/">categoria História da Automação</a> e cruze as linhas do tempo.</p>
</article>

