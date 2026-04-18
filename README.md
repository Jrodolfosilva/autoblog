# WordPress Blog Automation

Sistema de automação de publicação de posts em WordPress com geração de conteúdo e imagens via IA, construído com NestJS, RabbitMQ e workers assíncronos.

---

## Visão Geral

O sistema permite que usuários cadastrem seus sites e recebam automaticamente **1000 ideias de posts** geradas por IA com título, pilar e categoria. Todo dia, um scheduler enfileira posts respeitando o limite diário de cada plano. Um pipeline de workers assíncronos cuida de gerar o texto, gerar a imagem e publicar no WordPress — tudo de forma independente e resiliente a falhas.

```
Usuário cadastra site
        ↓
IA gera 1000 ideias de post (titulo, pilar, categoria)
        ↓
Scheduler (meia-noite) enfileira X posts por usuário
        ↓
Text worker → Image worker → WP worker
        ↓
Post publicado no WordPress
```

---

## Arquitetura

```
apps/
├── api/              → NestJS principal (usuários, planos, idea_posts)
├── scheduler/        → cron meia-noite, enfileira posts rascunho
├── text-worker/      → consome post.generate, gera artigo com IA
├── image-worker/     → consome post.image, gera imagem com IA
└── wp-worker/        → consome post.wp, publica no WordPress

libs/
├── database/         → entidades TypeORM compartilhadas
└── rabbitmq/         → helpers de conexão e publish
```

---

## Banco de Dados

### `users`
| campo | tipo | descrição |
|---|---|---|
| id | int PK | identificador |
| nome | varchar | nome do usuário |
| email | varchar unique | email de login |
| senha | varchar | hash bcrypt |
| status | enum | ativo, inativo, bloqueado |
| role_id | int FK | referência para roles |
| plan_id | int FK | referência para plans |
| created_at | timestamp | data de cadastro |

### `roles`
| campo | tipo | descrição |
|---|---|---|
| id | int PK | identificador |
| nome | varchar | admin, user |

### `plans`
| campo | tipo | descrição |
|---|---|---|
| id | int PK | identificador |
| nome | varchar | free, pro, enterprise |
| limite_diario | int | máximo de posts por dia |

### `sites`
| campo | tipo | descrição |
|---|---|---|
| id | int PK | identificador |
| user_id | int FK | dono do site |
| url | varchar | URL do WordPress |
| nicho | varchar | tema principal do site |
| tom | varchar | didático, formal, descontraído |
| idioma | varchar | pt-BR, en-US |
| wp_token | varchar | token API do WordPress |

### `idea_posts`
| campo | tipo | descrição |
|---|---|---|
| id | int PK | identificador |
| user_id | int FK | dono da ideia |
| site_id | int FK | site de destino |
| titulo | varchar | título gerado pela IA |
| pilar | varchar | pilar de conteúdo |
| categoria | varchar | categoria do WordPress |
| texto | text | artigo gerado (preenchido pelo text worker) |
| img_url | varchar | URL da imagem (preenchida pelo image worker) |
| wp_post_id | int | ID do post no WordPress após publicação |
| status | enum | rascunho, em_fila, texto_gerado, imagem_gerada, publicado, erro |
| created_at | timestamp | data de criação |

### `usage_daily`
| campo | tipo | descrição |
|---|---|---|
| id | int PK | identificador |
| user_id | int FK | usuário |
| data | date | dia de referência |
| posts_usados | int | contador de posts publicados no dia |

---

## Filas RabbitMQ

### `post.generate`
Publicada pelo **Scheduler**. Dispara o início do pipeline para um post.

```json
{
  "idea_post_id": 123,
  "titulo": "Como usar React em 2025",
  "pilar": "tecnologia",
  "categoria": "frontend",
  "site": {
    "nicho": "programação",
    "tom": "didático",
    "idioma": "pt-BR"
  }
}
```

### `post.image`
Publicada pelo **Text worker** após gerar o artigo com sucesso.

```json
{
  "idea_post_id": 123,
  "titulo": "Como usar React em 2025",
  "texto": "Artigo completo gerado pela IA...",
  "prompt_imagem": "Ilustração técnica de componentes React em tela de computador",
  "estilo": "flat design, cores azul e branco"
}
```

### `post.wp`
Publicada pelo **Image worker** após gerar a imagem com sucesso.

```json
{
  "idea_post_id": 123,
  "titulo": "Como usar React em 2025",
  "texto": "Artigo completo gerado pela IA...",
  "img_url": "https://cdn.exemplo.com/imagens/react-2025.png",
  "slug": "como-usar-react-em-2025",
  "meta_description": "Aprenda React do zero em 2025 com exemplos práticos",
  "categoria": "frontend",
  "site": {
    "url": "https://meusite.com.br",
    "wp_token": "Bearer ..."
  }
}
```

### `post.failed`
Publicada por qualquer worker após esgotar as tentativas de retry (3x com backoff).

```json
{
  "idea_post_id": 123,
  "stage": "text_generation",
  "erro": "timeout na API da IA após 3 tentativas",
  "tentativas": 3,
  "payload_original": { "..." : "..." },
  "falhou_em": "2025-01-15T03:42:00Z"
}
```

> **`stage`** pode ser: `text_generation`, `image_generation`, `wp_publish`

---

## Workers

### Scheduler
**Trigger:** cron todo dia à meia-noite (`0 0 * * *`)

**O que faz:**
1. Busca todos os usuários ativos com plano ativo
2. Para cada usuário, verifica o limite diário do plano
3. Busca até `limite_diario` posts com `status = 'rascunho'`
4. Dentro de uma transação: atualiza `status = 'em_fila'` no banco
5. Publica cada post na fila `post.generate`
6. Distribui os horários ao longo do dia (08h–18h)

**Garante idempotência:** o `UPDATE` filtra por `status = 'rascunho'`, então uma execução dupla não reenfileira o mesmo post.

---

### Text worker
**Consome:** `post.generate`

**Recebe:** `{ idea_post_id, titulo, pilar, categoria, site }`

**O que faz:**
1. Verifica se `idea_post_id` já tem `status = 'texto_gerado'` (idempotência)
2. Monta o prompt com título + pilar + nicho + tom + idioma do site
3. Chama a API da IA para gerar o artigo completo
4. Salva o texto na coluna `texto` da tabela `idea_posts`
5. Atualiza `status = 'texto_gerado'`
6. Monta o prompt da imagem baseado no título e conteúdo
7. Publica em `post.image` com texto + prompt da imagem

**Em caso de erro:** retry 3x com backoff (30s → 2min → 5min). Após esgotar, publica em `post.failed` com `stage: 'text_generation'`.

**Retorna para a fila:** `post.image`

---

### Image worker
**Consome:** `post.image`

**Recebe:** `{ idea_post_id, titulo, texto, prompt_imagem, estilo }`

**O que faz:**
1. Verifica se `idea_post_id` já tem `status = 'imagem_gerada'` (idempotência)
2. Chama a API de geração de imagem (DALL-E, Stable Diffusion, etc.)
3. Faz upload da imagem para o storage (S3, Cloudflare R2, etc.)
4. Salva a URL na coluna `img_url` da tabela `idea_posts`
5. Atualiza `status = 'imagem_gerada'`
6. Publica em `post.wp` com todos os dados necessários para publicação

**Em caso de erro:** retry 3x com backoff (1min → 5min → 10min — imagens demoram mais). Após esgotar, publica em `post.failed` com `stage: 'image_generation'`.

**Retorna para a fila:** `post.wp`

---

### WP worker
**Consome:** `post.wp`

**Recebe:** `{ idea_post_id, titulo, texto, img_url, slug, meta_description, categoria, site }`

**O que faz:**
1. Verifica se `idea_post_id` já tem `status = 'publicado'` (idempotência)
2. Monta o payload para a API REST do WordPress
3. Faz `POST /wp-json/wp/v2/posts` no site do usuário
4. Recebe o `wp_post_id` retornado pelo WordPress
5. Faz `PATCH /idea-posts/:id` no NestJS atualizando `status = 'publicado'` e `wp_post_id`
6. Incrementa o contador em `usage_daily`

**Em caso de erro:** retry 3x com backoff. Após esgotar, publica em `post.failed` com `stage: 'wp_publish'`.

---

## Status do `idea_post` ao longo do pipeline

```
rascunho
    ↓ Scheduler enfileira
em_fila
    ↓ Text worker conclui
texto_gerado
    ↓ Image worker conclui
imagem_gerada
    ↓ WP worker conclui
publicado

(qualquer etapa pode virar)
erro  ←  post.failed
```

---

## Estratégia de Retry

Todos os workers seguem o mesmo padrão antes de jogar na DLQ:

| Tentativa | Aguarda antes de retry |
|---|---|
| 1ª falha | 30 segundos |
| 2ª falha | 2 minutos |
| 3ª falha | vai para `post.failed` |

O Image worker usa intervalos maiores (1min → 5min) por conta do tempo de resposta das APIs de imagem.

---

## Variáveis de Ambiente

```env
# NestJS API
DATABASE_URL=postgresql://user:pass@localhost:5432/blog_automation
RABBITMQ_URL=amqp://user:pass@localhost:5672
JWT_SECRET=sua_chave_secreta

# Workers
RABBITMQ_URL=amqp://user:pass@localhost:5672
NESTJS_API_URL=http://api:3000
NESTJS_API_KEY=chave_interna_entre_servicos

# Text worker
OPENAI_API_KEY=sk-...

# Image worker
IMAGE_API_KEY=...
IMAGE_API_URL=https://api.openai.com/v1/images/generations
STORAGE_BUCKET=meu-bucket
STORAGE_URL=https://storage.exemplo.com

# WP worker
# (credenciais vêm no payload da fila por serem por usuário)
```

---

## Como Rodar Localmente

```bash
# instalar dependências
npm install

# subir infraestrutura (PostgreSQL + RabbitMQ)
docker-compose up -d

# rodar a API
npx nx serve api

# rodar os workers (cada um em um terminal)
npx nx serve scheduler
npx nx serve text-worker
npx nx serve image-worker
npx nx serve wp-worker
```

---

## Decisões de Arquitetura

**Por que o payload da fila carrega os dados e não só o ID?**
Para que os workers não dependam de HTTP no NestJS durante o processamento. Se a API estiver lenta ou fora do ar, o pipeline continua funcionando com os dados que já estão na mensagem.

**Por que uma única fila `post.failed`?**
Centraliza o monitoramento de erros. O campo `stage` identifica onde falhou sem precisar monitorar múltiplas filas.

**Por que o Scheduler faz UPDATE antes de publicar no RabbitMQ?**
Garante que uma execução dupla do cron não enfileire o mesmo post duas vezes. O filtro `status = 'rascunho'` na transação é a trava.

**Por que cada worker checa idempotência antes de processar?**
O RabbitMQ pode reenviar mensagens em caso de falha de conexão. A checagem por status evita gerar o mesmo conteúdo duas vezes.
