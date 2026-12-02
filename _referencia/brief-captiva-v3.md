# Captiva v3 — Brief do projeto

*Atualizado em 27 de novembro de 2026 · Marcus Túlio*

## 1. O que é

Página única para vender o Chevrolet Captiva 2011/12 prata (2.4 Ecotec, automática) em Brasília, **na base da comédia**. O carro é um personagem: um carrão de verdade, mas que bebe. A piada é o gancho; a transparência fecha a venda.

O site existe para cumprir a promessa do folder colado na janela do carro:

> "Veja mais fotos, detalhes e o lado alcoólatra dele" → captiva.marcustmelo.com

Quem escaneou o QR já está curioso. O site não precisa convencer do zero: precisa **fazer rir, provar que o carro é bom e levar ao WhatsApp**.

## 2. Tom

- Debochado, brasiliense, autoconsciente. O carro sabe que bebe e não esconde.
- A piada nunca esconde informação: todo exagero vem com um dado real logo depois.
- **A palavra 'bebe' aparece no máximo 2 vezes no site.**
- **A Captiva é "ela"** (decisão do dono, 26/11/2026): toda referência ao carro no site vai no feminino ("ela bebe", "Mimada", "Quero ver ela de perto"). Substantivo masculino explícito continua masculino ("um carro de 2011", "1.680 kg de carro", "O carrão"). A frase do folder impresso ("o lado alcoólatra dele") fica como está no papel.
- **Linguagem inclusiva:** nada de masculino genérico para pessoas ("pessoa compradora", "quem dirige", "oficina de confiança"); nos alts, posições neutras ("banco dianteiro esquerdo").
- Estilo visual: cartoon 3D (estilo animação) da Captiva com cara, misturado com fotos reais sem maquiagem.
- Direção visual (decidida em 25 de novembro de 2026): o site é o folder ganhando vida: carro sempre dentro de cena ilustrada, título adesivo em Lilita One, creme + azul-marinho + verde-oliva, rabiscos à mão, faixa ondulada.

## 3. Escopo da v1 (fechado — 6 seções + bloco #historia)

| # | Seção | Promessa do folder | Conteúdo | Imagem-chave | Status |
|---|-------|--------------------|----------|--------------|--------|
| 1 | Hero | — | "Tô vendendo... Quer comprar?" + preço + WhatsApp | Cena do folder (recorte da arte, sem texto e sem QR) | ✅ pronta |
| 2 | O carrão | detalhes | Espaço, conforto, câmbio automático, piloto automático, engate. Ficha técnica curta | portas-abertas | ✅ pronta |
| 3 | O lado alcoólatra | lado alcoólatra | A confissão + **consumo indicado pelo computador de bordo (~8 km/l, aproximado)** num card "Consumo (computador de bordo)" ao lado | Foto_Principal_v2 (bomba na boca) | ✅ pronta (layout final) |
| 4 | 76 fotos, zero maquiagem | mais fotos | Galeria com filtros: Todas (76), Por fora (27), Por dentro (23), Detalhes (26). **Decisão: "lateral" entra no filtro Por fora (27)** (externa 20 + lateral 7) | fotos reais | ✅ pronta |
| 5 | Ficha corrida | detalhes | Destaque "arrefecimento renovado em 2026", linha do tempo 2024–2026, selos IPVA/licenciamento 2026, idade com charme (sem número de donos), marcas de uso (8 recortes em polaroid). Notas disponíveis na visita | `img/recortes/*.webp` (notas fiscais ficam fora do site) | ✅ pronta |
| 6 | Fim da história | — | Ficha técnica ao lado do fechamento "Começo da sua." + condições da venda + WhatsApp | CarronoMorro (`carro-no-morro.webp`) + QR em SVG local (só desktop) + rodapé | ✅ pronta (layout final) |

**Bloco #historia** (autorizado pelo dono, Parte 1 da reestruturação): "A história da minha Captiva" entre a faixa de ícones e o #carrao — texto curto, polaroid com foto real, lista "O que ela já viveu" e o cartoon beberrão sem fundo. Não é uma 7ª seção de venda: não traz dado novo do carro.

**Layout final do dono** (26–27/11/2026, referência `_referencia/EuQueroEhAssim.png`): barra fixa → hero (cena de Brasília, preço, WhatsApp) → faixa de 8 ícones → #historia → #carrao (bloco verde) → #fotos (tira de miniaturas + galeria completa no `details`) → três faixas com dois blocos lado a lado no desktop e empilhados no celular:
- **#alcoolatra** (~60/40): card com a cena da bomba, h2 "O frentista já sabe o nome dela." e o "De onde vem a sede?"; "Ver o lado alcoólatra completo" abre "Tanque cheio" e "Ela até faz regime." · card "Consumo (computador de bordo)" com os visores "COMPUTADOR DE BORDO ~8 km/l" e "TANQUE 73 L".
- **#ficha** (~60/40): "Manutenção e histórico" com 6 itens só de dados reais; "Ver ficha corrida completa" abre todo o histórico · card "Transparência sempre" com o bilhete do dono; "Ver o combinado" abre a lista.
- **#fim** (~40/60): ficha técnica (8 itens) · "Começo da sua." em cena (preço com "Faça sua proposta", "Gostou dela? Faça sua proposta." + botão "Quero fazer uma proposta", Águas Claras, aviso de ligação); embaixo os 3 selos de condição + QR (só desktop) → rodapé.
Tudo o que estava no site continua lá (conferido por script); o que não cabe na primeira olhada fica em `<details>` nativo, que funciona sem JS.

**Camada de vida** (30/11/2026, autorizada pelo dono): decoração do Cerrado sem texto nem informação — galho, estrada, vegetação e folhas em volta do #historia/#carrao/#ficha, e o rodapé vira uma cena de Pirenópolis com a faixa verde-oliva na base. Nunca cobre conteúdo; não são cartoons novos do carro.

**Fora da v1** (vai para o Estacionamento): smooth scroll, pinning, cenas encadeadas, novos cartoons, versão em outro idioma, analytics.

## 4. Dados que precisam estar no site

- Preço: **R$ 40.000, negociável**
- Pagamento: **só à vista** (sem troca, sem financiamento)
- Aceita **vistoria / laudo cautelar** por conta do comprador
- Quilometragem: **179.044 km**
- Motor/câmbio (confirmados pelo CRLV): **2.4 Ecotec 16V, 185 cv / 2400 cc, gasolina · automático de 6 marchas com modo manual (+/−) · tração dianteira**
- Porta-malas **821 L** · tanque **73 L** · **5 lugares**
- Itens: ar-condicionado, piloto automático, computador de bordo, freio de mão elétrico, engate, câmera de ré, bancos de couro com aquecimento nos dois dianteiros, ajuste lombar no banco do motorista, rádio original de fábrica
- Segurança (fonte: manual do proprietário, seção 7 e p. 6-66): **ABS, airbags frontais, laterais e de cortina, controle de tração e de estabilidade** — linha "Segurança" na ficha técnica
- Botão ECO (do lado da alavanca) — fonte: manual do proprietário, p. 6-54: troca de marcha antecipada, acelerador menos sensível, marcha lenta 625 ± 25 rpm; **sem número de consumo**
- **NÃO tem sensor de estacionamento**
- Consumo: **~8 km/l, indicado pelo computador de bordo, com gasolina (aproximado)**. Não houve medição: não publicar outro número (cidade/estrada, fábrica ou autonomia).
- Peso: **1.680 kg** (ficha de fábrica)
- Donos: **não mencionar número de donos no site; contado na visita.**
- Onde ver: **Águas Claras, Brasília/DF**
- Final da placa: não divulgar por enquanto
- **Placa, chassi, RENAVAM e dados do proprietário nunca entram no site nem no repo.**
- WhatsApp: +55 61 99902-7520, **uma única mensagem pré-preenchida**
- **Contato só por WhatsApp; o dono não atende ligação de número desconhecido; o número não aparece escrito no site.**
- Manutenção (notas disponíveis na visita; quase R$ 15 mil desde 2024, tudo com nota fiscal):
  - **2024:** troca de óleo e filtros; válvula termostática nova.
  - **2025:** caixa de direção nova; discos e pastilhas de freio dianteiros; amortecedor dianteiro, buchas e bieletas; 2 pneus novos, com alinhamento e balanceamento.
  - **2026:** arrefecimento renovado (bomba d'água, válvula termostática, sensor de temperatura, tampas e cano de água); 4 velas novas; óleo sintético e todos os filtros trocados, a última vez em outubro.
- Documentação: **IPVA 2026 pago · licenciamento 2026 feito**
- **Regra de copy do dono:** não mencionar multas nem alienação fiduciária; o histórico de aquecimento de 2025 aparece só como "arrefecimento renovado em 2026" (resolvido, confirmado pelo dono); detalhes contados pessoalmente na visita.
- Notas fiscais, CRLV, CPF, endereço e placa **nunca** entram no site nem no repo (nem valores por manutenção nem nomes de oficinas).

## 5. Regras técnicas

- HTML + CSS + JS puro. Sem framework, sem biblioteca de scroll.
- Motion é tempero, não prato: só fade/slide de entrada com CSS + IntersectionObserver e `prefers-reduced-motion` respeitado. **Proibido scroll-jacking e pinning** (foi aí que a v1 e a v2 morreram).
- Mobile first: quem escaneia o QR está no celular, na calçada.
- Imagens em AVIF/WebP com fallback, `loading="lazy"` abaixo da dobra, `alt` em todas.
- Caminhos relativos; nada apontando para `dev.` em produção.
- QR code gerado localmente (SVG), sem API de terceiros.
- Fontes hospedadas no próprio repo (woff2 + OFL), nada de CDN.
- Repositório: MarcusTMelo/captiva · VPS em /root/Projetos/Captiva-v3 · publica em dev, troca em produção só quando a v1 estiver pronta.

## 6. Inventário de assets (repo MarcusTMelo/captiva, branch main)

**Reaproveitar direto:**
- `Fotos/` — 76 fotos reais em AVIF (~26 MB), **já categorizadas** no index.html antigo (`data-cat`: externa 20, interna 23, lateral 7, detalhes 26). Extrair essa classificação para um `fotos.json` em vez de refotografar ou reclassificar.
- `Fotos/Fotos_sem_fundo/` — 8 recortes PNG (BundinhaComEngate, FrenteComArranhadinho, DiagonalPraEsquerda...). Bons para a seção "Ficha corrida" (defeitos assumidos).
- `Cartoon/portas-abertas.jpg`, `Cartoon/beberrao.png`.

**Faltando no repo (subir na v3):**
- Folder da janela (Folder_quase_completo.png) — referência visual nº 1
- Carro_beberrao_sem_fundo.png, Foto_Principal_v2 (bomba na boca), CarronoMorro.png

**Não reaproveitar:**
- `captiva-material/INFO.txt` e as referências — spec do carro animado em curva bezier com partículas e sombra dinâmica. É o DNA da bola de neve; fica no histórico.
- `Background.webp` / hero ilustrado de Brasília — avaliar depois; v1 usa o cartoon do folder.
- Branch `refactor/arquitetura-modular` e o dev2 — encerrados.

**Estrutura proposta da v3:** branch nova `v3` (órfã) no mesmo repo, reaproveitando `Fotos/` e tudo o mais do zero:
```
index.html  style.css  script.js  fotos.json
img/cartoon/   img/fotos/ (as 76 AVIF)   img/recortes/
CLAUDE.md   (cópia resumida deste brief para o Claude Code)
```

## 7. Regras anti-bola-de-neve

1. **Uma seção por sessão de Claude Code.** Só começa a próxima depois de validar a atual no celular.
2. **Definição de pronto da seção:** texto final, imagem final, funciona no celular, sem erro no console.
3. **Estacionamento:** ideia nova durante o trabalho não entra; vai para a lista abaixo e é avaliada depois da v1 no ar.
4. **Prazo da v1:** 6 seções = 6 sessões. Se uma seção passar de 2 sessões, simplifica em vez de insistir.
5. **Bom e no ar > perfeito no dev.** O objetivo é vender o carro, não ganhar prêmio do Awwwards.

## 8. Estacionamento (Lots-o'-Parking 🅿️)

- ~~Favicon~~ — feito em 30/11/2026: gota de gasolina verde-oliva sorridente (`img/favicon.svg` + PNGs 32 e 180).
