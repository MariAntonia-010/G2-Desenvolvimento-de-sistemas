# RF-27 — Recuperação de acesso

Projeto REIKS · Especificação de requisito · Versão 0.1 (rascunho para validação da equipe) · 04/12/2026

## 1. Objetivo e escopo

**Objetivo.** Permitir que o proprietário que esqueceu a senha recupere o acesso à conta recebendo, no e-mail cadastrado, um link para criar uma nova senha, e permitir que o administrador acompanhe as solicitações de recuperação.

**Dentro do escopo**

- Solicitação de recuperação por e-mail e envio do link de redefinição.
- Redefinição da senha a partir do link.
- Registro e consulta das solicitações pelo administrador.

**Fora do escopo (nesta versão)**

- Recuperação por SMS ou outro canal.
- Perguntas de segurança e autenticação em dois fatores.
- Redefinição de senha de terceiros feita pelo administrador.

**Observação.** Os documentos do repositório (`docs/`) não trazem o texto original do RF-27, apenas citam o RF-1. Esta especificação parte do enunciado informado pela equipe e deve ser confrontada com os critérios de aceite oficiais (decisão D-01).

**Legenda de situação.** *Existe* = já implementado e testado no projeto. *Novo* = precisa ser desenvolvido. *Decisão* = depende de definição da equipe (seção 8).

## 2. Situação atual do projeto

Verificação feita no código do `reiks-main.zip`; os 8 testes de `backend/tests/test_password_reset.py` passam.

### 2.1 O que já existe

| Camada | Item | Onde |
| --- | --- | --- |
| Banco | Tabela `password_reset_tokens` (hash do token, `expires_at`, `used_at`, `created_at`, vínculo com o usuário) | `backend/app/schema.sql` |
| Backend | Geração do token com `secrets.token_urlsafe(32)`, guardado só como hash SHA-256, validade de 30 minutos, uso único | `backend/app/password_reset.py` |
| Backend | Uma nova solicitação apaga o token pendente anterior do usuário | `password_reset.py` |
| Backend | `POST /senha/recuperar` com resposta genérica (não revela se o e-mail existe) | `backend/app/routes/auth.py` |
| Backend | `POST /senha/redefinir` (token + `nova_senha` com mínimo de 8 caracteres; erros de token inválido, usado ou expirado) | `routes/auth.py` |
| Backend | Após a troca, os tokens de login antigos deixam de valer (`password_version`) | `backend/app/auth.py` |
| Backend | Modo de desenvolvimento: `REIKS_EXPOSE_RESET_TOKEN=true` devolve o token na resposta | `app/__init__.py` |
| Frontend | Telas `recuperar-senha.html` e `redefinir-senha.html` | `frontend/pages/` |
| Frontend | `senha.js` já lê `?token=` da URL, esconde o campo do código e limpa a barra de endereço | `frontend/js/senha.js` |
| Frontend | Link “Esqueceu sua senha?” no login e aviso de sucesso em `login.html?senha=redefinida` | `frontend/pages/login.html` |
| Frontend | Funções `apiRecuperarSenha` e `apiRedefinirSenha` | `frontend/js/api.js` |
| Docs | Seção “Recuperação de senha” no README do backend | `backend/README.md` |

### 2.2 O que não existe

- Nenhum envio de e-mail: não há módulo de e-mail, nem variáveis de provedor, nem URL base do frontend para montar o link. O README confirma que o envio “ainda depende da escolha de um provedor”.
- Nenhum limite de reenvio.
- Nenhum histórico de solicitações: tokens não usados são apagados a cada nova solicitação.
- Nenhum conceito de administrador: a tabela `users` não tem papel, não há `admin_required`, rotas ou telas administrativas.
- As telas ainda falam em “código de recuperação”, e não em link recebido por e-mail.

## 3. Regras de negócio

### 3.1 Solicitação

| ID | Regra | Situação |
| --- | --- | --- |
| RN-01 | Qualquer visitante, sem login, pode solicitar a recuperação informando um e-mail em formato válido. | Existe |
| RN-02 | A resposta é sempre a mesma mensagem genérica (HTTP 200), exista ou não conta com o e-mail, e o tempo de resposta não deve denunciar a diferença. | Mensagem existe; tempo equivalente é novo |
| RN-03 | Existe um intervalo mínimo entre solicitações do mesmo e-mail (sugerido: 60 s). Dentro do intervalo nada é enviado e a resposta continua genérica. | Novo (D-05) |
| RN-04 | Cada solicitação gera um token novo e invalida o token pendente anterior do mesmo usuário. | Existe |

### 3.2 Token e link

| ID | Regra | Situação |
| --- | --- | --- |
| RN-05 | O token tem 32 bytes aleatórios e é armazenado apenas como hash SHA-256. | Existe |
| RN-06 | O token vale 30 minutos e só pode ser usado uma vez. | Existe (D-04) |
| RN-07 | O link tem a forma `{REIKS_FRONTEND_URL}/pages/redefinir-senha.html?token=<token>` e usa HTTPS fora do ambiente local. | Novo (D-03) |
| RN-08 | O token nunca é gravado em log em produção, nunca é exibido ao administrador e só volta na resposta da API quando `REIKS_EXPOSE_RESET_TOKEN` está ativo (apenas desenvolvimento). | Parcial |

### 3.3 Envio do e-mail

| ID | Regra | Situação |
| --- | --- | --- |
| RN-09 | Para conta existente, enviar ao e-mail cadastrado uma mensagem com o link, o prazo de validade e a orientação “se não foi você, ignore este e-mail”. | Novo |
| RN-10 | O envio não bloqueia a requisição (execução em segundo plano, com timeout curto). Falha no envio não altera a resposta ao usuário e é registrada. | Novo |
| RN-11 | Credenciais do provedor ficam em variáveis de ambiente ou segredos do Fly, nunca no repositório. | Novo |
| RN-12 | Opcional: enviar um e-mail de aviso quando a senha for alterada. | Novo (D-08) |

### 3.4 Redefinição

| ID | Regra | Situação |
| --- | --- | --- |
| RN-13 | A nova senha tem no mínimo 8 caracteres e deve coincidir com a confirmação (validação também no frontend). | Existe |
| RN-14 | Token inexistente ou já usado gera erro; token vencido gera erro específico de expiração. | Existe |
| RN-15 | Ao redefinir, o token é marcado como usado, a senha é trocada e os tokens de login anteriores deixam de valer. | Existe |
| RN-16 | Link inválido, usado ou expirado leva a uma mensagem clara com a opção “Pedir novo link”. | Novo (frontend) |

### 3.5 Acompanhamento pelo administrador

| ID | Regra | Situação |
| --- | --- | --- |
| RN-17 | Toda solicitação de conta existente gera um registro de acompanhamento com status e datas. | Novo |
| RN-18 | Solicitações de e-mails não cadastrados podem ou não ser registradas. | Decisão (D-11) |
| RN-19 | Somente usuário com papel de administrador acessa o acompanhamento: sem login retorna 401; sem permissão retorna 403. | Novo (D-10) |
| RN-20 | O administrador consulta as solicitações; nunca vê token, link ou senha e não redefine a senha de outra pessoa. Ações adicionais (reenviar, invalidar) dependem de decisão. | Novo (D-13) |
| RN-21 | O histórico é mantido por um prazo definido e depois removido. | Decisão (D-14) |

### 3.6 Status de uma solicitação

| Status | Significado |
| --- | --- |
| `registrada` | Solicitação criada, envio ainda não concluído. |
| `enviada` | O provedor aceitou o e-mail. |
| `falha_envio` | O envio falhou; o motivo fica registrado (sem dados sensíveis). |
| `utilizada` | O usuário redefiniu a senha com o link. |
| `substituida` | Uma solicitação mais nova invalidou esta. |
| `expirada` | Não é gravada: é calculada na consulta quando o status é `enviada` e `expires_at` já passou. |

## 4. Fluxos

### 4.1 Fluxo principal

1. O usuário abre “Esqueceu sua senha?” e informa o e-mail.
2. O sistema valida o formato e responde a mensagem genérica.
3. Se a conta existe e o intervalo mínimo foi respeitado, o sistema gera o token, registra a solicitação e dispara o e-mail em segundo plano.
4. O usuário abre o link recebido; a tela de nova senha lê o token e limpa a URL.
5. O usuário informa e confirma a nova senha.
6. O sistema troca a senha, marca o token como usado, atualiza a solicitação para `utilizada` e invalida os logins anteriores.
7. O usuário é levado ao login com o aviso de senha redefinida.

### 4.2 Fluxos alternativos

- **A1. E-mail não cadastrado.** Mesma resposta genérica; nada é enviado (registro conforme D-11).
- **A2. Solicitação dentro do intervalo.** Mesma resposta genérica; nenhum novo e-mail; o token anterior continua válido.
- **A3. Falha no provedor.** O usuário vê a resposta genérica; a solicitação fica `falha_envio` e aparece para o administrador.
- **A4. Link expirado ou já usado.** A tela informa o motivo e oferece “Pedir novo link”.
- **A5. Página de redefinição aberta sem token.** A tela informa que o link é inválido e oferece “Pedir novo link”.

## 5. Alterações necessárias no sistema

### 5.1 Backend

| Arquivo | Alteração |
| --- | --- |
| `app/mailer.py` (novo) | Função `send_password_reset_email(destino, link)` com assunto, texto simples e HTML; timeout curto; sem registrar o token em log em produção. |
| `app/__init__.py` | Novas configurações: `REIKS_MAIL_HOST`, `REIKS_MAIL_PORT`, `REIKS_MAIL_USER`, `REIKS_MAIL_PASSWORD`, `REIKS_MAIL_FROM`, `REIKS_FRONTEND_URL`. Aviso em log se faltarem em produção, como já ocorre com `SECRET_KEY`. |
| `app/password_reset.py` | Consulta do último token para o intervalo mínimo (antes do `DELETE`), criação e atualização do registro de acompanhamento (`enviada`, `falha_envio`, `utilizada`, `substituida`). |
| `app/routes/auth.py` | `request_password_reset` monta o link, aplica o intervalo mínimo e dispara o envio em segundo plano, mantendo a resposta genérica. `reset_password` atualiza o status para `utilizada`. |
| `app/auth.py` | Novo decorador `admin_required` (reaproveita `login_required`, retorna 403 sem permissão). |
| `app/routes/admin.py` (novo) | Blueprint com as rotas de consulta, registrado em `create_app`. |
| `app/users.py` | Incluir `papel` na serialização do usuário, para o frontend decidir se mostra o menu de administração. |

### 5.2 Banco de dados

Todas as mudanças seguem o padrão de migração já usado em `db.py` (`_migrate_*`) e precisam de aprovação de quem responde pelo banco (D-16).

```sql
-- Histórico de solicitações (o token continua em password_reset_tokens)
CREATE TABLE IF NOT EXISTS password_reset_requests (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,                 -- NULL se o e-mail não está cadastrado (D-11)
    email TEXT NOT NULL,
    status TEXT NOT NULL,            -- registrada | enviada | falha_envio | utilizada | substituida
    failure_reason TEXT,
    created_at INTEGER NOT NULL,
    expires_at INTEGER,
    sent_at INTEGER,
    finished_at INTEGER,
    FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE SET NULL
);
CREATE INDEX IF NOT EXISTS idx_pw_requests_created ON password_reset_requests (created_at);

-- Papel do usuário (se a decisão D-10 for por coluna)
ALTER TABLE users ADD COLUMN papel TEXT NOT NULL DEFAULT 'proprietario';
```

Colunas opcionais de IP e navegador dependem de D-12.

### 5.3 Frontend

| Arquivo | Alteração |
| --- | --- |
| `pages/recuperar-senha.html` e `js/senha.js` | Textos de “código” para “link”; mensagem de sucesso orientando a conferir a caixa de entrada e o spam e informando a validade; botão desativado por cerca de 60 s após o envio; manter o bloco de desenvolvimento só quando o token vier na resposta. |
| `pages/redefinir-senha.html` e `js/senha.js` | Estado de “link inválido ou expirado” com botão “Pedir novo link” (fluxos A4 e A5); campo de colar código conforme D-09. |
| `js/api.js` | Nova função para listar as solicitações do administrador. |
| `pages/admin-solicitacoes.html`, `js/admin-solicitacoes.js` e CSS (novos) | Tela do administrador com lista, filtros por status, e-mail e período, paginação e estados de carregando, vazio e erro. |
| `js/layout.js` / `pages/home.html` | Item de menu “Administração” visível apenas para `papel = admin`; a tela redireciona quem não tem permissão. |

### 5.4 Infraestrutura e configuração

- Atualizar `backend/.env.example` com as novas variáveis.
- Cadastrar credenciais e `REIKS_FRONTEND_URL` como segredos do Fly (`fly secrets set`), sem colocá-los no `fly.toml`.
- Definir como será criado o primeiro administrador (D-10).

### 5.5 Testes

- **Backend**, com o envio simulado (mock): conta existente envia 1 e-mail cujo link contém o token; conta inexistente não envia; falha do provedor ainda retorna 200 e registra `falha_envio`; solicitação dentro do intervalo não envia; status `utilizada` e `substituida`; rotas do administrador com 401, 403 e 200; resposta do administrador sem token nem link.
- **Frontend** (`frontend/tests/*.test.cjs`): estados de link inválido e expirado; botão de reenvio desativado; menu de administração restrito.
- Smoke manual com um e-mail real antes da entrega.

### 5.6 Documentação

Atualizar a seção “Recuperação de senha” do `backend/README.md` (fim da dependência do provedor, novas variáveis e rotas) e registrar o RF-27 nos documentos de sprint.

## 6. Contratos de API

**Sem mudança de contrato (compatíveis com o frontend atual)**

- `POST /senha/recuperar` — corpo `{"email": "..."}`; resposta 200 com `mensagem` genérica; 400 para e-mail inválido. O campo `token_recuperacao` só aparece em desenvolvimento.
- `POST /senha/redefinir` — corpo `{"token": "...", "nova_senha": "..."}`; 200, ou 400 para token inválido, usado ou expirado e para senha curta.

**Novos (proposta)**

- `GET /admin/senha/solicitacoes` — filtros opcionais `status`, `email`, `de`, `ate`, `pagina`, `limite`. Resposta 200:

```json
{
  "itens": [
    {
      "id": 12,
      "email": "maria@example.com",
      "usuario_nome": "Maria Clara",
      "status": "enviada",
      "criado_em": "2026-12-04T14:02:11Z",
      "enviado_em": "2026-12-04T14:02:13Z",
      "expira_em": "2026-12-04T14:32:11Z",
      "concluido_em": null,
      "motivo_falha": null
    }
  ],
  "total": 1,
  "pagina": 1
}
```

Erros: 401 sem login, 403 sem papel de administrador.

- `GET /admin/senha/solicitacoes/<id>` — detalhe de uma solicitação (opcional).
- `POST /admin/senha/solicitacoes/<id>/invalidar` e `.../reenviar` — apenas se aprovados em D-13.
- `POST /login` passa a devolver `usuario.papel`.

## 7. Critérios de aceite

**Solicitação e e-mail**

- **CA-01.** Dado um e-mail cadastrado, quando o usuário solicita a recuperação, então a tela exibe a mensagem genérica e um e-mail chega ao endereço com o link de redefinição.
- **CA-02.** Dado um e-mail não cadastrado, quando o usuário solicita a recuperação, então a tela exibe exatamente a mesma mensagem e nenhum e-mail é enviado.
- **CA-03.** Dado um e-mail em formato inválido, quando o usuário envia o formulário, então a tela exibe “Informe um e-mail válido” e nada é enviado.
- **CA-04.** Dado que uma solicitação foi feita há menos do intervalo mínimo, quando o usuário solicita de novo, então nenhum novo e-mail é enviado e a resposta continua genérica.
- **CA-05.** Dado que o provedor de e-mail está indisponível, quando o usuário solicita a recuperação, então a resposta ao usuário é a mesma e a solicitação fica `falha_envio` para o administrador.
- **CA-06.** O e-mail contém o link com HTTPS, o prazo de validade e a orientação “se não foi você, ignore”; o link abre a tela de nova senha.

**Redefinição**

- **CA-07.** Dado um link válido, quando o usuário informa e confirma uma senha com 8 ou mais caracteres, então a senha é trocada, o login antigo deixa de funcionar e o novo funciona.
- **CA-08.** Dado um link já utilizado, quando o usuário tenta usá-lo de novo, então a tela informa que o link é inválido e oferece “Pedir novo link”.
- **CA-09.** Dado um link com mais de 30 minutos, quando o usuário o abre e envia a nova senha, então a tela informa que o link expirou e oferece “Pedir novo link”.
- **CA-10.** Dadas duas solicitações seguidas, quando o usuário usa o link mais antigo, então ele é rejeitado e apenas o mais recente é aceito.
- **CA-11.** Dada uma sessão aberta antes da troca de senha, quando a senha é redefinida, então a sessão antiga recebe 401 na próxima requisição.
- **CA-12.** Dada a tela de redefinição aberta sem token, então ela mostra “link inválido” e não exibe o formulário de senha.

**Segurança**

- **CA-13.** O token não aparece em logs de produção, em respostas da API de produção, na tela do administrador nem na barra de endereço após o carregamento da página.
- **CA-14.** No banco, o token é gravado apenas como hash.

**Acompanhamento pelo administrador**

- **CA-15.** Dado um administrador autenticado, quando ele abre a tela de solicitações, então vê a lista com e-mail, status, data da solicitação, data de envio, expiração e motivo da falha, paginada.
- **CA-16.** Dado um administrador, quando filtra por status, e-mail ou período, então a lista mostra apenas as solicitações correspondentes.
- **CA-17.** Dada uma solicitação enviada cujo prazo passou sem uso, então ela aparece como `expirada`.
- **CA-18.** Dado um usuário comum autenticado, quando acessa a rota ou a tela de administração, então recebe 403 (ou é redirecionado) e o menu “Administração” não aparece para ele.
- **CA-19.** Dado um visitante sem login, quando acessa a rota de administração, então recebe 401.
- **CA-20.** Em nenhum retorno ao administrador há token, link de redefinição ou senha.

**Qualidade**

- **CA-21.** A suíte de testes do backend e do frontend passa no CI (`testes.yml`) com os novos testes da seção 5.5.
- **CA-22.** O fluxo completo funciona em produção com um e-mail real (smoke manual registrado na entrega).

## 8. Decisões que dependem da equipe

| ID | Decisão | Opções | Sugestão | Bloqueia |
| --- | --- | --- | --- | --- |
| D-01 | Texto oficial e critérios de aceite do RF-27 | Confirmar se o acompanhamento pelo administrador faz parte do requisito | Confirmar com o grupo e o professor antes de implementar | Todo o escopo |
| D-02 | Provedor de e-mail | SMTP (Gmail com senha de app, Brevo) ou API HTTP (Resend, Brevo) | Conferir limites do plano gratuito e a política de portas SMTP do Fly; API HTTP evita problema de porta | Envio |
| D-03 | URL base do link (frontend oficial) | Fly (`/static`), GitHub Pages ou o site publicado em outro endereço | Um único endereço oficial, definido em `REIKS_FRONTEND_URL` | Envio |
| D-04 | Validade do link | 30 min (atual) ou outro prazo | Manter 30 min | Não |
| D-05 | Intervalo entre solicitações e limite por hora | 60 s; limite por hora opcional | 60 s no MVP | Não |
| D-06 | Remetente e domínio | Endereço de envio, verificação de domínio (SPF/DKIM) | Usar o que o provedor permitir; registrar a limitação | Envio |
| D-07 | Conteúdo do e-mail | Assunto, texto, assinatura, idioma | Texto curto em português, com prazo e aviso “se não foi você” | Não |
| D-08 | E-mail de aviso após a troca de senha | Incluir ou deixar fora | Incluir (baixo custo, aumenta a segurança) | Não |
| D-09 | Campo de colar o código manualmente | Manter como alternativa ou remover | Ocultar no fluxo normal; o link é o caminho principal | Frontend |
| D-10 | Quem é o administrador e como é criado | Coluna `papel` em `users` ou lista de e-mails em variável de ambiente; criação do primeiro administrador | Coluna `papel` com promoção manual do primeiro administrador no banco | Acompanhamento |
| D-11 | Registrar tentativas com e-mail não cadastrado | Registrar, registrar de forma agregada ou não registrar | Não registrar o e-mail de terceiros no MVP | Acompanhamento |
| D-12 | Dados técnicos da solicitação (IP, navegador) | Coletar ou não | Não coletar no MVP (LGPD; atrás do proxy do Fly o IP exige tratamento extra) | Não |
| D-13 | Ações do administrador | Apenas consultar, ou também reenviar e invalidar | Apenas consultar no MVP; nunca redefinir a senha de outra pessoa | Acompanhamento |
| D-14 | Retenção do histórico | Por exemplo 90 dias, ou indefinido | 90 dias | Não |
| D-15 | Alertas ao administrador | Sem alerta, ou aviso em muitas falhas ou muitas solicitações do mesmo e-mail | Sem alerta no MVP | Não |
| D-16 | Responsável pelo backend e pelas mudanças de banco | Quem implementa e aprova schema e migrações | Definir antes de iniciar a Fase 2 | Backend |

## 9. Riscos e pontos de atenção

- **Porta de saída SMTP no Fly.** Pode ser bloqueada; validar cedo, antes de construir o restante.
- **Envio em segundo plano.** O servidor roda com 1 worker e 4 threads; um envio síncrono prende a thread e denuncia, pelo tempo de resposta, quais e-mails existem. O envio em thread pode se perder se o processo reiniciar — aceitável para o MVP, com a falha registrada.
- **E-mail na caixa de spam.** Sem domínio verificado, a entrega é menos confiável; orientar o usuário na mensagem de sucesso.
- **Frontend publicado em mais de um lugar.** Um `REIKS_FRONTEND_URL` errado gera links que levam à versão errada.
- **Primeiro administrador.** Sem um procedimento definido, ninguém acessa a tela nova.
- **Cota do provedor.** Um pico de solicitações pode esgotar o plano gratuito; o intervalo mínimo (RN-03) ajuda.
- **Token na URL.** Fica no histórico do navegador até a página limpar a URL (`senha.js` já faz isso); manter HTTPS e validade curta.

## 10. Plano de implementação sugerido

| Fase | Entrega | Camada |
| --- | --- | --- |
| 1 | Fechar D-01, D-02, D-03, D-10, D-11 e D-16 | Equipe |
| 2 | `mailer.py`, configurações, alteração de `request_password_reset` com envio em segundo plano e intervalo mínimo; testes do envio | Backend |
| 3 | Tabela de solicitações, atualização de status e papel do usuário (migrações) | Backend / banco |
| 4 | `admin_required` e rotas `GET /admin/senha/solicitacoes`; testes de permissão | Backend |
| 5 | Ajustes das telas de recuperação e redefinição (textos, link inválido, reenvio com espera) | Frontend |
| 6 | Tela de administração e item de menu restrito | Frontend |
| 7 | README, variáveis no `.env.example`, segredos no Fly e smoke com e-mail real | Equipe |

As fases 5 e 6 podem começar em paralelo à 2 e à 3 usando o contrato da seção 6 com dados simulados.
