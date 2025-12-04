## Loja
- Chrome Web Store: https://chromewebstore.google.com/detail/fllkkpfaajgppbnlfoebeendceckcffe/

## Dev / local
- Pré-requisitos: Node 18+.
- Instale deps: `npm install`
- Build: `npm run build`
- Carregue em chrome://extensions → Modo desenvolvedor → “Carregar sem compactação” → pasta raiz do repo (precisa da pasta dist/ gerada pelo build).

## Site de apresentação
- Independente da extensão. Basta abrir `site/index.html` ou servir localmente (`python -m http.server 3000` e acessar `http://localhost:3000/site/`).
