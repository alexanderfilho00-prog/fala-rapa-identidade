# Fala Rapá! Identidade visual 2026

Site de apresentação da identidade visual do Fala Rapá! podcast, por Studio Nuff.

Site estático: HTML, imagens e vídeos. Não precisa de build.

## Estrutura

- `index.html`: a página inteira (estilo e script dentro dela)
- `img/`: pranchas, fotos e as 10 peças do manifesto
- `marca/`: logos e letterings em SVG
- `vid/hero.mp4`: cubo 3D em loop (hero)
- `vid/showcase.mp4`: showcase de 10s em formato feed
- `fonts/`: Base Neue (Super Condensed Black e Expanded). Hoje são os arquivos Trial: troque pelos licenciados com o mesmo nome quando comprar a licença web. Os acentos são desenhados em CSS porque a versão Trial não tem letras acentuadas.

## Publicar na Vercel

1. No GitHub, crie um repositório novo (ex.: `fala-rapa-identidade`). Na página dele, clique em **uploading an existing file** e arraste todo o conteúdo desta pasta (o `index.html` e as pastas `fonts`, `img`, `marca` e `vid`). Clique em **Commit changes**.
2. Na Vercel, clique em **Add New > Project** e importe o repositório.
3. Em **Framework Preset**, escolha **Other**. Deixe Build Command e Output Directory vazios.
4. Clique em **Deploy**.
