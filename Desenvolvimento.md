# Desenvolvimento

Fontes TypeScript em `src/` (`types`, `platform`, `i18n`, `icons`, `core`, `background`, `popup`). Os `.js` da raiz são gerados: edite o TypeScript.

```sh
npm ci
npm run build              # tipos em modo estrito + compilação
npm test                   # testes em tests/notifier.test.ts
npm run package:extensions # gera releases/<versão> para os 5 navegadores
```

## Idiomas

Traduções em `_locales/<idioma>/messages.json`. Para adicionar um idioma, copie `_locales/en`, traduza cada `message` e inclua o código em `LOCALES` no `build-extension.py`. Toda chave nova deve existir nos três idiomas.

## Ícones

Padrão Lucide (20 px, traço 2), importados em `src/icons.ts`. Licença em `LICENSE-lucide.txt`.

## Correção de defeitos

Teste primeiro: escreva um teste que reproduza o defeito, confirme que falha, corrija em `src/` e rode `npm test`.
