# Verly 💜

**O teu guardião financeiro inteligente.**

A Verly é uma aplicação de gestão financeira pessoal que reúne informação de faturas, contas bancárias e compras num único espaço. Combina ferramentas de análise financeira com inteligência artificial para ajudar a compreender hábitos de consumo, identificar despesas recorrentes, avaliar compras e acompanhar o património.

O projeto está desenvolvido com **React Native e Expo** no mobile e **Flask** no backend, com uma arquitetura preparada para integrar serviços externos, processamento assíncrono e pesquisa semântica.

> **Estado do projeto:** projeto público em desenvolvimento. Algumas funcionalidades dependem de credenciais e serviços externos e podem não estar disponíveis numa instalação local sem configuração adicional.

---

## Índice

- [Funcionalidades](#funcionalidades)
- [Arquitetura e tecnologias](#arquitetura-e-tecnologias)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Começar](#começar)
  - [Backend](#1-backend)
  - [Aplicação mobile](#2-aplicação-mobile)
- [Configuração](#configuração)
- [API](#api)
- [Deploy](#deploy)
- [Segurança e dados](#segurança-e-dados)
- [Contribuir](#contribuir)
- [Licença](#licença)

---

## Funcionalidades

### Dashboard e cockpit financeiro

- Resumo dos gastos mensais e evolução face ao orçamento.
- Indicadores de faturas, alertas e variação mensal.
- Gráficos por categoria, período e origem dos dados.
- Cockpit inteligente com qualidade dos dados, score financeiro e ações recomendadas.
- Acesso rápido à importação de faturas.

### Faturas e garantias

- Importação através da câmara, galeria, PDF, imagem ou texto.
- Extração de comerciante, valor, data e categoria com OCR e IA.
- Identificação de informação relacionada com garantias e prazos de devolução.
- Armazenamento na base de dados e, quando configurado, no Cloudflare R2.
- Indexação semântica para utilização no Ask Verly.

### Score de Compra

Ajuda a analisar uma compra antes de a realizar, considerando o produto, preço, categoria e frequência de utilização.

- Score com fatores explicáveis.
- Análise do preço face ao mercado, quando a integração de IA está configurada.
- Pesquisa de lojas próximas através do Google Places, com alternativa baseada em OpenStreetMap/Overpass.
- Comparação de preços externos através da SerpApi, quando configurada.
- Visualização de lojas e comparação de preços num mapa.

### Importação de dados e Open Banking

- Ligação a instituições bancárias através do provider Open Banking configurado.
- Processo de consentimento, sincronização de movimentos e consulta de contas ligadas.
- Importação de recibos e confirmações de compra através do Gmail OAuth.
- Utilização dos dados importados no dashboard, subscrições, estatísticas e Ask Verly.

### Subscrições

- Deteção de pagamentos recorrentes a partir de faturas, Gmail e movimentos bancários.
- Resumos de custos mensais e anuais.
- Identificação de subscrições que merecem ser revistas.

### Ask Verly

Assistente financeiro com contexto dos dados disponíveis na aplicação, incluindo faturas, metas, memória semântica, histórico recente e personalidade selecionada.

Além de responder a perguntas, pode sugerir ações dentro da app, como consultar faturas, analisar uma compra, abrir subscrições ou iniciar a criação de metas e itens de património, com confirmação quando aplicável.

### Dividir despesas

- Criação de grupos e gestão de membros.
- Registo de despesas partilhadas, pagadores e participantes.
- Divisão automática de valores.
- Saldos por pessoa e sugestões de acertos.

### Património, metas e estatísticas

- Registo de ativos e dívidas para acompanhar o património líquido (*Net Worth*).
- Organização dos itens por categoria e visualização da respetiva distribuição.
- Metas financeiras e limites por categoria.
- Estatísticas de despesas e evolução mensal.
- Histórico filtrado de compras e faturas.

---

## Arquitetura e tecnologias

### Aplicação mobile

| Área | Tecnologia |
|---|---|
| Framework | React Native 0.81 + Expo 54 |
| Linguagem | JavaScript |
| Navegação | React Navigation 6 |
| Interface | React Native + Expo Linear Gradient |
| Animações | Reanimated 4 + Moti |
| Ícones | Lucide React Native |
| Gráficos e SVG | react-native-svg |
| Mapas | react-native-maps |
| Armazenamento local | AsyncStorage + SecureStore fallback |
| Subscrições | RevenueCat |
| Notificações push | Firebase Cloud Messaging |
| Câmara e ficheiros | expo-image-picker + expo-document-picker |

### Backend e dados

| Área | Tecnologia |
|---|---|
| API | Python + Flask |
| Autenticação mobile | Flask-JWT-Extended |
| ORM | SQLAlchemy |
| Migrações | Flask-Migrate / Alembic |
| Base de dados | PostgreSQL em produção; SQLite em desenvolvimento |
| Cache e filas | Redis |
| Processamento assíncrono | Celery |
| IA | Groq / Llama 3.3 70B |
| RAG | LlamaIndex + Qdrant |
| Embeddings | Hugging Face / sentence-transformers |
| Armazenamento de ficheiros | Cloudflare R2 |
| Email | Resend |
| Autenticação externa | Google OAuth |
| Open Banking | Enable Banking |
| Pesquisa de preços | SerpApi / Google Shopping |
| Deploy | Railway |

### Visão geral

```text
Aplicação React Native / Expo
              |
              v
        API Flask / JWT
              |
   +----------+-----------+
   |          |           |
   v          v           v
PostgreSQL  Redis      Serviços externos
   |          |        - Google / Gmail OAuth
   |          v        - Open Banking
   |        Celery     - Groq / Llama
   |          |        - SerpApi / Places
   |          v        - Cloudflare R2
   |      Processamento
   |      OCR / IA / email
   |
   +------> Qdrant <----- LlamaIndex
          pesquisa semântica
```

---

## Estrutura do repositório

```text
Verly-app/
├── app/
│   ├── api/                 # Endpoints da API mobile
│   ├── tasks/               # Tarefas assíncronas Celery
│   ├── models.py            # Modelos principais
│   ├── models_social.py     # Modelos de despesas partilhadas
│   ├── financial_intelligence.py
│   ├── financial_records.py
│   ├── open_banking_service.py
│   ├── scoring.py
│   └── subscriptions.py
├── migrations/              # Migrações da base de dados
├── templates/               # Templates Flask/Jinja
├── static/                  # Recursos estáticos
├── verly-mobile/
│   ├── src/
│   │   ├── components/
│   │   ├── constants/
│   │   ├── context/
│   │   ├── navigation/
│   │   ├── screens/
│   │   ├── services/
│   │   └── utils/
│   ├── package.json
│   └── app.json
├── config.py
├── run.py
├── Procfile
├── requirements.txt
└── README.md
```

A estrutura apresentada destaca os principais componentes do projeto; alguns módulos e ficheiros auxiliares foram omitidos.

---

## Começar

### Requisitos

- Python e pip.
- Node.js e npm.
- Redis, para utilizar as tarefas assíncronas.
- Qdrant, para funcionalidades de pesquisa semântica.
- Credenciais dos serviços externos que pretendas testar.

### 1. Backend

Clona o repositório e entra na pasta do projeto:

```bash
git clone https://github.com/Afonsosequeira04/Verly-app.git
cd Verly-app
```

Cria e ativa um ambiente virtual.

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell:**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Instala as dependências:

```bash
python -m pip install -r requirements.txt
```

Cria o ficheiro `.env` a partir do exemplo incluído no repositório:

```bash
cp .env.example .env
```

No Windows PowerShell, podes também copiar o ficheiro através de:

```powershell
Copy-Item .env.example .env
```

Preenche apenas as variáveis necessárias para os serviços que pretendes utilizar. Não coloques credenciais reais no repositório.

Aplica as migrações e inicia o backend:

```bash
flask db upgrade
python run.py
```

Para executar o worker Celery, abre outro terminal, ativa o mesmo ambiente virtual e executa:

```bash
celery -A run.celery worker --loglevel=info -Q default,ocr,ai,emails -c 2
```

### 2. Aplicação mobile

Noutro terminal:

```bash
cd verly-mobile
npm install
```

Define o endereço da API de acordo com o ambiente que estás a utilizar.

**Android Emulator com backend local:**

```powershell
$env:EXPO_PUBLIC_API_URL="http://10.0.2.2:5000/api/v1"
npx expo run:android
```

**Dispositivo físico:** substitui `IP_DO_TEU_PC` pelo endereço IP local do computador:

```powershell
$env:EXPO_PUBLIC_API_URL="http://IP_DO_TEU_PC:5000/api/v1"
npx expo run:android
```

**Backend de produção:**

A configuração atual da aplicação utiliza, por omissão, o endpoint de produção definido no projeto. Para testar outro ambiente, define `EXPO_PUBLIC_API_URL` antes de iniciar a aplicação.

Para iniciar a versão web de desenvolvimento:

```bash
npx expo start --web
```

---

## Configuração

As integrações são opcionais. A aplicação pode funcionar sem algumas delas, mas as funcionalidades correspondentes ficam limitadas ou indisponíveis.

### Variáveis principais

| Variável | Finalidade |
|---|---|
| `APP_URL` | URL base da aplicação |
| `FLASK_ENV` | Ambiente Flask |
| `SECRET_KEY` | Chave de assinatura da aplicação |
| `JWT_SECRET_KEY` | Chave de assinatura dos tokens JWT |
| `DATABASE_URL` | Ligação à base de dados |
| `REDIS_URL` | Ligação ao Redis |

### IA e pesquisa semântica

| Variável | Finalidade |
|---|---|
| `GROQ_API_KEY` | Acesso ao serviço de IA Groq |
| `QDRANT_URL` | URL do Qdrant |
| `QDRANT_API_KEY` | Chave de acesso ao Qdrant, quando necessária |
| `QDRANT_COLLECTION` | Coleção utilizada para os documentos da Verly |

### Google, Gmail e Score de Compra

| Variável | Finalidade |
|---|---|
| `GOOGLE_CLIENT_ID` | OAuth Google |
| `GOOGLE_CLIENT_SECRET` | Segredo OAuth Google |
| `GOOGLE_PLACES_API_KEY` | Pesquisa de lojas próximas |
| `SERPAPI_KEY` | Pesquisa e comparação de preços |

### Open Banking

| Variável | Finalidade |
|---|---|
| `OPEN_BANKING_PROVIDER` | Provider Open Banking utilizado |
| `OPEN_BANKING_DEFAULT_COUNTRY` | País por omissão, por exemplo `PT` |
| `OPEN_BANKING_REDIRECT_URL` | URL de callback do provider |
| `OPEN_BANKING_APP_RETURN_URL` | URL de retorno para a aplicação mobile |
| `ENABLE_BANKING_APP_ID` | Identificador da aplicação no Enable Banking |
| `ENABLE_BANKING_PRIVATE_KEY` | Chave privada, quando configurada por variável |
| `ENABLE_BANKING_PRIVATE_KEY_FILE` | Caminho para o ficheiro da chave, quando aplicável |

### Armazenamento, email e monetização

| Variável | Finalidade |
|---|---|
| `R2_ENDPOINT_URL` | Endpoint Cloudflare R2 |
| `R2_ACCESS_KEY_ID` | Identificador de acesso R2 |
| `R2_SECRET_ACCESS_KEY` | Segredo de acesso R2 |
| `R2_BUCKET_NAME` | Bucket utilizado para ficheiros |
| `RESEND_API_KEY` | Envio de emails através do Resend |
| `EMAIL_FROM` | Remetente dos emails |
| `REVENUECAT_SECRET_KEY` | Integração RevenueCat no backend |

Consulta o `.env.example` para a lista de variáveis disponibilizadas pelo projeto. Nunca incluas os respetivos valores secretos em commits, issues ou documentação pública.

---

## API

A API mobile utiliza o prefixo:

```text
/api/v1
```

Principais grupos de endpoints:

| Endpoint | Responsabilidade |
|---|---|
| `/auth` | Registo, login, refresh, logout e perfil |
| `/dashboard` | Resumo financeiro e cockpit |
| `/faturas` | Listagem, detalhe, upload e remoção de faturas |
| `/chat` | Ask Verly e histórico de conversa |
| `/scoring` | Score de compra, lojas e preços |
| `/gmail` | OAuth, estado, sincronização e desligar Gmail |
| `/open-banking` | Ligação bancária, instituições, contas e movimentos |
| `/subscricoes` | Gestão e deteção de subscrições |
| `/grupos` | Grupos, despesas partilhadas e acertos |
| `/networth` | Património líquido e respetivos itens |
| `/metas` | Metas financeiras |
| `/estatisticas` | Gráficos e histórico agregado |
| `/exportar` | Exportações e relatórios |

---

## Deploy

O ambiente de produção está organizado em serviços Railway:

- **Web/API:** Flask servido por Gunicorn.
- **Worker:** Celery para tarefas assíncronas.
- **Dados:** PostgreSQL, Redis e Qdrant.

O processo web utiliza o `Procfile` do repositório. As migrações devem ser aplicadas sempre que forem introduzidas alterações ao schema da base de dados:

```bash
flask db upgrade
```

As variáveis de ambiente de produção devem ser configuradas diretamente no serviço de hosting ou num gestor de segredos. Não devem ser guardadas no código-fonte.

---

## Segurança e dados

A Verly trabalha com informação financeira e dados potencialmente sensíveis. Por isso:

- Nunca faças commit de ficheiros `.env`, chaves privadas, tokens, credenciais OAuth ou ficheiros de service account.
- Não incluas bases de dados locais, faturas, documentos, uploads ou dados de utilizadores no repositório.
- Utiliza dados fictícios ou anonimizados em desenvolvimento e em exemplos públicos.
- Guarda credenciais em variáveis de ambiente ou num gestor de segredos.
- Se uma credencial for exposta, revoga-a/roda-a no respetivo provider; apagar o ficheiro num commit posterior não é suficiente.

A configuração local e os testes devem utilizar contas e dados de demonstração. Não ligues contas bancárias reais nem carregues documentos pessoais num ambiente de desenvolvimento que não tenha sido devidamente protegido.

---

## Contribuir

Sugestões, identificação
