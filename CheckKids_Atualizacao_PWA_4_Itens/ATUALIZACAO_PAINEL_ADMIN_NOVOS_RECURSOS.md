# Atualização do painel administrativo CheckKids

Esta atualização adiciona recursos ao painel administrativo e preserva os dados já existentes.

## Arquivos incluídos

- `app.py`
- `templates/admin_dashboard.html`
- `templates/admin_escala.html`
- `templates/admin_usuarios.html`
- `templates/editar_turma.html`
- `templates/admin_salas.html` (novo)
- `templates/admin_sala_editar.html` (novo)
- `templates/admin_avisos.html` (novo)

## Funcionalidades

1. **Liberar escala para todos:** botão no painel administrativo para liberar o preenchimento da disponibilidade de todos os professores e auxiliares. O botão existente de bloquear todos permanece disponível.
2. **Gerenciar salas:** cadastro, edição, desativação/exclusão e reativação de salas. Salas usadas em escalas são desativadas em vez de apagadas para preservar o histórico.
3. **Histórico por sala:** a página Salas apresenta o total de escalas, eventos em andamento, eventos finalizados e meses de utilização de cada nome de sala que aparece no histórico.
4. **Tipo de evento:** escalas novas recebem EBD para o turno da manhã e Culto Solene para o turno da noite. O administrador pode alterar o tipo na edição de cada escala. O valor Outro também está disponível.
5. **Avisos pelo WhatsApp:** tela para enviar uma mensagem a todos os contatos autorizados ou somente aos selecionados. Telefones duplicados são agrupados. Somente contatos com consentimento de WhatsApp ativo (campo `whatsapp_opt_in` do usuário ou do responsável) aparecem como destinatários. Quando o envio é confirmado pela Evolution API, também é criada uma notificação interna para a conta associada.
6. **Quinta semana:** o cálculo retorna todos os domingos do mês; não há limite fixo de quatro semanas.

## Atualização do banco

No próximo início da aplicação, a inicialização automática:

- cria a tabela `sala`, se ainda não existir;
- cria `turma.tipo_evento`, se ainda não existir, e preenche eventos antigos pelo turno;
- garante `usuario.whatsapp_opt_in`, se ainda não existir;
- preserva os registros de turmas, crianças, responsáveis e check-ins.

Não execute `DROP TABLE`, não apague `instance/banco.db` e não substitua o banco de produção por um banco deste pacote.

## Como aplicar

1. Faça backup do banco de dados e da pasta de uploads.
2. Extraia o ZIP na raiz do projeto, substituindo `app.py` e os templates correspondentes.
3. Mantenha seu `.env`, banco de dados, `instance/` e `static/uploads/` atuais.
4. Reinicie a aplicação. A migração será executada automaticamente durante a inicialização.
5. No painel, acesse **Salas** para revisar o catálogo e **Avisos** para conferir os contatos autorizados.

## Requisitos para avisos

A integração existente da Evolution API precisa estar configurada no ambiente com `EVOLUTION_API_URL`, `EVOLUTION_API_KEY` e `EVOLUTION_INSTANCE`. Os números precisam estar válidos para o padrão brasileiro aceito pelo CheckKids. O texto do aviso tem limite de 255 caracteres para também caber na notificação interna existente.

A página não oferece contatos sem consentimento de WhatsApp. Para que um responsável apareça na lista, ele precisa ter habilitado a autorização no cadastro ou no contato adicional.

## Observações

- Renomear uma sala altera o catálogo para próximas escalas; as escalas antigas preservam o nome que tinham quando foram criadas.
- Excluir uma sala que já foi usada a desativa, preservando seu histórico. Salas sem utilização podem ser removidas definitivamente.
- O mapeamento padrão EBD/manhã e Culto Solene/noite é editável pelo administrador em cada item da escala.
- O envio de avisos é síncrono: a página aguarda as respostas da Evolution API e exibe a quantidade enviada e eventuais falhas.
