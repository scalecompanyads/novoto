# LP NOVOTO Premium (Direto PV)

Solicitante: Jeferson · Webdesigner: Paulo Jr
Página: `lp/index.html` (HTML estático; só depende do Google Fonts e do YouTube no clique do vídeo)

## 1. Estratégia e promessa central

- **H1 (igual ao anúncio):** "O preço caiu R$ 700,10 cinco dias depois da compra." O subtítulo completa: "O cartão usado tinha um benefício para pedir essa diferença de volta. E quase ninguém sabe disso." Mantém o message match com o criativo.
- **Promessa:** a NOVOTO acompanha suas compras e te avisa antes de o prazo acabar, já com os documentos e o passo a passo. Você só age quando for avisado.
- **Alavanca:** custo da inação ("quanto você já deixou na mesa?") contra um preço baixo (R$ 8,08/mês). Um único aviso já paga o ano.
- **Mecanismo de confiança:** comparação com "fazer sozinho" (site da bandeira), "não pedimos o número do cartão", depoimentos reais, mídia e garantia de 7 dias.
- **Limite claro:** a página não promete valores nem devolução. Isso aparece no FAQ, nas notas e no rodapé.
- **Conversão:** um caminho só, o checkout da Hubla, com o mesmo CTA em todos os botões: "Garantir minha assinatura".

## 2. Estrutura da página

| # | Seção | Função |
|---|---|---|
| 0 | Barra de lançamento | Colada no hero, arredondada: 1.000 primeiros, preço congelado + bônus |
| 1 | Hero + VSL | Em coluna centralizada: selo, H1 do anúncio, subtítulo, VSL vertical grande e um botão |
| 2 | Na mídia | Carrossel 3D com as 5 matérias (O Globo, Veja Rio, Canaltech x2, Panrotas), com link para cada uma |
| 3 | O problema (bento) | 5 situações de dinheiro perdido + "ninguém te avisa na hora certa" |
| 4 | Como funciona | 4 etapas: fotografa, envia a apólice, segue a vida, age no aviso |
| 5 | O que você recebe | Carrossel com 6 avisos ilustrados (preço, garantia, roubo, seguro bônus, nota, WhatsApp) |
| 6 | NOVOTO x fazer sozinho | Tabela comparativa + "será que o meu cartão tem?" (Gold a Infinite) |
| 7 | Depoimentos | 3 relatos reais + números (84 mil+, 2018, 3 continentes) |
| 8 | Oferta | História do fundador + card de preço (R$ 96,90/ano, 6x, bônus, vagas) |
| 9 | Garantia | 7 dias, com o mascote |
| 10 | FAQ | As 8 objeções do briefing + pagamento/cancelamento + próximo passo |
| 11 | CTA final | "Comece a ser avisado do que o seu cartão oferece." |
| 12 | Rodapé | Avisos legais, CNPJ, links legais, WhatsApp |
| — | Botão flutuante | Aparece depois do hero e some na oferta e no CTA final |

## 3. Copy

Toda a copy está no `index.html`. Ela usa só o briefing e o que já está publicado em novoto.com.br/premium (depoimentos, números, história do fundador, respostas do FAQ).

- **CTA (todos os botões):** "Garantir minha assinatura"
- **Âncora de preço:** "R$ 8,08/mês no plano anual · 7 dias de garantia"
- **Fechamento:** "Comece a ser avisado do que o seu cartão oferece."

## 4. Visual e hierarquia

O layout é o mesmo da LP da Instamarcas: hero em card arredondado, cards flutuantes em arco 3D, faixa rolante em cilindro, títulos centralizados com pílulas de ícone, bento, bloco escuro de etapas e carrossel com setas. Só a identidade foi trocada para a da NOVOTO.

- **Cores (tiradas do site):** navy `#0A1226`, azul `#213C6E`, azul escuro `#1E2A44`, coral `#F44B3B` → laranja `#F58A4B`, pêssego `#F8C0AA` e coral claro `#FFE7E3`. Botões principais em coral, brancos sobre o fundo escuro.
- **Tipografia:** Oswald em caixa alta nos títulos e Poppins no texto, as mesmas do site.
- **Anéis:** o símbolo da marca (anel coral e azul) vira elemento decorativo em CSS.
- **Imagens da NOVOTO:** telas do app, avatares, mascote (na garantia) e logo.
- **VSL:** começa rodando mudo em loop. No clique, recomeça do início com som. "Ative o som" fica em cima do player.
- **Celular:** texto, botão e vídeo empilhados; vídeo em formato vertical (9:16), mostrando só o centro do player; botão flutuante em barra fixa.

## 5. Pontos técnicos, integrações e pendências

**Já feito**
- GTM `GTM-NZNHW5SJ` com o snippet padrão no `<head>` e o `<noscript>` no `<body>`. O código do briefing era um snippet de gtag.js apontando para gtm.js e repetido no body: não funcionaria como GTM, por isso foi trocado.
- Checkout: `https://pay.hub.la/IxU8fdyqvGGIiu6FDcBl`, configurado em um lugar só no script (`CHECKOUT_URL`). O `_gl=...` do link enviado não foi fixado: ele é gerado por sessão pelo linker do Google. UTMs, fbclid e gclid da URL são repassados para o checkout.
- Eventos no dataLayer: `clique_checkout` (com `cta_posicao`), `vsl_play`, `clique_whatsapp` e `faq_abrir`.
- VSL pela API do YouTube (bEZPjODeSrE, youtube-nocookie): roda mudo em loop e, no clique, volta ao início com som. O player só funciona servido por http(s); aberto como arquivo local, o YouTube devolve "Erro 153" (a capa fica por cima até o vídeo tocar).

**Pendências**
1. **Contador de vagas (358 de 1.000):** número copiado da página atual. Confirmar o número real antes de publicar ou desligar em `VAGAS.visivel`.
2. **Hubla:** configurar o redirect pós-compra para a página de obrigado da NOVOTO (confirmar a URL) e conferir se o parcelamento continua em 6x de R$ 18,00.
3. **GTM:** criar no container as tags de Meta Pixel (a página atual tem o pixel `1376794917683824` direto no código) e de Google Ads, com conversão disparada pela página de obrigado ou pelo webhook da Hubla, e ativar o cross-domain com `pay.hub.la`.
4. **Página de obrigado:** existe? Precisa ter os links da App Store e do Google Play e o WhatsApp. Se não existir, dá para fazer no mesmo visual.
5. **Mídia:** a página lista O Globo, Veja Rio, Canaltech e Panrotas (como no site). O briefing cita só os três primeiros. Confirmar o Panrotas.
6. **WhatsApp:** usado o número do site (55 24 99954-4444). Confirmar.
7. **Domínio e hospedagem:** definir onde a página vai ficar e subir a pasta `lp/` inteira.

## Ajuste de copy (18/12/2026, pedido do Jeferson no WAR)

Copy reescrita conforme o doc "AJUSTE | NOVOTO PREMIUM - AJUSTE DE PÁGINA DE VENDAS": hero novo (benefícios do cartão e do seguro), benefícios, como funciona, identificação, quebra de crença, depoimento do fundador, solução (6 cards), conheça a NOVOTO (4 telas), funcionamento (3 etapas), comparação sem/com NOVOTO, prova social (desde 2024), para quem é, oferta (12 meses) e garantia. FAQ ganhou "O que acontece com os meus dados?" (Microsoft for Startups/Azure). CTAs: "Quero descobrir essas vantagens", "Quero conhecer a NOVOTO" e "Quero assinar o NOVOTO PREMIUM", todos para o checkout.

Pendência: a seção "Conheça a NOVOTO" usa a imagem das telas que já existia; para mostrar as 4 telas separadas, faltam os prints do app.

## Ajuste de copy (22/12/2026, pedido do Jeferson no WAR)

Copy e estrutura conforme o doc "NOVOTO - AJUSTES - 22/12". A página caiu para 8 seções: hero com avisos, problema e desejo, como funciona, benefícios, prova social, oferta (com fundador e garantia), FAQ (mantido) e fechamento. CTA único: "Quero parar de perder dinheiro". Saíram: identificação, quebra de crença, solução, conheça a NOVOTO, comparação, para quem é e o bloco separado de garantia.

Mantidos sem estar no doc: o vídeo (VSL) no hero e as matérias da mídia, agora dentro da prova social.

Imagens dos cards de problema: Magnific/Freepik, itens 34587878 (TV), 14707638 (celular) e 13486762 (chaveiro), baixados pela conta do Paulo. Versões de 626 px.

## Ajuste de copy (23/12/2026, pedido do Jeferson no WAR)

- Hero com headline e subheadline novas (cartão ou seguro).
- Problema: mais dois cards (ar-condicionado e geladeira/fogão/máquina de lavar).
- Nova dobra "Seguro residencial" depois dos benefícios, com fotos dos eletrodomésticos e CTA próprio "Quero descobrir o que meu seguro cobre" (checkout, `cta_posicao: seguro-residencial`).
- Imagens: Magnific/Freepik, itens 28871520, 29242929, 13377207, 29242942 e 19002692.
