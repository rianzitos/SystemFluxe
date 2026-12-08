<p align="center">
  <img src="https://fluxeteam.com.br/public/img/logotipo.svg" width="300" align="middle" alt="Logo Fluxe" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://fluxeteam.com.br/public/img/logo_sicapda.png" width="300" align="middle" alt="Logo SICAPDA" />
</p>

---

# SICAPDA

**Sistema Inteligente de Controle de Acesso e Previsão de Demanda Alimentar**

Desenvolvido por [Fluxe](#-sobre-a-fluxe) — Soluções Inteligentes.

---

## Sobre a Fluxe

A **Fluxe** é uma empresa de tecnologia sediada em Mococa - SP, formada por uma equipe que acredita no poder da tecnologia para transformar ideias simples em soluções que realmente ajudam pessoas.

Nosso propósito é usar a tecnologia para resolver problemas reais e gerar impacto positivo, indo além de apenas criar sistemas: buscamos transformar rotinas e contribuir para uma gestão mais eficiente e consciente. O SICAPDA é o principal projeto desenvolvido pela Fluxe até o momento.

## Sobre o SICAPDA

O **SICAPDA** é uma plataforma web voltada para instituições (empresas, escolas, condomínios etc.) que precisam gerenciar simultaneamente **controle de acesso** de pessoas e **planejamento da demanda de refeições** em seus refeitórios.

O sistema une essas duas frentes em um único painel de gestão, com o objetivo de tornar os processos mais **seguros, eficientes e previsíveis**:

- **Controle de Acesso** — gestão de entradas e saídas de colaboradores, visitantes e estudantes, com autenticação segura (senha, cartão RFID e biometria).

- **Previsão de Demanda Alimentar** — algoritmos que preveem a quantidade de refeições necessárias (café, almoço, jantar e ceia) com base em dados históricos, reduzindo desperdício e otimizando compras.

- **Relatórios e Dashboards** — acompanhamento em tempo real de métricas de acesso e consumo para apoiar a tomada de decisão.

- **Gestão Integrada** — cadastro de empresas, usuários, turnos e integrações (ERP, RH, folha de pagamento, Active Directory/Azure AD).

## Estrutura do Projeto

O sistema é dividido em três frentes principais:

```
SystemFluxe/
├── index.html              # Landing page institucional da Fluxe
├── app/
│   ├── views/
│   │   ├── indexSys.html   # Landing page do SICAPDA (com as seções do aplicativo e o download)
│   │   ├── login.php       # Tela de login
│   │   ├── cadastro.php    # Wizard de cadastro de empresa/administrador
│   │   └── painel.php      # Painel interno (protegido)
│   ├── controllers/        # Regras de negócio (Acesso, Usuário, Demanda, Relatório, API do app, download do app)
│   ├── models/             # Entidades do sistema (Usuario, Empresa, Acesso, Refeicao...)
│   ├── middleware/         # Autenticação, controle de papéis e logs
│   └── routes/web.php       # Roteamento das rotas públicas e protegidas
├── config/                  # Configurações de app e banco de dados
├── public/                  # CSS, JS, imagens e o vídeo "Ver como funciona" (public/video/)
│   ├── aplicativo/          # Versão web do aplicativo (Flutter), que abre no navegador e instala como app
│   └── visor/               # Visor no navegador da catraca e da balança (no lugar do LCD; veja iot/README.md)
├── storage/downloads/       # Instaladores do aplicativo (Windows e Android) e manifestos, fora de public/
├── bin/emails.php           # Tarefa agendada dos e-mails automáticos (alerta de desperdício e resumo diário)
├── iot/                     # Firmware da catraca (ESP32 + RFID) e o passo a passo da integração IoT
└── ia/                      # API e modelos em Python para previsão de demanda
```

## Relatórios e Assistente virtual

- **/relatorios** — **uma linha por permanência** (cada entrada com a sua saída): quem sai e volta no mesmo dia aparece em duas linhas, e quem ainda está dentro aparece como "No local". Filtros por nome, período e função, indicadores (total de permanências, hoje, duração média, pico de entrada), paginação e exportação (`/relatorios/exportar`): **Exportar Excel** baixa um `.xlsx` (`?formato=xlsx`, gerado por `app/helpers/Xlsx.php`, sem biblioteca) com datas e horas de verdade, duração somável (`[h]:mm`), colunas na largura certa, cabeçalho fixo com filtro e impressão em paisagem; o botão **CSV** também abre legível no Excel: como o CSV não guarda largura de coluna, a data vai como texto curto do Excel (`="13/11/26"`, que cabe na coluna padrão em vez de virar `########`) e a saída de um turno da noite como `02:10 +1d`. A permanência pertence ao dia da entrada: um turno da noite (22h → 02h) aparece no dia em que começou, com "+1 dia" na saída. Uma entrada sem saída depois dela (esqueceu de bater) mostra "—", e uma saída solta, sem entrada antes, não vira linha. O total bate com "Acessos Realizados" do painel, que conta as entradas.
- **/assistente** — assistente virtual com **IA** (gratuita, por padrão o Gemini do Google), que responde **só sobre o SICAPDA**: os dados da empresa (previsão de pessoas, refeições e kg, desperdício, acessos, presentes agora, alertas, dispositivos IoT) e dúvidas de uso do sistema (onde fica cada função, passo a passo, quem pode fazer o quê, o aplicativo). Pedidos fora disso (conhecimentos gerais, programação, receitas...) são recusados com educação, e tentativas de mudar as regras pela conversa são ignoradas. Detalhes em [Assistente com IA](#assistente-com-ia). Sem a chave da API, quem responde é o motor local em PHP (`app/models/Assistente.php`, por palavras-chave), que entende "previsão para amanhã", "previsão para sexta", "previsão semanal", "desperdício" ou "precisão". A previsão (`app/models/Previsao.php`) usa média ponderada dos últimos dias da semana equivalentes + tendência recente, converte pessoas em refeições (meta do cadastro) e em kg (produção real − desperdício), considera feriados nacionais e mede a própria precisão refazendo os últimos 30 dias.
- **/producao** — **cadastro da produção de refeições** (item *Produção* do menu; atalhos na Análise mensal e no gráfico "Previsão de Demanda" do Painel). Para cada dia e refeição (café, almoço, jantar e ceia): quilos **produzidos** e **desperdiçados** (o desperdício também chega pela balança; digitar só o produzido mantém o que a balança mandou). Mostra o **previsto** de cada refeição, o % de desperdício contra a meta (8%) enquanto se digita, a previsão de pessoas e kg do dia e os últimos 14 dias (toque para corrigir um dia). Qualquer usuário da empresa registra; datas futuras são recusadas. Grava em `producao_refeicoes`, a mesma tabela que o painel (Previsto × Realizado, distribuição), a análise mensal, a previsão de kg e os alertas leem, então tudo se atualiza sozinho (as telas abertas também, pelo tempo real). O **previsto** é o que a previsão calculava para aquele dia só com os dados de antes dele, gravado na primeira vez que o dia recebe produção (não muda depois). Se o % passar da meta, sai o e-mail de desperdício alto. Regras em `app/models/RegistroProducao.php`, usadas pelo site (`ProducaoController`: `GET /producao/dados?data=`, `POST /producao/salvar` com CSRF) e pelo app (`GET/POST /api/producao`). Teste: `python3 tests/producao_http.py`.
- **Menu lateral** — um só para todas as telas internas (`app/views/partials/sidebar.php`, `public/js/sidebar.js`). No computador, o botão « recolhe o menu para uma faixa só com os ícones (o nome aparece ao passar o mouse) e » abre de novo; atalho **Ctrl + B**; a escolha fica salva no navegador (`localStorage` `sicapda_menu`). No celular é uma gaveta: abre no ☰ e fecha no X, no fundo escuro, com Esc ou ao escolher uma tela.
- Painel, Análise mensal e Pessoas leem do banco (`app/models/Painel.php`, `Acesso.php`, `Producao.php`), sempre filtrando pela empresa do usuário logado.

### Assistente com IA

- **Como funciona** — `app/models/AssistenteIA.php` envia a pergunta (com as últimas mensagens da conversa) para o serviço de IA por `app/helpers/Llm.php` (cURL puro, sem Composer, como o `Smtp.php`). A IA não acessa o banco: quando precisa de um número, chama uma das **ferramentas** de `app/models/AssistenteFerramentas.php` (previsão de um dia, próximos dias, desperdício, acessos de um período, presentes agora, precisão, alertas e dispositivos), que usam os mesmos models das telas, só leem e **sempre filtram pela empresa de quem está logado** (a IA escolhe só datas e períodos). As ferramentas devolvem números agregados, sem nomes de pessoas.
- **O que ela sabe e o que recusa** — tudo fica em texto, em [`app/conhecimento/assistente.md`](app/conhecimento/assistente.md): as regras (só SICAPDA, sem Markdown, não inventar números, não executar ações) e a descrição de cada tela e função. Mudou uma tela? Atualize esse arquivo e o assistente passa a responder certo.
- **Configurar (grátis)** — o padrão é o **Gemini** (Google), com plano gratuito e sem cartão: crie a chave em <https://aistudio.google.com/apikey> e coloque em `IA_API_KEY` no `config/.env`. Opcionais: `IA_MODEL` (padrão `gemini-2.5-flash`), `IA_BASE_URL` e `ASSISTENTE_IA_LIMITE_HORA` (padrão 40 perguntas por usuário por hora; contadas em `storage/ia/`). Para usar outro provedor no mesmo formato (Groq, OpenRouter, Ollama...), troque `IA_BASE_URL`, `IA_MODEL` e `IA_API_KEY` (exemplos no `config/.env.example`). Sem a chave, nada muda: responde o motor local.
- **Limites do plano gratuito** — os provedores limitam as perguntas por minuto e por dia (cada pergunta que consulta dados usa 2 chamadas). Passou do limite, a IA falha ou a chave é inválida? O erro vai para o `error_log` e a resposta sai pelo motor local, então o chat nunca fica mudo. Em planos gratuitos o provedor pode usar o conteúdo enviado para melhorar os produtos dele (no Gemini, vale para o plano gratuito): vão só a pergunta, números agregados da empresa, o nome da empresa e o primeiro nome de quem pergunta, nunca nomes de funcionários nem a chave de ninguém.
- **Não está usando a IA?** Se o chat responder pelo modo básico, ele avisa ("A IA não respondeu agora") e, para o administrador, mostra o motivo e o que fazer. A página **`/assistente/diagnostico`** (só administrador) mostra a configuração lida do servidor (chave mascarada, modelo, cURL) e, em "Testar a IA agora", roda 4 etapas (conexão e chave, pergunta de uso com as ferramentas, pergunta com consulta aos dados e pergunta fora do assunto) parando na primeira que falhar. Os erros também ficam em `storage/ia/erros.log`. No **aplicativo** (1.4), o administrador abre o mesmo diagnóstico pelo ícone no topo do Assistente (`GET/POST /api/assistente/diagnostico`, só administrador; teste: `python3 tests/assistente_diagnostico_http.py`).
- **Site e app** — a tela `/assistente` (`POST /assistente/perguntar`) e o app (`POST /api/assistente`) usam o mesmo código e aceitam `{mensagem, historico}`; a resposta traz `ia: true` quando veio da IA.

Configuração local: copie `config/.env.example` para `config/.env` e importe `config/database.sql`.

Dados de exemplo (opcional, para testar e demonstrar): abra `config/dados_exemplo.sql` no Workbench e execute o script inteiro (Ctrl+Shift+Enter). Por padrão ele usa a primeira empresa; para escolher outra, veja o passo 1 do arquivo (`SET @emp = 8;`). Gera 40 funcionários trabalhando em turnos o dia todo e nos 7 dias da semana, com ~90 dias de acessos e de produção de refeições, então o painel, as pessoas presentes, a análise mensal e os relatórios aparecem preenchidos em qualquer dia e horário. **A cada execução ele apaga e recria** funcionários, credenciais, dispositivos, logs de acesso e produção da empresa escolhida (nunca de outra empresa, e nunca usuários, empresas ou metas de refeições). Use só em banco de teste. Na empresa escolhida ele marca "possui refeitório" e, se ela tiver menos de 40 colaboradores, ajusta para 45 (os valores de antes aparecem na primeira consulta do script). No final mostra uma tabela de diagnóstico.

## Aplicativo (Android, Windows e navegador)

O SICAPDA tem um aplicativo feito em Flutter ([fluxe_app](https://github.com/rianzitos/fluxe_app)) que usa o **mesmo login e os mesmos dados** do painel web. Há três jeitos de usar, todos oferecidos na seção *Baixar* da página `/sicapda`:

| Jeito | Para quem | Onde fica |
|---|---|---|
| **Abrir no navegador** (versão web do app, instalável como PWA) | Qualquer aparelho, inclusive iPhone e Mac. Não instala nada | `public/aplicativo/` → `/aplicativo/` |
| **Android** (`SICAPDA.apk`) | Celulares e tablets Android 7.0 ou superior (ARM e x86_64) | `storage/downloads/` → `/app/baixar/android` |
| **Windows** (`SICAPDA-Setup.exe`) | Windows 10 ou superior | `storage/downloads/` → `/app/baixar/windows` |

- **API do app** — `/api/*` (`app/controllers/ApiController.php`): login com token assinado e as mesmas consultas do painel, análise mensal, pessoas, relatórios e assistente, sempre filtradas pela empresa do usuário logado. Inclui o **cadastro de pessoas e cartões** (`/api/pessoas/*`, abaixo) e, desde o app 1.2, **tudo da tela de Configurações** (abaixo), o **sino** (`/api/notificacoes`) e o **tempo real** (`/api/aovivo`). Exige o `API_SECRET` (mínimo de 32 caracteres) no `config/.env`; para gerar um: `php -r "echo bin2hex(random_bytes(32));"`. Responde **CORS** (`Api::cors()`), então o app web também funciona aberto em outro endereço (por exemplo `flutter run -d chrome`); é seguro liberar qualquer origem porque a API usa token no cabeçalho `Authorization`, nunca cookie.
- **Apresentação do app** — a página `/sicapda` tem as seções *Aplicativo*, *Telas*, *Por que usar o app* e *Baixar* (item **Aplicativo** do menu), com as telas do app, o passo a passo de instalação e perguntas frequentes.
- **Download** — o botão principal entrega o instalador certo para o aparelho de quem acessa (Windows → `SICAPDA-Setup.exe`, Android → `SICAPDA.apk`) e, ao lado, fica sempre o **Abrir no navegador**. Em iPhone, Mac e Linux, que não têm instalador, o navegador é o botão principal. `/app/baixar` faz essa escolha automaticamente; `/app/baixar/windows` e `/app/baixar/android` entregam cada arquivo (com suporte a retomar o download); `/app` é um atalho curto para a seção de download. Enquanto um instalador não for publicado, a página oferece só o que existe e a rota dele responde 404.
- **Versão web (`public/aplicativo/`)** — é o resultado de `flutter build web` (veja "Versão web" no README do `fluxe_app`), servida como arquivos estáticos pelo Apache, na **mesma origem** da API (não precisa configurar CORS nem endereço de servidor: o app usa o próprio site). O `.htaccess` dessa pasta comprime o motor gráfico (7 MB → 2 MB), define `application/wasm` e usa `Cache-Control: no-cache` para uma versão nova aparecer sozinha. No servidor embutido do PHP (`php -S`), `app/routes/web.php` entrega o `index.html` da pasta, como o Apache faz.
- **Publicar ou atualizar** — o GitHub Actions do `fluxe_app` compila tudo e publica a **Release** do GitHub (`SICAPDA.apk`, `SICAPDA-Setup.exe`, `SICAPDA-web.zip` e os `.json`). Copie o APK e o `app.json` (e o instalador do Windows + `app-windows.json`) para `storage/downloads/` e extraia o `SICAPDA-web.zip` em `public/aplicativo/` (mantendo o `.htaccess`). Passo a passo em [`storage/downloads/LEIA-ME.md`](storage/downloads/LEIA-ME.md).

Variáveis do `config/.env`: `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS`, `API_SECRET`, as dos e-mails (`APP_URL`, `MAIL_*`, `CRON_SECRET`) e as do assistente com IA (`IA_API_KEY`, `IA_MODEL`, `IA_BASE_URL`, `ASSISTENTE_IA_LIMITE_HORA`), todas explicadas em [`config/.env.example`](config/.env.example).

## Catraca IoT (ESP32 + RFID)

As catracas são aparelhos independentes: a ESP32 lê o cartão, entra no **Wi-Fi** e chama o SICAPDA por HTTPS (sem cabo ligado ao servidor; o USB só grava o programa). O servidor decide se libera, alterna entrada/saída e grava em `logs_acesso` — a tabela que alimenta o painel, as pessoas presentes, os relatórios e a previsão de demanda, que por isso passam a refletir as passagens reais sem mudar nenhuma tela.

- **API** — `POST /api/iot/acesso` (`{uid}` → `{autorizado, direcao, nome, mensagem}`) e `POST /api/iot/ping`, em `app/controllers/IotController.php`. Autenticam pelo cabeçalho `X-Device-Token` (token da tabela `dispositivos_iot`), não por usuário; as rotas do app (`/api/*`) continuam exigindo o Bearer token de uma pessoa.
- **Dispositivos e tokens** — pela tela **Configurações → Integrações** (só o administrador da empresa): lista os dispositivos com status Online/Offline (pelo último sinal), cria dispositivos e gera tokens novos. O token inteiro aparece uma única vez.
- **Pessoas e cartões** — a aba **Pessoas → Cadastro** (só administrador altera): adicionar pessoa, **vincular cartão** (passe o cartão na catraca e ele aparece sozinho numa lista para escolher, ou digite o UID), ativar/desativar pessoa e cartão, remover cartão e **importar planilha** (CSV; modelo para baixar). Um UID só existe uma vez no sistema todo.
- **Pessoas e cartões pelo aplicativo** — o app (`fluxe_app`) tem a mesma aba **Pessoas → Cadastro**, inclusive a **importação de planilha** (desde a 1.2). Ele usa `/api/pessoas/*` com o Bearer token: `GET /api/pessoas/cadastro` (a lista, para qualquer usuário; traz `podeEditar`), `GET /api/pessoas/leituras`, `GET /api/pessoas/modelo` (o modelo da planilha) e os `POST` `/api/pessoas/criar`, `editar`, `ativo`, `cartao`, `cartao/ativo`, `cartao/remover` e `importar` (`{csv}`, o texto do arquivo; só o perfil `admin`; os outros recebem 403). A importação usa a mesma regra do site (`CadastroPessoas::importar` + `CsvPessoas`). O site e o app **usam o mesmo código de regras**, `app/models/CadastroPessoas.php` (validação, dono do cartão, gravação), cada um com a sua autenticação: o site com sessão e CSRF (`PessoaController`), o app com token (`ApiController`, sem CSRF porque não usa cookie). O perfil é lido do banco a cada chamada, então um administrador rebaixado perde o acesso na hora, mesmo com o token ainda válido. Em *Configurações → Integrações* há o **Simular leitura**, que passa um UID por uma catraca pela mesma regra (registra um acesso real; use só para testar).
- **Firmware e passo a passo** — [`iot/README.md`](iot/README.md) (testar com o circuito do Wokwi pela internet, cadastro de pessoas e cartões, simulação sem aparelho e o que falta para produção).

## Tela de Configurações

Tudo nela é real e fala com o banco (`ConfiguracaoController`, rotas `/configuracoes/*`):

- **Perfil, senha e foto** — dados do usuário logado.
- **Aparência** — tema claro/escuro/sistema, guardado no navegador (`localStorage`), por isso vale só para aquele navegador.
- **Notificações** — liga/desliga, por usuário, os alertas de previsão de demanda, de acessos negados hoje e de dispositivo IoT sem sinal; o número do sino (em todas as telas, no site e no app) e a lista de alertas do painel seguem essas escolhas. Também liga/desliga os e-mails automáticos *Desperdício alto por e-mail* (ligado por padrão) e *Resumo diário por e-mail* (desligado por padrão), veja [E-mails automáticos](#e-mails-automáticos). O catálogo (rótulos e descrições) fica em `Preferencia::CATALOGO_NOTIFICACOES`, o mesmo para o site e o app.
- **Sistema** — período padrão e itens por página dos Relatórios, da conta: valem no site e no aplicativo (`/api/relatorios` usa as mesmas escolhas). O fuso é fixo (Brasília) porque as catracas e os relatórios precisam gravar e ler no mesmo horário.
- **Integrações** — dispositivos IoT (acima).
- **Segurança** — troca de senha, **verificação em duas etapas** (abaixo) e **sessões ativas** reais: lista onde a conta está aberta no site (navegador, IP, último acesso) e "Encerrar" derruba a sessão de verdade na próxima requisição. O aplicativo usa token e não aparece nessa lista, mas também mostra e encerra as sessões do site.

### Verificação em duas etapas

Além da senha, o login **no site e no aplicativo** pede um código de 6 dígitos. Cada pessoa liga para a própria conta em **Configurações → Segurança** (no site ou no app, com as mesmas regras):

| Método | Como funciona |
|---|---|
| **Aplicativo autenticador** (recomendado) | Google Authenticator, Microsoft Authenticator, Authy ou qualquer app TOTP (RFC 6238). A tela mostra o **QR Code** e a chave para digitar; o código muda a cada 30 s e funciona sem internet no celular |
| **Código por e-mail** | Um código novo a cada login, vale 10 minutos, com "Reenviar código" (1 por minuto, até 5). Só aparece se o envio de e-mails estiver configurado |

- **Ativar** — escolher o método → escanear o QR Code (ou digitar a chave) / receber o código por e-mail → digitar o código **e a senha atual**. Só depois de conferir um código o login passa a pedir a segunda etapa, então ninguém fica trancado para fora por uma configuração pela metade.
- **Códigos de recuperação** — ao ativar aparecem **10 códigos** (`ABCDE-FGHIJ`, uma única vez, com Copiar e Baixar `.txt`). Cada um entra uma vez no lugar do código se a pessoa perder o celular ou o e-mail. "Gerar novos códigos" e "Desativar" pedem a senha atual.
- **Login no site** — senha certa → `/login/verificacao` (o código, com envio automático ao completar os 6 dígitos, "Reenviar código" e "Use um código de recuperação"). A sessão só abre depois do código; até lá o login pela metade fica em `$_SESSION['dois_fatores']`, que não dá acesso a nada.
- **Login no app** — `POST /api/login` com `duas_etapas: true` devolve `{duas_etapas, desafio, metodo, destino}` em vez do token; `POST /api/login/verificar {desafio, codigo}` devolve o token. Um app antigo (sem `duas_etapas`) recebe 403 com "Atualize o aplicativo", em vez de um erro sem explicação.
- **Cadastro da empresa** — "Deseja habilitar a verificação em duas etapas?" deixa o método escolhido **pendente** e o primeiro login leva direto a Segurança para concluir (com "Agora não"). A opção SMS saiu (não há provedor de SMS).
- **Segurança** — 5 tentativas por código (depois, recomeça pelo e-mail e senha); 10 erros em 15 minutos bloqueiam novos logins da conta por 15 minutos; o mesmo código do aplicativo não entra duas vezes; o segredo do aplicativo fica **cifrado** no banco (AES-256-GCM, chave derivada do `API_SECRET`); do código por e-mail, do identificador do login e dos códigos de recuperação só ficam hashes. Ativar, desativar, gerar códigos e usar um código de recuperação mandam um **aviso por e-mail**.
- **Código** — regras em `app/models/DoisFatores.php` (usado por `AcessoController`, `ConfiguracaoController` e `ApiController`); TOTP em `app/helpers/Totp.php`; o QR Code é gerado no próprio servidor, sem biblioteca, por `app/helpers/QrCode.php` (o site recebe um SVG e o app recebe as linhas para desenhar).
- **Banco** — rode `config/migrations/008_dois_fatores.sql` (também no fim de `config/database.sql`; seguro rodar de novo). Enquanto não rodar, nada muda: o login pede só a senha e a tela avisa que a verificação não está disponível. Contas que marcaram "Sim" no cadastro antes desta versão ficam como pendentes (nada foi configurado).
- **Perdeu o celular e os códigos?** Não há como entrar sozinho. No phpMyAdmin: `UPDATE usuarios SET dois_fatores_habilitado = 0, dois_fatores_metodo = NULL, dois_fatores_segredo = NULL, dois_fatores_ativado_em = NULL WHERE email = '...';` e a pessoa ativa de novo.
- **Teste** — `python3 tests/dois_fatores_http.py` (com `MAIL_DRIVER=log` e o servidor rodando; leva ~1 min porque espera o código do aplicativo mudar).

**A mesma tela no aplicativo (1.2).** Configurações do app tem as mesmas abas e as **mesmas regras**: elas ficam em models que o site (`ConfiguracaoController`, sessão + CSRF) e a API (`ApiController`, Bearer token) chamam — `Conta` (perfil, senha e foto; a foto do app chega em base64 e passa pela mesma checagem de conteúdo), `Integracoes` (criar dispositivo, novo token, simular leitura, testar pesagem e o resumo da aba) e `Preferencia`. Um erro de regra vira `CadastroException` com a mensagem e o código HTTP, que cada lado responde no seu formato. Rotas do app:

| Método | Rota | O que faz |
|---|---|---|
| `POST` | `/api/perfil` · `/api/perfil/senha` · `/api/perfil/foto` | Perfil (`{nome, email, cargo, senha_atual?}`), senha e foto (`{imagem}` em base64) |
| `GET` / `POST` | `/api/preferencias` · `/api/preferencias/notificacao` · `/api/preferencias/sistema` | Notificações e Sistema |
| `GET` / `POST` | `/api/sessoes` · `/api/sessoes/encerrar` | Sessões do site (`{id}` ou `{todas: true}`) |
| `GET` / `POST` | `/api/duas-etapas` · `/api/duas-etapas/iniciar` · `ativar` · `desativar` · `codigos` · `dispensar` | Verificação em duas etapas (desde o app 1.3; veja acima) |
| `POST` | `/api/login/verificar` · `/api/login/reenviar` | Segunda etapa do login (públicas, sem token) |
| `GET` | `/api/dispositivos` | Dispositivos (token mascarado, online/offline), tipos, refeições e desperdício de hoje (qualquer usuário; `podeEditar`) |
| `POST` | `/api/dispositivos/criar` · `token` · `simular` · `pesagem` | Só o administrador (403 para os outros) |
| `GET` | `/api/notificacoes` · `/api/aovivo?ultimo=ID` | Sino (com o `link` de cada alerta) e tempo real |

O `/api/painel` também passou a devolver os alertas das catracas (conforme as preferências da conta), igual ao painel do site. Teste de integração: `python3 tests/api_app_http.py` (precisa do servidor rodando e do banco migrado; cria e apaga duas empresas temporárias).

**Banco:** preferências e sessões usam duas tabelas novas (`preferencias_usuario` e `sessoes_usuario`, "Migration 004" no fim de `config/database.sql`), e o vínculo de cartões usa `cartoes_nao_cadastrados` ("Migration 005"). Em um banco que já existe, rode só esses blocos (é seguro rodar de novo). Enquanto eles não forem rodados, o sistema continua funcionando: preferências padrão, sem controle de sessões e sem a lista de "cartões lidos".

## E-mails automáticos

O próprio sistema envia e-mails, sem serviço pago nem biblioteca externa: `app/helpers/Email.php` + `Smtp.php` (SMTP com TLS, funciona com Gmail, o e-mail do cPanel ou qualquer provedor), com o visual da marca em `EmailModelo.php` (HTML + texto puro). O conteúdo de cada e-mail fica em `app/models/EmailsAutomaticos.php`.

| E-mail | Quando sai | Para quem |
|---|---|---|
| **Nova mensagem pelo site** | Formulário *Contato* das páginas `/` e `/sicapda` (`POST /contato`) | Equipe (`MAIL_CONTATO`); "Responder" vai direto para quem escreveu |
| **Recebemos a sua mensagem** | Junto com o de cima | Quem preencheu o formulário |
| **Bem-vindo ao SICAPDA** | Cadastro de uma empresa (`/cadastro`) | Administrador (e o e-mail institucional, se for outro) |
| **Redefinir a senha** | *Esqueceu a senha?* no login do site (`/senha/esqueci`) ou do app (`POST /api/senha/esqueci`) | A própria pessoa (link de uso único, vale 60 min) |
| **A sua senha foi alterada** | Qualquer troca de senha (Configurações no site/app ou pelo link) | A própria pessoa (aviso de segurança) |
| **Código de acesso** (`123456 é o seu código...`) | Login de quem usa a verificação em duas etapas por e-mail (e ao ativar esse método) | A própria pessoa (vale 10 min) |
| **Verificação em duas etapas** ativada, desativada, novos códigos ou código de recuperação usado | Cada uma dessas mudanças, no site ou no app | A própria pessoa (aviso de segurança) |
| **Desperdício alto** | A balança envia uma pesagem e o desperdício do dia passa da meta (8% da produção) ou, sem produção informada, fica 30% acima da média diária dos últimos 30 dias. A tarefa agendada confere de novo ontem e hoje | Usuários da empresa com *Desperdício alto por e-mail* ligado (uma vez por empresa e por dia) |
| **Resumo diário** | Às 8h (tarefa agendada): acessos, negados e refeitório de ontem, previsão de hoje, dispositivos sem sinal e alertas | Quem ligou *Resumo diário por e-mail* |

- **Configurar** — preencha `APP_URL` e `MAIL_*` no `config/.env` (modelo comentado em [`config/.env.example`](config/.env.example)). No Gmail use uma *senha de app*, nunca a senha normal. Para testar sem enviar nada, `MAIL_DRIVER=log` grava cada e-mail em `storage/emails/*.eml`.
- **Banco** — rode `config/migrations/007_emails.sql` (também no fim de `config/database.sql`): tabelas `contatos` (as mensagens ficam guardadas, nada se perde se o e-mail falhar), `senha_redefinicoes` (só o SHA-256 do token) e `emails_enviados` (impede o mesmo alerta de chegar duas vezes).
- **Tarefa agendada** — de hora em hora, no cPanel → *Cron Jobs*: `/usr/local/bin/php /home/USUARIO/SystemFluxe/bin/emails.php` (troque pelo caminho do projeto). Ela reenvia contatos que falharam, confere o desperdício e manda o resumo diário. Se a hospedagem só permitir chamar uma URL: defina `CRON_SECRET` e agende `https://SEU-SITE/tarefas/emails?chave=CRON_SECRET`.
- **Sem atrasar ninguém** — os envios acontecem depois da resposta (`Email::depoisDaResposta`), então o login, o formulário e a ESP32 da balança não esperam o SMTP. Se o servidor de e-mail cair, o sistema segue funcionando e o erro vai para o `error_log`.
- **Segurança** — o formulário de contato tem campo isca contra robôs, só aceita envios do próprio site e limita 3 mensagens a cada 10 min por IP. A recuperação de senha responde igual exista ou não o e-mail, limita pedidos por conta e por IP, invalida os links anteriores e, ao trocar a senha, encerra as sessões abertas no site.
- **Teste** — `python3 tests/emails_http.py` (com `MAIL_DRIVER=log` e `CRON_SECRET` no `.env` e o servidor rodando) cobre contato, boas-vindas, recuperação de senha (site e app), aviso de senha, alerta de desperdício pela balança e o resumo diário.

## Vídeo "Ver como funciona"

O botão **Ver como funciona**, no início da página `/sicapda`, abre um modal com um vídeo narrado de 2 minutos que apresenta a Fluxe e o SICAPDA: o problema (quanta comida preparar), o controle de acesso pela catraca, a previsão de demanda, a balança e o alerta de desperdício, o assistente com IA, os relatórios e a verificação em duas etapas, o aplicativo e a equipe. Ele toca com som ao abrir, tem legendas em português (desligadas por padrão; ficam nos controles do vídeo) e, ao lado, capítulos clicáveis para pular para cada parte.

- **Arquivos** — `public/video/sicapda-como-funciona.mp4` (H.264 + áudio AAC, 1920×1080, 30 fps, ~21 MB, com o índice no início do arquivo para começar a tocar antes de baixar tudo), `public/video/sicapda-como-funciona.jpg` (pôster: aparece até o vídeo carregar e para quem usa "reduzir animações", que não toca sozinho) e `public/video/sicapda-como-funciona.vtt` (legendas da narração, em WebVTT). O vídeo só é baixado quando a pessoa abre o modal (ou passa o mouse no botão).
- **Como foi feito** — telas reais do sistema rodando com dados de demonstração, animadas quadro a quadro; narração com voz gerada no ElevenLabs; trilha e efeitos sonoros sintetizados para o vídeo, sem músicas de terceiros. **Atenção à licença da voz:** ela foi gerada no plano gratuito do ElevenLabs, que pede atribuição (o crédito "Narração gerada com ElevenLabs" aparece no fim do vídeo e na descrição do modal) e não permite uso comercial. Antes de usar o vídeo comercialmente (anúncio, venda do sistema etc.), gere a narração de novo num plano pago do ElevenLabs.
- **Código** — o modal (`<dialog id="modalVideo">`) fica no fim de `app/views/indexSys.html`; estilos em `public/css/videoSys.css`; comportamento em `public/js/videoSys.js` (abrir e fechar, ESC, clique no fundo, foco, capítulos, aviso se o vídeo não carregar). É um `<dialog>` nativo, então o navegador cuida de prender o foco e de bloquear a página de fundo.
- **Trocar o vídeo** — substitua os arquivos mantendo os nomes (a página usa a data de modificação deles para renovar o cache). Se o novo vídeo tiver outra duração ou outras partes, ajuste os botões de capítulo (`data-tempo`, em segundos), o texto "2 minutos" e a descrição no `<dialog>`, e refaça as legendas (`.vtt`) ou apague o `<track>`. Para exportar: `ffmpeg -i entrada.mov -c:v libx264 -crf 24 -pix_fmt yuv420p -c:a aac -b:a 128k -movflags +faststart sicapda-como-funciona.mp4` (para um vídeo sem som, troque `-c:a aac -b:a 128k` por `-an`; a página funciona nos dois casos).
- **Servidor** — Apache e Nginx entregam o MP4 com suporte a `Range`, que é o que permite pular na barra de progresso (e é exigido pelo Safari). O servidor embutido do PHP (`php -S`) não tem esse suporte, então `app/helpers/Midia.php` cobre isso só no desenvolvimento (bloco `cli-server` de `app/routes/web.php`); em produção ele nunca é chamado. As legendas precisam do tipo `text/vtt`, garantido no `public/.htaccess` para Apache antigos que não conhecem a extensão.

## Aparecer no Google (SEO)

As páginas públicas já estão preparadas para busca: `/` (Fluxe) e `/sicapda` (SICAPDA) têm título e descrição pensados para as buscas "Fluxe" e "SICAPDA", endereço canônico, prévia para redes sociais (`public/img/og-*.jpg`) e dados estruturados (empresa, site, sistema e perguntas frequentes). Também existem `public/robots.txt`, `public/sitemap.xml`, os ícones (`favicon.ico`, `apple-touch-icon.png`...) e redirecionamento de `www.` e `http://` para `https://fluxeteam.com.br` nos `.htaccess`.

Para o Google descobrir o site mais rápido (é de graça e só precisa ser feito uma vez):

1. Entre em <https://search.google.com/search-console> e adicione a propriedade do tipo **Domínio** com `fluxeteam.com.br`. A verificação é por um registro TXT no DNS (no cPanel: *Zone Editor*).
2. Em **Sitemaps**, envie `sitemap.xml`.
3. Em **Inspeção de URL**, cole `https://fluxeteam.com.br/` e `https://fluxeteam.com.br/sicapda` e clique em **Solicitar indexação**.

A indexação leva de alguns dias a algumas semanas. Ajuda bastante ter links apontando para o site: coloque `https://fluxeteam.com.br` na bio do Instagram, no LinkedIn, no GitHub e crie um Perfil da Empresa no Google (<https://business.google.com>). Ao mudar o conteúdo das páginas, atualize a data `<lastmod>` do `sitemap.xml`; se as perguntas frequentes da `/sicapda` mudarem, atualize também o bloco `application/ld+json` do topo da página.

## Tecnologias utilizadas

- **Back-end:** PHP (arquitetura MVC própria, sem framework), com controllers, models e middlewares de autenticação/autorização.
- **Front-end:** HTML, CSS e JavaScript.
- **Inteligência Artificial:** Python (módulo `ia/` para treino, avaliação e previsão de demanda alimentar).
- **Banco de dados:** MySQL/MariaDB via PDO.

## Equipe

| Nome            | Função                                      |
|-----------------|---------------------------------------------|
| Davi Gonçalves  | Project Owner (PO) / Full-Stack Developer  |
| Rian Rafael     | Scrum Master / Full-Stack Developer          |
| Rhyan Gabriel   | Front-End                                   |
| Beatriz Moreira | Documentação                                |
| Julia Ferreira  | Banco de Dados                              |

---

© 2026 Fluxe Soluções Inteligentes — Mococa, SP, Brasil

## Balança IoT de desperdício

Em **Configurações → Integrações**, cadastre uma **Balança de desperdício**, copie seu token e configure a ESP32 + HX711 com a célula de carga de 10 kg. A tela mostra os totais de hoje por refeição e permite testar uma pesagem. Os envios alimentam os dados de desperdício usados pelo sistema, preservando a produção e a previsão existentes. Para atualizar o site já instalado, execute primeiro `config/migrations/006_balanca.sql`. Veja o [passo a passo da balança e do Wokwi](iot/esp32_balanca/README.md).
