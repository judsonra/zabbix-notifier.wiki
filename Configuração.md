# Configuração

Abra o ícone da extensão e use **Configurações**.

## Conexão

| Campo | Descrição |
| --- | --- |
| **URL do Zabbix** | URL da interface web, com subdiretório se houver, ex.: `https://servidor.exemplo/zabbix/`. Deve ser **HTTPS** com certificado confiável, sem usuário/senha, query ou fragmento. Sufixos como `index.php` ou `zabbix.php` são normalizados. Vem em branco. |
| **Token de API** | Token de um usuário com leitura dos hosts e das APIs `problem.get` e `trigger.get`. O monitoramento respeita as permissões desse usuário. |
| **Intervalo de consulta** | 30, 45 ou 60 segundos. |

**Testar e salvar conexão** valida credenciais e permissões antes de substituir a conexão anterior; uma conexão inválida não apaga a que funciona. Ao editar, informe o token novamente.

**Desconectar e apagar token** remove a configuração local (não revoga o token no servidor).

## Severidades dos problemas

Seleciona quais níveis entram na consulta, lista, contador e notificações: Não classificado, Informação, Atenção, Média, Alta e Desastre. Todas vêm marcadas; ao menos uma deve permanecer. Salvamento automático, sem redigitar o token. Alterar o filtro não gera notificações retroativas.

## Exibir problemas suprimidos

Desmarcado por padrão: problemas suprimidos ficam fora da lista, do contador e das notificações. Ao marcar, entram e são identificados como **Suprimido**. Também salvo automaticamente.

## Permissões do navegador

- Acesso ao servidor Zabbix informado (solicitado ao salvar).
- Notificações do sistema operacional.
