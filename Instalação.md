# Instalação

Versão mínima: Chrome/Opera/Vivaldi/Brave com Chromium 120+; Firefox 140+. Os pacotes de cada versão ficam em `releases/<versão>/<navegador>`.

| Navegador | Página de extensões | Pasta |
| --- | --- | --- |
| Chrome | `chrome://extensions` | `chrome` |
| Opera | `opera://extensions` | `opera` |
| Vivaldi | `vivaldi://extensions` | `vivaldi` |
| Brave | `brave://extensions` | `brave` |
| Firefox | `about:debugging#/runtime/this-firefox` | `firefox/manifest.json` |

## Navegadores Chromium

1. Abra a página de extensões e ative o **Modo do desenvolvedor**.
2. Clique em **Carregar sem compactação** e selecione a pasta do navegador (a que contém `manifest.json`; se usar o ZIP, extraia antes).
3. Abra a extensão e configure a conexão (veja [Configuração](Configuração)).
4. Autorize o acesso ao servidor Zabbix e permita notificações no sistema operacional.

## Firefox

1. Abra `about:debugging#/runtime/this-firefox`.
2. Clique em **Carregar extensão temporária** e selecione `firefox/manifest.json`.

A instalação temporária termina ao reiniciar o navegador; a permanente exige assinatura da Mozilla (o ZIP incluído ainda não é assinado).

## Atualização

Selecione a nova pasta em `releases/<versão>/` ou clique em **Recarregar** na página de extensões. A conexão e as preferências salvas são mantidas. A configuração é independente em cada navegador.
