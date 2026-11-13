# Limitações e solução de problemas

## Limitações

- O navegador precisa estar em execução. O intervalo é um agendamento solicitado, sem garantia de pontualidade (suspensão, economia de energia e limites do navegador podem atrasar).
- Problemas que surgem e são resolvidos entre duas consultas não são detectados (somente problemas ativos).
- Os pacotes ainda precisam de validação manual em Opera, Vivaldi e Brave com um servidor real.

## Problemas comuns

| Sintoma | O que verificar |
| --- | --- |
| Erro ao salvar sobre autorização | Conceda a permissão de acesso ao servidor quando solicitada. |
| Erro de URL | Use `https://`, sem usuário, query ou fragmento. |
| Erro de HTTP/API | Confira URL, token e se o usuário tem acesso a `problem.get`/`trigger.get`. |
| Contador mostra `!` | Falha na última consulta; veja a mensagem no painel. A lista é a da última consulta bem-sucedida. |
| Sem notificações | Verifique **Não perturbe**, pausa, filtro de severidades e permissão de notificações do sistema. |
| Host "indisponível" | O usuário do token não tem acesso ao host do trigger. |
