# Projeto Maués para Cristo — página de divulgação

Página estática, responsiva e 100% offline criada a partir dos cinco PDFs do projeto
(Banners e Folders). Todo o conteúdo — textos, números, comunidades, necessidades,
dados bancários e contatos — foi transcrito dos PDFs; as imagens foram extraídas
dos próprios arquivos e tratadas para a web.

---

## 1. Como abrir

- Dê **duplo clique em `index.html`** (abre em qualquer navegador moderno, direto do
  computador ou de um pendrive — não precisa de internet, servidor nem instalação).
- Para testar como site publicado, basta subir a pasta para qualquer hospedagem
  estática (veja a seção 6).

## 2. O que tem na pasta

```
maues_para_cristo_site/
├─ index.html                  ← a página inteira (HTML + CSS + JS embutidos, ~119 KB)
├─ LEIA-ME.md                  ← este arquivo
└─ assets/                     ← 47 arquivos, ~2,9 MB no total
   ├─ fraunces-*.woff2 (3)     ← títulos (Fraunces 500/600/600 itálico)
   ├─ inter-*.woff2 (4)        ← textos (Inter 400/500/600/700)
   ├─ favicon.svg
   ├─ topo-canoe.webp          ← imagem de topo, em largura total (canoa com "Maués para Cristo", 1906×883)
   ├─ hero-maues.webp          ← foto de abertura (Maués / Rio Maués-Açu)
   ├─ logo-projeto.webp        ← logotipo original (versão para fundo claro)
   ├─ logo-projeto-claro.webp  ← logotipo original (versão para fundo escuro)
   ├─ rio-canoa.webp           ← fundo da seção "Como ajudar"
   ├─ barco-madeira.webp       ← foto da seção "O projeto"
   ├─ mapa-maua.webp, mapa-amazonas.webp
   ├─ qr-pix.png               ← QR Code do PIX (480×480, 2,6 KB)
   ├─ com-*.webp (4)           ← comunidade: Mucajá, Ebenezer, Vila Nova, Monte Sinai
   ├─ ev-*.webp (10)           ← pilar 01 · Evangelismo
   ├─ soc-*.webp (8)           ← pilar 02 · Assistência médica e social
   ├─ form-*.webp (2)          ← pilar 03 · Formação de liderança
   └─ semeador-*.webp (6)      ← render, barco antigo e fotos da obra
```

Nenhuma imagem, fonte ou script é carregado da internet. A única URL externa da
página é o link para `https://www.mauesparacristo.com.br` no rodapé (só é acionado
se a pessoa clicar; não gera requisição ao abrir).

## 3. Estrutura da página

1. **Imagem de topo** — canoa de madeira em águas verdes com a frase "Maués para Cristo",
   ocupando toda a largura da página, logo abaixo do cabeçalho e sem recortes.
   Em seguida vem a **abertura** — foto de Maués, chamada, botões "Conhecer o projeto" /
   "Quero fazer parte" e os números 197 · 127 · 750.
2. **Faixa do versículo** — "Mas, sobre a tua palavra, lançarei a rede." (Lucas 5:5), o
   mesmo do logotipo.
3. **O projeto** — história desde 1994, o que é feito nas comunidades, citação
   "A evangelização dos ribeirinhos é uma prioridade do Reino!" e logotipo em selo.
4. **Maués em números** — 66.159 habitantes (IBGE 2021), 34.000 na área rural, 197
   comunidades, 6.500 famílias, 8 % de evangélicos, 20 min a 20 h de barco; barra
   70 comunidades com igreja × 127 sem presença evangélica; vilarejos de 5 a 130
   famílias (25 a 650 pessoas); infográfico de área (Maués 39.973 km² × Alagoas
   27.830 km²); faixa da Amazônia (10.000 comunidades / 7.000 sem o evangelho) e mapa
   do Amazonas (62 municípios, 1.100 rios).
5. **Comunidades alcançadas** — Mucajá (120 famílias · 68 km · 5 h), Ebenezer
   (12 famílias · 80 km · 6h30), Vila Nova (71 famílias · 106 km · 8 h) e Monte Sinai
   (47 famílias · 138 km · 12 h), com nota detalhada sobre Monte Sinai.
6. **O trabalho** — três pilares: Evangelismo (10 fotos), Assistência médica e social
   (8 fotos, números dos últimos 4 anos e procedimentos) e Formação de liderança
   (2 fotos; curso de 2,5 anos, 10 encontros de 4 dias).
7. **Barco Semeador** — em construção; alcance previsto (04 rios, 22 comunidades,
   750 famílias, 05 congregações); Barco Mensageiro da Paz (24 anos); fotos da obra;
   necessidades em 4 frentes + painel "Outras necessidades do projeto" (8 itens do folder).
8. **Como ajudar** — mantenedor, voluntário, parceria e oração; contatos; cartão de
   doação com QR Code e chave PIX (com botão copiar), favorecido e dados do Banco do Brasil.
9. **Rodapé** — logo, navegação, contato, dados para doação.
10. **Recursos interativos** — menu mobile em tela cheia, galeria ampliável (lightbox)
    para as 33 imagens, botão "voltar ao topo", barra de progresso de leitura e aviso
    (toast) ao copiar PIX/agência/conta.

## 4. Origem dos dados

| PDF (pasta `Maués`, original) | O que foi usado na página |
|---|---|
| `Banner Informações Gerais - MAUÉS PARA CRISTO.pdf` | História desde 1994; 66.159 habitantes; 34.000 na área rural; 197 comunidades; 6.500 famílias; 8 % de evangélicos; 20 min–20 h; 70 × 127; 5–130 famílias (25–650 pessoas); infográfico de área; 10.000 × 7.000 comunidades na Amazônia; 62 municípios e 1.100 rios; contatos telefônicos |
| `Banner Semeador - MAUÉS PARA CRISTO.pdf` | Barco Semeador em construção; 04 rios, 22 comunidades, 750 famílias, 05 congregações; Barco Mensageiro da Paz (24 anos); render e fotos da obra; necessidades (finalizar o barco, primeira viagem Manaus/Maués, evangelização, desenvolvimento do trabalho); dados do Banco do Brasil e PIX |
| `Banner Social - MAUÉS PARA CRISTO.pdf` | Pilar 02 — assistência médica e social: textos, fotos e números dos últimos 4 anos (04 viagens com médicos, +1.400 atendimentos, 03 poços perfurados) |
| `Folder das Ativides.pdf` | Pilar 01 — evangelismo (texto, fotos e legendas); procedimentos (higiene bucal, pequenas cirurgias, parto, clínica médica, distribuição de óculos, oftalmologia); pilar 03 — formação de liderança (texto, 2019, 2,5 anos, 10 encontros, 4 dias, fotos); comunidade de Monte Sinai (nota detalhada); comunidades e distâncias |
| `Folder de Divilgação Novo.pdf` | Comunidades alcançadas (Mucajá, Ebenezer, Vila Nova, Monte Sinai); lista "Necessitamos" (8 itens); dados bancários, PIX, telefones, e-mail e site |

As fotos ampliáveis (33) foram relacionadas uma a uma à legenda do PDF de origem
(por exemplo: "Atividades com Crianças", "Visita Pastoral", "Poço Artesiano",
"Casco do barco"). As 36 imagens da página incluem ainda o logotipo (2 versões),
a foto de abertura, o mapa, o QR Code e o fundo decorativo — que não abrem no lightbox.

## 5. Decisões editoriais, correções e divergências

Tudo o que diverge entre os PDFs (ou entre os PDFs e o site atual) está registrado
abaixo. **Vale a pena confirmar esses pontos com a secretaria antes de publicar.**

1. **Endereço da igreja — três versões diferentes nos materiais.**
   - Folder de Divulgação: *Rua Benjamin Constant, 280, Bairro de Petrópolis, CEP 69.063-540*.
   - Folder das Atividades: *Rua Aristides Rocha, 280, Petrópolis, CEP 69.063-540*.
   - Site oficial atual: *Rua Benjamin Constant, 128, CEP 69.063-010*.
   Para não publicar um endereço possivelmente errado, a página informa apenas
   **"Igreja Presbiteriana de Petrópolis · Bairro Petrópolis · Manaus/AM"**, além dos
   telefones, e-mail e site. Se quiserem incluir a rua, é só editar o rodapé e a seção
   "Como ajudar" no `index.html`.

2. **Monte Sinai — 47 famílias (folder de divulgação) × 29 famílias / ±120 habitantes
   (folder de atividades).** O cartão da comunidade usa o número do banner (47 famílias),
   que é o mesmo critério dos demais cartões; a nota abaixo dos cartões reproduz o
   texto do folder de atividades (escola, ausência de posto médico, congregação com
   60 pessoas, equipe de três irmãos, agricultura de subsistência). Recomenda-se
   confirmar o número atual de famílias.

3. **"No próximo ano" / "Assistência prevista para o próximo ano".** A expressão foi
   transcrita do Banner Semeador. Como é uma referência relativa, revise-a quando
   da publicação (ou troque por uma formulação sem prazo, como "nos próximos anos").

4. **Barco Mensageiro da Paz — 24 anos.** É o número que aparece nos PDFs e o adotado
   na página.

5. **Valores do folder — "R$ 3.000.00" foi corrigido para "R$ 3.000,00"** (separador
   decimal brasileiro), tanto em "por encontro" quanto em "por viagem". O restante da
   lista foi mantido na ordem e no texto originais; apenas "Maués Açú" foi grafado
   "Maués-Açu", como no restante do material.

6. **Números da assistência (04 viagens, +1.400 atendimentos, 03 poços)** referem-se
   aos **últimos 4 anos**, conforme o próprio banner; a página deixa isso explícito.

7. **Lista de comunidades.** A página traz apenas as quatro comunidades descritas
   nos PDFs (Mucajá, Ebenezer, Vila Nova e Monte Sinai). O site oficial atual lista
   outras comunidades — não incorporadas porque não constam dos PDFs entregues.

8. **Início do trabalho em 1994.** Os PDFs dizem apenas "desde 1994"; a data exata
   (26/06/1994) aparece no site atual, mas não foi usada.

9. **PIX.** A chave é o telefone **(92) 98458-2187**, exibida no formato legível e
   copiada como `+5592984582187` (formato de telefone internacional aceito pelo PIX).
   O QR Code foi extraído do material original e limpo (fundo branco, 2 cores,
   480×480 px); o conteúdo decodificado começa em
   `00020126650014br.gov.bcb.pix0114+5592984582187...` e confere com a chave do folder.
   O campo favorecido exibe "Igreja Presbiteriana de Petrópolis". O nome exibido pelo
   app do banco ao ler o QR é o cadastrado na conta — confirme a titularidade antes de
   divulgar. A página não tem formulário nem checkout; os botões só copiam os dados.

10. **Textos de apoio.** Títulos, chamadas e transições (por exemplo, "Uma igreja que
    atravessa o rio.", "Faça parte desta travessia.", os rótulos dos botões e as frases
    de "Como ajudar") são textos editoriais criados para apresentar o conteúdo dos PDFs.
    Nenhuma informação, número, promessa ou citação foi inventada; as citações entre
    aspas e o versículo vêm dos próprios materiais.

11. **Contatos.** Telefones (92) 3304-1755 e (92) 98458-2187, e-mail
    secretaria@ippetro.com.br e site www.mauesparacristo.com.br, todos como nos PDFs.
    Os telefones são clicáveis (`tel:`) e o e-mail também (`mailto:`).

12. **Imagem de topo.** A imagem da canoa com a frase "Maués para Cristo" foi enviada
    pela igreja depois da primeira versão da página e não faz parte dos cinco PDFs.
    Ela abre a página em largura total, sem cortes; o cabeçalho e o bloco de abertura
    vêm logo abaixo. A frase "Maués para Cristo" faz parte da própria imagem.

## 6. Como publicar (hospedagem gratuita)

O site é só `index.html` + `assets/`. Use o arquivo **`maues_para_cristo_site_upload.zip`**
(que já vem com `index.html` e `assets/` na raiz — é só extrair e subir).

- **Netlify Drop** (https://app.netlify.com/drop): arraste a pasta extraída ou o zip.
- **Cloudflare Pages** (https://pages.cloudflare.com): "Upload assets" → envie a pasta.
- **GitHub Pages**: crie um repositório, suba os arquivos e ative o Pages na raiz.
- **Vercel**: importe o repositório ou use o deploy estático.

Depois de publicar, vale revisar os itens da seção 5 (endereço, famílias de Monte Sinai
e prazo de "próximo ano") e, se desejado, atualizar o QR Code/PIX junto ao banco.

## 7. Tratamento das imagens

- Extração direta dos PDFs; recorte de margens e de elementos gráficos quando necessário.
- Conversão para WebP (qualidade otimizada para web) e redimensionamento para os
  tamanhos de exibição; fotos pequenas receberam apenas o tratamento necessário,
  sem invenção de detalhes.
- Render do Barco Semeador (2200 px de largura), foto de abertura (2400 px) e mapas
  mantidos em resolução maior para permitir a ampliação no lightbox.
- Logotipo: recortado, ganhou transparência e duas versões (escura e clara); o arquivo
  original não foi alterado.
- QR Code: pixels coloridos convertidos para branco/preto puro, sem margem extra,
  garantindo leitura pelos apps de banco (validado por decodificação).
- Fotos antigas de baixa resolução (por exemplo, as da obra) foram ampliadas apenas
  o suficiente para não ficarem borradas; a página as exibe em tamanho adequado.
- Imagem de topo (`topo-canoe.webp`): arquivo JPEG enviado pela igreja (866×403 px, com
  a frase "Maués para Cristo" já embutida). Foi removida a linha branca de 2 px na base,
  a imagem foi ampliada para 1906×883 px (Lanczos + leve nitidez) e convertida para WebP
  (189 KB). Assim ela aparece em largura total, inteira e sem cortes, até em telas de
  1920 px. O arquivo original não foi alterado.

## 8. Acessibilidade e recursos

- HTML semântico com marcos (`header`, `main`, `section`, `footer`, `nav`), um único `h1`
  e hierarquia de títulos; link "Pular para o conteúdo".
- 100 % navegável por teclado: menu mobile e lightbox são `<dialog>` (Escape fecha,
  foco fica preso na janela e volta ao botão de origem ao fechar).
- Lightbox: setas ← → trocam de foto, o contador indica a posição (`8 / 33`), a legenda
  é anunciada em região `aria-live`, o botão "Ampliar/Reduzir" e o clique/toque na
  imagem alternam o zoom; com zoom, a imagem pode ser rolada/arrastada.
- Botões "Copiar" com `aria-label`, confirmação visual ("Copiado!") e aviso em
  região `role="status"`; se a área de transferência moderna não estiver disponível
  (inclusive em `file://`), há um fallback que restaura o foco.
- Contraste conferido em todas as seções (textos claros sobre verde-escuro e
  verde-escuro sobre creme); alvos de toque com pelo menos 36–44 px de altura.
- `prefers-reduced-motion`: desliga animações e revelações; a página também funciona
  com JavaScript desabilitado (todo o conteúdo fica visível).
- Estilos de impressão: cabeçalho, botões flutuantes, lightbox e fundos escuros são
  simplificados para papel.

## 9. Testes realizados

- Google Chrome 159 (headless, via Playwright) em **320, 360, 390, 430, 540, 768,
  1024, 1280, 1440 e 1920 px**: nenhuma barra de rolagem horizontal, nenhum elemento
  vazando, todas as 39 imagens carregadas (a 40ª é o `<img>` do lightbox, preenchido
  só ao abrir), fontes locais carregadas, **0 erros de console** e **0 requisições
  externas**. A imagem de topo foi medida em todas as larguras: ocupa exatamente a
  largura da janela, sem cortes nem distorção.
- Interações (desktop 1440 px e mobile 390 px): menu mobile (abrir, fechar por
  Escape, por toque fora e por link, foco e `aria-expanded`), lightbox (abrir por
  Enter e por toque, Anterior/Próxima, setas do teclado, navegação circular, zoom,
  rolagem no zoom, fechar por Escape/botão/fundo, foco devolvido), cópia de PIX,
  agência e conta (toast, rótulo "Copiado!", conteúdo correto na área de transferência
  e restauração do rótulo), scrollspy, barra de progresso, FAB (aparece ao rolar e
  some na seção de doação), âncoras internas.
- `prefers-reduced-motion` e navegação com JavaScript desativado.
- Resultado: **165 verificações, 165 aprovadas, 0 falhas**. O `file://` foi testado
  diretamente, sem servidor.

## 10. Privacidade, licenças e créditos

- **Privacidade:** sem cookies, analytics, fontes remotas, mapas interativos ou
  rastreadores. Nada é enviado para a internet ao abrir a página.
- **Fontes:** Fraunces e Inter, licença SIL Open Font License 1.1 (arquivos woff2 locais).
- **Conteúdo e imagens:** acervo do Projeto Maués para Cristo / Igreja Presbiteriana
  de Petrópolis, conforme os PDFs entregues. Os PDFs originais não foram modificados.

## 11. Como editar

- Textos: abra `index.html` em um editor de texto (UTF-8) e procure pelo trecho.
- Cores e espaçamentos: ficam no bloco `<style>` no topo do arquivo
  (variáveis em `:root`).
- Imagens: substitua o arquivo em `assets/` mantendo o mesmo nome (ou ajuste o
  `src`, o `width`, o `height` e o `alt` correspondentes).
- O ano do rodapé é preenchido automaticamente pelo JavaScript (`#ano`).

---

*Entrega gerada em 30/12/2026. Nenhum arquivo original da pasta `Maués` foi alterado.*
