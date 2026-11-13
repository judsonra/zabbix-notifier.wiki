# Segurança e privacidade

- **Somente leitura:** usa `problem.get` e `trigger.get`; não altera dados no Zabbix.
- **HTTPS obrigatório**; o token é enviado somente à API configurada (`Authorization: Bearer`), sem cookies, e **redirecionamentos são bloqueados**.
- O token fica no armazenamento local da extensão, sem sincronização e sem criptografia adicional, com acesso restrito a contextos confiáveis quando o navegador suporta.
- Sem telemetria e sem bibliotecas externas em tempo de execução.
- Recomenda-se um token dedicado, de um usuário com o mínimo de permissões de leitura.
- Permissões concedidas podem ser revogadas na página de gerenciamento da extensão; o token deve ser revogado no próprio Zabbix.
