Parte 2 \- Detalhamento do requisito

* Questão 1

**Prompt usado:**

“Quero que analise o projeto no zip, iremos trabalhar em um novo requisito chamado RF-27 \- Recuperação de acesso, onde o usuário irá receber um link no email para redefinir sua senha. De acordo com o que temos no projeto, me explique o que precisa ser feito e como seria desenvolvido“

**Resposta da primeira IA:**

Estou lendo o restante do projeto (testes, docs, deploy e tela de login) para ver o que do RF-27 já existe e o que falta.

Já existe quase todo o fluxo de redefinição no projeto. O que falta no RF-27 é o envio do e-mail com o link. Li o backend e o frontend e rodei `test_password_reset.py`: os 8 testes passam.

### **O que já existe**

**Backend**

* A tabela `password_reset_tokens` e o módulo `password_reset.py` geram um token com `secrets.token_urlsafe(32)`. Ele é guardado só como hash SHA-256, vale 30 minutos e é de uso único. Uma nova solicitação invalida a anterior.  
* Existem as rotas `POST /senha/recuperar` e `POST /senha/redefinir`. A resposta é a mesma exista a conta ou não, então ninguém descobre quem está cadastrado.  
* Depois da troca, os tokens de login antigos deixam de valer.

**Frontend**

* As telas `recuperar-senha.html` e `redefinir-senha.html`, o `senha.js` e o link "Esqueceu sua senha?" no login já existem.  
* O `senha.js` já lê `?token=` da URL, esconde o campo do código e limpa a barra de endereço.

**A lacuna**

Nada envia e-mail. Hoje o token só volta na resposta da API se `REIKS_EXPOSE_RESET_TOKEN=true` (modo dev). O próprio README diz que o envio "ainda depende da escolha de um provedor".

### **O que precisa ser feito**

**1\. Backend: enviar o e-mail (o grosso do RF-27)**

* Criar `app/mailer.py` com `send_password_reset_email(destino, link)`, com assunto, texto simples e HTML, aviso de validade de 30 minutos e "se não foi você, ignore".  
* Adicionar configurações no `create_app` e no `.env.example`: `REIKS_MAIL_HOST`, `PORT`, `USER`, `PASSWORD`, `REIKS_MAIL_FROM` e `REIKS_FRONTEND_URL` (base do link). Em produção, as credenciais vão como segredo do Fly (`fly secrets set`), não no `fly.toml`.  
* Alterar `request_password_reset` para montar `{REIKS_FRONTEND_URL}/pages/redefinir-senha.html?token=...` e enviar. A resposta continua genérica, e o modo dev continua existindo.

python

```py
if user is not None:
    token = create_password_reset_token(user["id"])
    link = f"{current_app.config['FRONTEND_URL']}/pages/redefinir-senha.html?token={token}"
    enviar_em_segundo_plano(user["email"], link)  # não bloqueia nem muda a resposta
```

**2\. Cuidados específicos deste projeto**

* **Envio em segundo plano:** o Dockerfile roda gunicorn com 1 worker e 4 threads. Um envio síncrono prende a thread. Além disso, a resposta ficaria mais lenta quando o e-mail existe, o que revela quem está cadastrado. Use uma thread de fundo e registre a falha em log sem alterar o 200\.  
* **Limite de reenvio:** hoje não há limite, então alguém pode disparar e-mails em massa. Dá para usar o `created_at` da tabela, com intervalo de uns 60 s. Como `create_password_reset_token` apaga o token anterior, o cooldown precisa consultar o último antes de apagar. Se o limite for atingido, responda o mesmo 200 genérico sem enviar, para não vazar nada.  
* **Qual URL vai no link:** o frontend é servido em mais de um lugar (Fly em `/static/`, o workflow do GitHub Pages e o site publicado em outro endereço). Por isso o `REIKS_FRONTEND_URL` precisa ser explícito.  
* **Provedor:** SMTP com `smtplib` não exige dependência nova. Já uma API HTTP (Resend, Brevo) evita problemas de porta de saída. Confira a política de SMTP do Fly antes de escolher.

**3\. Frontend (parte pequena)**

* Trocar os textos de "código" por "link": no sucesso, "Verifique sua caixa de entrada e o spam. O link vale 30 minutos."  
* Em `redefinir-senha.html`, sem token na URL, mostrar um estado de "link inválido ou expirado" com botão "Pedir novo link". Hoje o fluxo cai num campo para colar o código.  
* Desativar o botão "Enviar instruções" por uns 60 s após o envio, alinhado ao limite do backend.  
* Manter o bloco `linkCodigoDev` só para quando o token vier na resposta.

**4\. Testes**

* No `conftest.py`, trocar o envio por um mock e testar que:  
  * conta existente gera 1 e-mail cujo link contém o token;  
  * conta inexistente não gera e-mail;  
  * falha do provedor ainda devolve 200;  
  * o limite de reenvio não manda um segundo e-mail.  
* No frontend, adicionar um teste em `frontend/tests/*.test.cjs` para o estado de link inválido.

### **Ordem sugerida**

1. O grupo escolhe o provedor e define a URL base.  
2. Mailer e configurações.  
3. Alteração da rota e do limite de reenvio.  
4. Testes do backend.  
5. Ajustes de texto e estados no frontend.  
6. Atualizar a seção "Recuperação de senha" do README e testar o fluxo real com um e-mail verdadeiro.

Se a sua parte continuar sendo só o frontend, os itens 1 a 4 vão para quem cuida do backend, e você pode já adiantar o item 5\.

Quer que eu escreva os arquivos do frontend (`recuperar-senha.html`, `redefinir-senha.html` e `senha.js`) com essas mudanças?

**Resposta da segunda IA:** 

Obs: foi usado uma segunda IA para continuar pois a primeira acabou os tokens rs, enviei apenas o prompt inicial (o mesmo usado na primeira IA) da análise e continuar direto na implementação, o restante fiz na primeira IA.

Analisei a estrutura do projeto REIKS e encontrei algo importante: **o RF-27 já possui uma boa parte da implementação preparada.** Não precisamos desenvolver a recuperação de senha inteira do zero. O principal trabalho será completar a integração com o serviço de e-mail e ajustar o fluxo para que a redefinição aconteça por meio de um link enviado ao usuário.

Vou separar a análise em três partes: o que já existe, o que falta e como desenvolver o requisito aproveitando a arquitetura atual.

# **1\. Como o projeto está organizado**

O REIKS utiliza:

* **Frontend:** HTML, CSS, JavaScript e Bootstrap 5.3.3.  
* **Backend:** Python com Flask.  
* **Banco de dados:** SQLite.  
* **Autenticação:** tokens Bearer.  
* **Hospedagem:** frontend e API publicados no Fly.io.

Para o RF-27, os arquivos mais importantes são:

| Arquivo | Responsabilidade |
| ----- | ----- |
| `frontend/pages/login.html` | Tela de login e acesso à recuperação |
| `frontend/pages/recuperar-senha.html` | Formulário para informar o e-mail |
| `frontend/pages/redefinir-senha.html` | Formulário para cadastrar a nova senha |
| `frontend/js/senha.js` | Lógica das telas de recuperação |
| `frontend/js/api.js` | Comunicação com o backend |
| `backend/app/routes/auth.py` | Endpoints de autenticação e recuperação |
| `backend/app/password_reset.py` | Geração e validação dos tokens |
| `backend/app/schema.sql` | Estrutura da tabela de recuperação |

A organização atual é adequada. Podemos manter a estrutura existente, sem criar um módulo completamente novo para o requisito.

# **2\. O que já está implementado?**

Encontrei os seguintes elementos:

**Tela de recuperação**

Implementada

O usuário informa seu e-mail na página `recuperar-senha.html`.

**Solicitação ao backend**

Implementada

A rota `POST /senha/recuperar` recebe o endereço de e-mail.

**Geração do token**

Implementada

O backend gera um token aleatório e armazena somente seu hash no banco.

**Validação do token**

Implementada

O sistema verifica se o token é válido, se não expirou e se já foi utilizado.

**Redefinição da senha**

Implementada

A rota `POST /senha/redefinir` recebe o token e a nova senha.

**Envio de e-mail**

Não implementado

Ainda não existe integração com um provedor de e-mail.

Uma observação importante: o sistema já possui uma configuração chamada `REIKS_EXPOSE_RESET_TOKEN`, que permite devolver o token diretamente na resposta da API durante o desenvolvimento.

Isso possibilita testar a redefinição sem enviar e-mail, mas não representa o funcionamento final do RF-27.

**Outro detalhe positivo:** quando a senha é redefinida, os tokens de acesso anteriores deixam de funcionar. Isso já acontece porque a autenticação considera a versão do hash da senha.

# **3\. Como o RF-27 deverá funcionar?**

A ideia é fazer com que o usuário consiga recuperar o acesso sem precisar estar autenticado.

O fluxo será este:

## **Fluxo de recuperação de acesso**

1. **Usuário acessa o login**  
   Clica em "Esqueceu sua senha?".  
2. **Informa o e-mail**  
   Digita o endereço de e-mail associado à conta.  
3. **Backend processa a solicitação**  
   Verifica se existe uma conta associada e gera um token temporário.  
4. **Envio do e-mail**  
   O sistema envia uma mensagem contendo um link exclusivo para redefinição.  
5. **Usuário acessa o link**  
   É direcionado à página de criação de uma nova senha.  
6. **Cadastra a nova senha**  
   Informa a nova senha e sua confirmação.  
7. **Backend valida e atualiza**  
   Verifica o token, atualiza a senha e invalida o token utilizado.  
8. **Retorno ao login**  
   O usuário recebe uma confirmação e pode entrar com a nova senha.

## **4\. O que precisamos desenvolver?**

Eu dividiria o trabalho em quatro etapas.

### **Etapa 1 — Integração com serviço de e-mail**

Principal implementação pendente

Atualmente, o backend consegue gerar o token, mas não consegue enviar mensagens.

Precisaremos integrar um serviço de envio de e-mails.

Algumas possibilidades:

* Resend: serviço de envio de e-mails por API.  
* Brevo: permite envio de e-mails transacionais.  
* SMTP: possibilidade de utilizar um servidor de e-mail para realizar os envios.

Para o REIKS, minha sugestão seria utilizar o Resend, pela integração relativamente simples com Python.

O funcionamento seria:

1. O backend gera o token.  
2. Monta o link de recuperação.  
3. Envia o e-mail utilizando o serviço escolhido.  
4. O usuário recebe a mensagem com o link.

### **Etapa 2 — Ajustes no backend**

O arquivo `backend/app/routes/auth.py` já possui a rota:

```
POST /senha/recuperar
```

Precisaremos adaptar seu funcionamento para que, depois de gerar o token, ele solicite o envio do e-mail.

Também precisaremos configurar o endereço da página de redefinição.

O link terá uma estrutura semelhante a:

```
https://reiks.fly.dev/pages/redefinir-senha.html?token=TOKEN
```

O token será enviado no link, não na resposta pública da API.

Uma parte importante é manter a mensagem de resposta genérica:

> Se o e-mail estiver cadastrado, você receberá as instruções para recuperar sua senha.

Isso evita revelar se determinado endereço está ou não cadastrado no REIKS.

### **Etapa 3 — Ajustes no frontend**

Aqui temos uma vantagem: as duas páginas já existem e possuem boa parte da lógica necessária.

**Página** `recuperar-senha.html`

Já possui:

* Campo de e-mail.  
* Botão para solicitar recuperação.  
* Área para mensagens de sucesso e erro.

Precisaremos garantir que a mensagem apresentada corresponda ao novo funcionamento: informar que as instruções foram enviadas, sem revelar se a conta existe.

**Página** `redefinir-senha.html`

Já possui:

* Campo para nova senha.  
* Campo para confirmação.  
* Validação de tamanho mínimo.  
* Botões para mostrar ou ocultar senha.

O JavaScript também já consegue ler o token recebido pela URL e enviá-lo ao backend.

Portanto, não vejo necessidade de reconstruir essas telas. Os ajustes serão principalmente de integração e pequenos refinamentos de comportamento.

### **Etapa 4 — Testes**

O projeto já possui `backend/tests/test_password_reset.py`, com testes para várias situações.

Precisaremos manter e validar:

| Cenário | Resultado esperado |
| ----- | ----- |
| E-mail cadastrado | Solicitação processada e e-mail enviado |
| E-mail não cadastrado | Mesma mensagem genérica |
| Token válido | Permite redefinir a senha |
| Token expirado | Impede a redefinição |
| Token já utilizado | Impede reutilização |
| Nova senha muito curta | Impede o cadastro |
| Senhas diferentes | Frontend informa a divergência |
| Nova solicitação | Invalida o token anterior |
| Senha redefinida | Login funciona com a nova senha |

Também será necessário testar o envio real de e-mail em ambiente de desenvolvimento e depois na aplicação publicada.

# **5\. Cuidados importantes de segurança**

O projeto já implementa algumas proteções boas. Eu manteria todas elas.

* **Token aleatório:** continuar utilizando geração criptograficamente segura.  
* **Armazenamento:** guardar somente o hash do token no banco.  
* **Expiração:** manter os 30 minutos já configurados.  
* **Uso único:** impedir que o mesmo link seja utilizado novamente.  
* **Invalidação:** uma nova solicitação deve invalidar a anterior.  
* **Senha:** armazenar somente o hash, nunca a senha original.  
* **Resposta genérica:** não revelar se o e-mail pertence a uma conta.  
* **Configurações privadas:** armazenar a chave do provedor e outras credenciais em variáveis de ambiente, nunca no GitHub.

Eu acrescentaria também uma proteção contra solicitações excessivas de recuperação, para evitar abuso do serviço de envio de e-mails.

Há outro cuidado: o endereço utilizado para montar o link precisa ser confiável e configurado pelo servidor, nunca aceito diretamente de uma informação enviada pelo navegador.

# **6\. Quais arquivos serão modificados?**

Minha previsão é que o requisito possa ser desenvolvido aproveitando quase toda a estrutura atual.

| Arquivo | Alteração necessária |
| ----- | ----- |
| `backend/app/password_reset.py` | Manter a geração e validação; integrar o envio do link |
| `backend/app/routes/auth.py` | Acionar o envio do e-mail na solicitação |
| `backend/app/__init__.py` | Adicionar configurações do serviço de e-mail |
| `backend/.env.example` | Documentar as novas variáveis de ambiente |
| `backend/requirements.txt` | Adicionar dependência, caso a integração escolhida exija |
| `frontend/js/senha.js` | Ajustar mensagens e comportamento do fluxo |
| `frontend/pages/recuperar-senha.html` | Pequenos ajustes na mensagem de confirmação |
| `frontend/pages/redefinir-senha.html` | Ajustes, se necessários, na apresentação dos estados do token |

**Não vejo necessidade de alterar a estrutura do banco de dados.** A tabela `password_reset_tokens` já existe e possui os campos necessários.

Também não precisamos criar novas páginas, pois as duas telas já estão prontas.

# **7\. Minha recomendação para o desenvolvimento**

Eu seguiria esta ordem:

## **Plano de desenvolvimento do RF-27**

1. **Preparação**  
   Revisar a implementação existente e definir o serviço de e-mail.  
2. **Backend**  
   Integrar o envio do e-mail e configurar a montagem do link de recuperação.  
3. **Frontend**  
   Ajustar as telas existentes para o fluxo por link.  
4. **Testes locais**  
   Testar solicitações, envio, validade do link e redefinição da senha.  
5. **Publicação**  
   Configurar as credenciais no ambiente de hospedagem e validar o funcionamento publicado.

## **8\. O que precisamos decidir antes de começar?**

Existe uma decisão importante: qual será o serviço responsável pelo envio dos e-mails.

Minha indicação é o Resend, mas precisamos considerar que ele exige configuração de remetente e, para envio em produção, configuração de domínio.

**Minha avaliação final:** o REIKS já tem uma base muito boa para esse requisito. A parte mais importante da lógica de recuperação está pronta. O que realmente falta é conectar essa lógica ao envio de e-mail e finalizar a experiência do usuário. 

* Questão 2


A IA recebeu um arquivo zip do projeto para que fosse feito uma análise inicial do que já tinha preparado e que poderia ser usado. A segunda IA recebeu o mesmo para ter o contexto e fazer a parte da implementação.

Não foram usados Skills no desenvolvimento do projeto.

