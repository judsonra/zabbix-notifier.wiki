# Desarrollo

Los fuentes TypeScript están en `src/` (`types`, `platform`, `i18n`, `icons`, `core`, `background`, `popup`). Los `.js` de la raíz se generan: edite el TypeScript.

```sh
npm ci
npm run build              # tipos en modo estricto + compilación
npm test                   # pruebas en tests/notifier.test.ts
npm run package:extensions # genera releases/<versión> para los 5 navegadores
```

## Idiomas

Las traducciones están en `_locales/<idioma>/messages.json`. Para añadir un idioma, copie `_locales/en`, traduzca cada `message` e incluya el código en `LOCALES` de `build-extension.py`. Toda clave nueva debe existir en los tres idiomas.

## Iconos

Estilo Lucide (20 px, trazo 2), importados en `src/icons.ts`. Licencia en `LICENSE-lucide.txt`.

## Corrección de defectos

Primero la prueba: escriba una prueba que reproduzca el defecto, confirme que falla, corrija en `src/` y ejecute `npm test`.
