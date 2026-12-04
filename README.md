# Eduardo Borges Matemática

Site do professor Eduardo Borges — aulas particulares e acompanhamento em Matemática em Belo Horizonte (Savassi) e online.

## Estrutura

```
index.html          site completo (HTML + CSS + JS; Three.js via CDN nas cenas 3D)
assets/img/         logos e fotos (recortadas, fundo transparente)
design/             fonte do design no canvas (Main.dc.html + canvas.json)
```

## Rodar localmente

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Publicar

Qualquer hospedagem estática serve (GitHub Pages, Netlify, Vercel). No GitHub Pages: Settings > Pages > Deploy from branch > `main` / root.

## Padrões do projeto

- Tipografia: Inter Tight (títulos, botões, navegação) e Inter (texto).
- Cores: preto `#110F0E`, amarelo da marca `#FBCB03`, off-white `#FDFCF9`.
- Header assume a cor da seção atual, some ao rolar para baixo e volta ao rolar para cima.
- Cenas guiadas pelo scroll: cada cena é uma seção alta com um palco `position: sticky` de 100svh; o progresso do scroll (0 a 1) controla a cena, sem GSAP.
  - Abertura (Three.js): partículas formam f(x, y) = x² + y², depois uma onda, e terminam no monograma ΣB (amostrado do `monograma.png`).
  - Como funciona (canvas 2D): o gráfico de f(x) = x² é desenhado pelo scroll e a tangente percorre a curva, destacando cada passo do método.
  - Formatos de aula (Three.js): três cartões 3D (`MeshStandardMaterial`) num anel que gira até cada formato.
- Intro com as letras gregas do monograma, 1x por sessão, com "Pular intro".
- Animações de entrada discretas nas seções normais, disparadas uma vez quando o bloco entra na tela.
- Com `prefers-reduced-motion`, as cenas viram seções estáticas e a intro não roda.
- Formulário de contato monta a mensagem e abre o WhatsApp (31) 99892-8229.

## Pendências

- Mini-bio do Eduardo na seção "Quem é" (formação, anos de experiência, onde já lecionou).
