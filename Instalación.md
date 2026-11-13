# Instalación

Versiones mínimas: Chromium 120+ para Chrome, Opera, Vivaldi y Brave; Firefox 140+. Los paquetes de cada versión están en `releases/<versión>/<navegador>`.

| Navegador | Página de extensiones | Carpeta |
| --- | --- | --- |
| Chrome | `chrome://extensions` | `chrome` |
| Opera | `opera://extensions` | `opera` |
| Vivaldi | `vivaldi://extensions` | `vivaldi` |
| Brave | `brave://extensions` | `brave` |
| Firefox | `about:debugging#/runtime/this-firefox` | `firefox/manifest.json` |

## Navegadores basados en Chromium

1. Abra la página de extensiones y active el **Modo de desarrollador**.
2. Haga clic en **Cargar descomprimida** y seleccione la carpeta del navegador (la que contiene `manifest.json`; si usa el ZIP, extráigalo antes).
3. Abra la extensión y configure la conexión (vea [Configuración](Configuración)).
4. Autorice el acceso al servidor Zabbix y permita las notificaciones en el sistema operativo.

## Firefox

1. Abra `about:debugging#/runtime/this-firefox`.
2. Haga clic en **Cargar complemento temporal** y seleccione `firefox/manifest.json`.

La instalación temporal termina al reiniciar el navegador. La instalación permanente requiere firma de Mozilla; el ZIP incluido aún no está firmado.

## Actualización

Seleccione la nueva carpeta en `releases/<versión>/` o haga clic en **Recargar** en la página de extensiones. La conexión y las preferencias guardadas se mantienen. La configuración es independiente en cada navegador.
