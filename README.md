# Central do Técnico (SGP) — demonstração web

Vitrine + app navegável no GitHub Pages:

- Apresentação: https://zth-fast.github.io/central-do-tecnico-demo/
- App (tela cheia / monitor): https://zth-fast.github.io/central-do-tecnico-demo/app/
- Login: **teste / teste** (qualquer senha entra)

## Estrutura

- `index.html` — apresentação com prévia interativa do app.
- `app/index.html` — moldura para monitor: centraliza o app em 512 px; no celular redireciona para a tela cheia.
- `app/device.html` — a interface completa (HTML/JS) com `data/sgp-db.js` sanitizado.
- `app/_apk/MaterialIcons-Regular.otf` — fonte de ícones.

## Dados

Usuário (`teste`), provedor (`TESTE PROVEDOR`), nomes de clientes, endereços, contratos, credenciais, movimentações e planos são **fictícios**. A cidade (Ipatinga/MG) e os itens/quantidades de estoque foram mantidos. O app não se conecta a um SGP real e não envia dados para servidor; mapa (OpenStreetMap) e teste de velocidade (Cloudflare) usam serviços públicos.

Atalhos: `/app/#orders`, `#stock`, `#mapa`, `#speed`, `#changelog`.