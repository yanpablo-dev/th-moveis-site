# TH Móveis Planejados — Site portfólio

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-r128-000000?logo=threedotjs&logoColor=white)
![Firebase Hosting](https://img.shields.io/badge/Firebase-Hosting-FFCA28?logo=firebase&logoColor=black)
[![Site no ar](https://img.shields.io/badge/site-thmoveis.web.app-c9a55a)](https://thmoveis.web.app)

Site institucional e portfólio da **TH Móveis Planejados**, uma loja de móveis sob medida. O site foi feito para converter visitas em conversas: todos os botões de contato levam direto ao Instagram da loja ([@thmoveis__](https://www.instagram.com/thmoveis__/)).

**🔗 No ar:** https://thmoveis.web.app

![Showroom interativo](docs/showroom.gif)

## O problema

A loja só tinha o Instagram para mostrar o trabalho. Faltava uma página própria, bonita e rápida, que passasse a sensação de móvel planejado de alto padrão e que o cliente pudesse **explorar**, não só rolar.

## O que o site faz

- **Showroom interativo:** uma cozinha planejada montada em tempo real no navegador com Three.js, sem nenhum arquivo 3D externo.
  - Arraste para girar e use a roda do mouse para aproximar.
  - Clique nas **portas** (abrem pela dobradiça), nas **gavetas** (deslizam com utensílios dentro) e nos **armários de vidro** (basculantes).
  - **8 acabamentos** trocados na hora (Preto Noir, Carvalho, Nogueira, Off White, Fendi, Freijó, Verde Musgo e Grafite). As texturas de madeira e mármore são geradas por código, em canvas.
  - Botões para ligar e desligar a iluminação de LED, a rotação automática e os puxadores dourados, além de "Abrir tudo".
- **Identidade da marca:** preto e dourado, como a logo, com o monograma "TH" redesenhado em SVG e a animação de abertura que desenha o logo.
- **Interações:**
  - partículas douradas que reagem ao mouse;
  - cursor personalizado;
  - cartões que inclinam e brilham;
  - carrossel de portfólio com arraste e inércia;
  - linha do tempo que se desenha ao rolar;
  - botão de contato "magnético".
- **Responsivo:** menu em tela cheia no celular, e o showroom se adapta à largura da tela.
- **Acessível ao movimento:** respeita `prefers-reduced-motion`.

## Telas

| Início | Showroom |
|---|---|
| ![Início](docs/01-inicio.jpg) | ![Showroom](docs/02-showroom.jpg) |
| **Ambientes** | **Portfólio** |
| ![Ambientes](docs/03-ambientes.jpg) | ![Portfólio](docs/04-portfolio.jpg) |
| **Processo** | **Contato** |
| ![Processo](docs/05-processo.jpg) | ![Contato](docs/06-contato.jpg) |

| Celular | Menu no celular |
|---|---|
| <img src="docs/07-celular.jpg" width="300"> | <img src="docs/08-celular-menu.jpg" width="300"> |

🎬 Vídeo de apresentação: [docs/apresentacao.mp4](docs/apresentacao.mp4) · versão curta para redes sociais (35 s, 4:5): [docs/video-linkedin.mp4](docs/video-linkedin.mp4)

## Tecnologias

- **HTML, CSS e JavaScript puros**, em um único arquivo (`index.html`), sem etapa de build.
- **Three.js r128** (via CDN) para o showroom: geometria, sombras suaves, tone mapping ACES, raycasting para os cliques e câmera orbital própria.
- **Canvas 2D** para as partículas do topo e para gerar as texturas de madeira e mármore.
- **Google Fonts:** Barlow (títulos) e Montserrat (texto).
- **Firebase Hosting** para a publicação.

## Como rodar

Não precisa instalar nada. Basta servir a pasta e abrir no navegador:

```bash
python -m http.server 3300
# abra http://localhost:3300
```

É preciso internet para carregar as fontes e o Three.js pela CDN.

## Como publicar

O projeto já vem configurado para o Firebase Hosting (`firebase.json` e `.firebaserc`):

```bash
npm install -g firebase-tools
firebase login
firebase deploy --only hosting
```

## Como personalizar

| O quê | Onde |
|---|---|
| Cores da marca | variáveis em `:root`, no começo do `<style>` |
| Link do Instagram | constante `INSTAGRAM`, no começo do `<script>` |
| Projetos do portfólio | lista `projetos`. Para usar foto real, troque `il: "cozinha"` por `img: "fotos/cozinha.jpg"` |
| Acabamentos do showroom | lista `ACABAMENTOS` |

## Estrutura

```
index.html      site completo (estilo, conteúdo e scripts)
firebase.json   configuração do Firebase Hosting
.firebaserc     projeto padrão do Firebase
docs/           prints, GIF e vídeo usados neste README
```

## Autor

Desenvolvido por **Yan Pablo** ([@yanpablo-dev](https://github.com/yanpablo-dev)) para a TH Móveis Planejados.

## Licença

O código está sob a licença [MIT](LICENSE). O nome, a logo e a identidade visual **TH Móveis Planejados** pertencem à loja e não estão incluídos nessa licença.
