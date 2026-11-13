# Funcionalidades

## Barra de controles

Da esquerda para a direita:

| Controle | Efeito |
| --- | --- |
| **Iniciar/parar verificações automáticas** | Pausa ou retoma as consultas periódicas. Pausado, a lista anterior permanece visível. Ao retomar, a lista atual é carregada sem notificações retroativas. |
| **Atualizar agora** | Consulta manual, mesmo pausado, sem reativar as automáticas. |
| **Não perturbe** | Continua consultando e atualizando lista e contador, mas bloqueia novas notificações. Eventos vistos nesse período não são notificados depois. Não remove notificações já exibidas. |
| **Configurações** | Abre/fecha conexão e filtros. |

Pausa e não perturbe são salvos localmente e mantidos ao reabrir o painel ou reiniciar o navegador. O padrão é verificações ativas e não perturbe desligado.

## Lista e contador

- Lista de **problemas ativos** com host, severidade e horário.
- O ícone mostra o número de problemas ativos. `!` indica falha na consulta; a lista anterior permanece, marcada como possivelmente desatualizada.

## Notificações

- A primeira consulta mostra os problemas existentes **sem** notificar; as seguintes notificam apenas os novos.
- Vários problemas simultâneos geram **uma** notificação-resumo (a lista contém todos).
- Clicar na notificação ou num item abre os detalhes do evento no Zabbix (`tr_events.php`). A interface web pode pedir seu login normal; o token da extensão não autentica a sessão web.

## Idiomas

Português (Brasil, padrão), inglês e espanhol, seguindo o idioma do navegador (fallback: pt-BR). Mensagens de erro vindas da API do Zabbix permanecem no idioma do servidor.
