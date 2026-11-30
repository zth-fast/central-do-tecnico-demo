# Central do Técnico (SGP) — demonstração web

Página de demonstração + app navegável, publicados no GitHub Pages:

- Vitrine: https://zth-fast.github.io/central-do-tecnico-demo/
- App (tela cheia): https://zth-fast.github.io/central-do-tecnico-demo/app/
- Login: **demo / demo** (qualquer senha entra)

## Estrutura

- `index.html` — página de apresentação com prévia interativa do app.
- `app/` — a interface completa (HTML/JS) com `data/sgp-db.js` sanitizado.
- `_apk/MaterialIcons-Regular.otf` — fonte de ícones usada pelo app.

## Dados

Clientes, endereços, contratos, credenciais e movimentações são **fictícios**, gerados para a demonstração.
O app não se conecta a um SGP real e não envia dados para servidor. Mapa (OpenStreetMap) e teste de velocidade (Cloudflare) usam serviços públicos.

Atalhos: `/app/#orders`, `#stock`, `#mapa`, `#speed`, `#changelog`.