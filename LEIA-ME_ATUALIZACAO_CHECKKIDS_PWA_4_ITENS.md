# CheckKids — atualização consolidada (PWA + 4 melhorias)

Esta é uma atualização incremental para a versão mais recente do CheckKids, consolidando também os arquivos da atualização de painel administrativo que já havia sido preparada. O pacote não contém banco de dados, `.env`, fotos dos usuários ou ambiente virtual.

## O que foi incluído

1. **Consentimento de WhatsApp obrigatório como escolha**: no cadastro principal e no cadastro de responsáveis adicionais, a pessoa precisa selecionar “Sim, autorizo” ou “Não autorizo”. O formulário não permite concluir sem uma das respostas. A opção “Não” continua disponível e não autoriza envios.
2. **Recuperação de senha por SMTP**: envio de código numérico de 6 dígitos, validade de 10 minutos, uso único, limite de 5 tentativas por código e máximo de 3 solicitações por conta em uma hora. A redefinição exige senha com pelo menos 8 caracteres.
3. **Finalização excepcional de sala**: durante a etapa de check-out, se houver crianças sem checkout, o professor titular, auxiliar autorizado ou administrador poderá finalizar a sala com justificativa obrigatória (mínimo de 10 caracteres). O sistema grava usuário, data/hora e justificativa. Os check-ins pendentes continuam sem horário de saída no histórico, identificados como “Sem checkout registrado”. Eles não bloquearão um check-in em outro evento após a sala anterior ter sido finalizada.
4. **PWA**: instalação para responsáveis, professores e administradores, ícones, manifesto, botão de instalação e Service Worker. O cache é limitado a arquivos estáticos; páginas autenticadas, QR Codes e dados pessoais não são guardados para uso offline.

## Arquivos do pacote

- `app.py`
- `templates/` — telas de cadastro, login, recuperação de senha, checkout/histórico e arquivos da atualização administrativa consolidada.
- `static/pwa/` — manifesto, Service Worker, tela offline e ícones.
- `ATUALIZACAO_PAINEL_ADMIN_NOVOS_RECURSOS.md` — descrição dos recursos administrativos já incluídos nesta base.

## Antes de aplicar

1. Faça backup do banco de dados (PostgreSQL no Render/VPS ou `instance/banco.db` no SQLite local).
2. Faça backup da pasta `static/uploads/` se ela contiver fotos.
3. Aplique os arquivos do ZIP sobre a pasta do projeto, mantendo o restante dos arquivos.
4. **Não substitua nem apague** `.env`, `instance/`, o banco de dados, `static/uploads/`, `venv/` ou configurações de deploy.
5. Reinicie o Flask/Gunicorn ou publique o deploy.

O `app.py` executa migrações incrementais na inicialização: cria a tabela de códigos de recuperação e adiciona as colunas novas apenas quando ainda não existem. Não recria nem apaga as tabelas de usuários, crianças, check-ins ou turmas.

### Aplicação pelo PowerShell (Windows)

Execute na pasta onde está o projeto e ajuste o nome da pasta de destino se necessário:

```powershell
Expand-Archive -Path .\CheckKids_Atualizacao_PWA_4_Itens.zip -DestinationPath .\checkkids_atualizacao -Force
Copy-Item .\checkkids_atualizacao\app.py .\Check-in\app.py -Force
Copy-Item .\checkkids_atualizacao\templates\* .\Check-in\templates\ -Recurse -Force
Copy-Item .\checkkids_atualizacao\static\pwa .\Check-in\static\ -Recurse -Force
```

Se a pasta do projeto não se chamar `Check-in`, altere somente esse caminho nos comandos.

## Configurar o SMTP (necessário para enviar os códigos)

As credenciais SMTP não estão no ZIP. Configure estas variáveis no ambiente do Render ou no arquivo `.env` da VPS:

```env
SMTP_HOST=smtp.seuprovedor.com
SMTP_PORT=587
SMTP_USERNAME=seuemail@seudominio.com
SMTP_PASSWORD=sua_senha_ou_senha_de_aplicativo
SMTP_FROM=seuemail@seudominio.com
SMTP_USE_TLS=true
SMTP_USE_SSL=false
```

Use os dados SMTP fornecidos pelo serviço de e-mail que envia mensagens pelo endereço escolhido. Para Gmail, normalmente é `SMTP_HOST=smtp.gmail.com`, porta `587`, TLS ativado e uma **senha de app** da conta Google (não a senha normal da conta).

Se o provedor exigir SSL na porta 465, use `SMTP_PORT=465`, `SMTP_USE_TLS=false` e `SMTP_USE_SSL=true`. Não deixe TLS e SSL ativados ao mesmo tempo.

- **Render:** Dashboard do serviço → Environment → adicione as sete variáveis → salve e faça o deploy.
- **VPS:** adicione as variáveis ao `.env` usado pelo serviço e reinicie o processo/contêiner.

Sem SMTP válido, a página de recuperação abre, mas o código não será entregue. Depois de configurar, faça um teste com uma conta de e-mail real.

## Como finalizar uma sala com pendências

1. Abra a sala e inicie o check-out normalmente.
2. Na tela do QR Code de check-out, a contagem é atualizada automaticamente.
3. Se a contagem chegar a zero, aparece **Concluir check-out**.
4. Se ainda houver crianças sem checkout, aparece **Finalização excepcional**. Informe a justificativa e confirme.
5. O histórico da sala mostra a justificativa, quem finalizou e o horário. Os registros sem checkout permanecem explicitamente pendentes; o sistema não inventa uma saída que não aconteceu.

## Instalação do PWA

- **Android:** abra o CheckKids em HTTPS no Chrome e toque em “Instalar CheckKids” ou no menu do navegador → “Instalar aplicativo”.
- **iPhone:** abra o CheckKids em HTTPS no Safari → Compartilhar → “Adicionar à Tela de Início”.

A atualização do PWA acompanha o deploy do site. Não existe um aplicativo separado para atualizar e não é necessário publicar nas lojas. Check-ins e consultas continuam exigindo internet.

## Verificações após o deploy

Abra estes endereços substituindo pelo domínio real:

- `/static/pwa/manifest.webmanifest`
- `/service-worker.js`
- `/esqueci-senha`

Depois faça testes controlados: concluir um cadastro com “Não autorizo”; solicitar um código SMTP e redefinir senha; realizar um checkout normal; e finalizar uma sala de teste com pendência e verificar o histórico.

## Validação realizada neste pacote

- Sintaxe Python (`py_compile`) verificada.
- Sintaxe Jinja dos templates alterados verificada.
- Manifesto JSON validado e dimensões dos ícones conferidas.
- O teste de integração com Flask não pôde ser executado neste ambiente de preparação, pois as dependências Flask/Flask-SQLAlchemy não estão instaladas e o ambiente não tem acesso ao repositório de pacotes. Portanto, ainda é necessário realizar o teste final no ambiente de homologação/servidor antes de usar em produção.
