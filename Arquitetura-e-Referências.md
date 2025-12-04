## Documentos internos
- README: visão geral, comandos e build — ./README.md
- Arquitetura: ./docs/architecture.md
- Indicadores: ./docs/indicators.md
- UX/copy: ./docs/ (ver arquivos de UX/copy se aplicável)

## Código-fonte
- src/background: Service Worker, lógica de cálculo e alarmes.
- src/content: content scripts para atividade/abas.
- src/popup, src/options, src/report: UIs específicas.
- src/shared/utils: helpers reutilizáveis.
- src/tests: testes unitários (Node test runner).

## Build e testes
- `npm install`
- `npm run build` (tsc → dist)
- `npm test` (build + testes em dist/tests/**/*.test.js)
