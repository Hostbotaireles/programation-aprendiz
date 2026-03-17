# 🟣 JS Viva — Aprenda JavaScript com Projetos Reais

Plataforma de aprendizado gamificada para JavaScript, do iniciante ao avançado.
50 projetos práticos com tutoriais, editor de código ao vivo, desafios, exercícios, notas e geração de novas ideias.

---

## 🗂️ Estrutura do Projeto

```
jsviva/
├── backend/                  # API Node.js + Express + MongoDB
│   ├── src/
│   │   ├── index.js          # Ponto de entrada, servidor HTTP + Socket.IO
│   │   ├── models/
│   │   │   ├── User.js       # Usuário (auth, gamificação, perfil)
│   │   │   └── index.js      # Project, Challenge, Exercise, Note, Badge, Comment...
│   │   ├── routes/
│   │   │   ├── auth.js       # Registro, login, refresh, forgot/reset password
│   │   │   ├── projects.js   # CRUD projetos, progresso, código salvo, notas pessoais
│   │   │   ├── exercises.js  # Submissão de respostas, correção automática
│   │   │   ├── challenges.js # Completar desafios, ganhar XP
│   │   │   ├── notes.js      # Notas oficiais (admin)
│   │   │   ├── gamification.js # Leaderboard, badges, stats, desafio diário
│   │   │   ├── ideas.js      # Gerador de ideias por combinação de tags
│   │   │   ├── users.js      # Perfil público/privado, atualização
│   │   │   ├── admin.js      # CMS: CRUD projetos/desafios/exercícios, stats
│   │   │   └── uploads.js    # Upload de avatar (Multer)
│   │   ├── middleware/
│   │   │   ├── auth.js       # JWT authMiddleware, optionalAuth, requireRole
│   │   │   └── errorHandler.js
│   │   ├── services/
│   │   │   ├── gamificationService.js  # XP, níveis, badges, leaderboard
│   │   │   └── socketHandler.js        # Socket.IO: notificações, live code
│   │   └── scripts/
│   │       └── seed.js       # Popular banco com 50 projetos + challenges + exercises + badges
│   ├── Dockerfile
│   ├── package.json
│   └── .env.example
│
├── frontend/                 # React 18 + React Router 6 + CodeMirror 6
│   ├── src/
│   │   ├── App.jsx           # Rotas, providers (Auth, Socket, Toast)
│   │   ├── context/
│   │   │   ├── AuthContext.jsx    # Estado global de autenticação
│   │   │   └── SocketContext.jsx  # Socket.IO client, notificações em tempo real
│   │   ├── services/
│   │   │   └── api.js        # Axios com interceptors (auto-refresh JWT)
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx          # Stats, progresso, projetos recentes
│   │   │   ├── ProjectsPage.jsx       # Grid de projetos com filtros por nível/busca
│   │   │   ├── ProjectDetailPage.jsx  # Tutorial + Editor ao vivo + Desafios + Exercícios + Notas
│   │   │   ├── IdeasPage.jsx          # Gerador de ideias com filtros e categorias
│   │   │   ├── LeaderboardPage.jsx    # Ranking global por XP
│   │   │   ├── ProfilePage.jsx        # Perfil, badges, projetos concluídos
│   │   │   └── LoginPage.jsx          # Login + Register
│   │   ├── components/
│   │   │   └── layout/
│   │   │       ├── AppLayout.jsx  # Sidebar, navbar, XP bar
│   │   │       └── AppLayout.css
│   │   └── styles/
│   │       └── globals.css    # Design system completo (tokens, botões, inputs, animações)
│   ├── public/index.html
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
│
├── docker-compose.yml        # Stack completo: mongo + api + frontend
└── .gitignore
```

---

## ⚙️ Pré-requisitos

| Ferramenta | Versão mínima |
|---|---|
| Node.js | 20+ |
| npm | 9+ |
| MongoDB | 7+ (ou MongoDB Atlas) |
| Docker + Docker Compose | Opcional (recomendado) |

---

## 🚀 Instalação e Execução

### Opção 1 — Docker Compose (mais fácil)

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/jsviva.git
cd jsviva

# 2. Crie os arquivos .env
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# 3. Suba tudo com Docker
docker compose up --build

# 4. Em outro terminal, popule o banco
docker exec jsviva-api node src/scripts/seed.js
```

Acesse: http://localhost:3000

---

### Opção 2 — Instalação manual

#### Backend

```bash
cd backend

# Instalar dependências
npm install

# Configurar ambiente
cp .env.example .env
# Edite .env com suas configurações (especialmente MONGODB_URI e JWT_SECRET)

# Popular banco de dados
npm run seed

# Iniciar servidor (desenvolvimento com hot-reload)
npm run dev

# Servidor rodando em http://localhost:5000
```

#### Frontend

```bash
cd frontend

# Instalar dependências
npm install

# Configurar ambiente
cp .env.example .env
# Edite se necessário (padrão aponta para localhost:5000)

# Iniciar app React
npm start

# App rodando em http://localhost:3000
```

---

## 🗄️ Variáveis de Ambiente

### Backend (`backend/.env`)

| Variável | Descrição | Padrão |
|---|---|---|
| `PORT` | Porta do servidor | `5000` |
| `MONGODB_URI` | URI de conexão MongoDB | `mongodb://localhost:27017/jsviva` |
| `JWT_SECRET` | Segredo para access tokens | ⚠️ **Mude em produção!** |
| `JWT_REFRESH_SECRET` | Segredo para refresh tokens | ⚠️ **Mude em produção!** |
| `CLIENT_URL` | URL do frontend (CORS) | `http://localhost:3000` |
| `NODE_ENV` | Ambiente | `development` |

> **Gere segredos seguros:**
> ```bash
> node -e "require('crypto').randomBytes(64).toString('hex')"
> ```

### Frontend (`frontend/.env`)

| Variável | Descrição |
|---|---|
| `REACT_APP_API_URL` | URL da API backend |
| `REACT_APP_SOCKET_URL` | URL do Socket.IO |

---

## 📡 API Endpoints

### Autenticação
```
POST   /api/auth/register          Criar conta
POST   /api/auth/login             Login
POST   /api/auth/refresh           Renovar access token
POST   /api/auth/logout            Logout
GET    /api/auth/me                Usuário atual
POST   /api/auth/forgot-password   Solicitar reset de senha
POST   /api/auth/reset-password/:token  Resetar senha
```

### Projetos
```
GET    /api/projects               Listar (filtros: level, tag, search)
GET    /api/projects/:id           Detalhe + desafios + exercícios + notas
POST   /api/projects/:id/start     Iniciar projeto
POST   /api/projects/:id/complete  Concluir + ganhar XP + badges
PATCH  /api/projects/:id/code      Salvar rascunho de código
PATCH  /api/projects/:id/step      Marcar etapa do tutorial como concluída
POST   /api/projects/:id/favorite  Favoritar/desfavoritar
GET    /api/projects/:id/leaderboard  Top completadores
POST   /api/projects/:id/notes     Adicionar nota pessoal
DELETE /api/projects/:id/notes/:noteId  Deletar nota pessoal
```

### Exercícios & Desafios
```
POST   /api/exercises/:id/attempt  Responder exercício (correção automática + XP)
GET    /api/exercises/project/:id  Listar exercícios de um projeto
POST   /api/challenges/:id/complete  Completar desafio extra
GET    /api/challenges/project/:id   Listar desafios de um projeto
```

### Gamificação
```
GET    /api/gamification/leaderboard    Ranking global
GET    /api/gamification/badges         Todas as badges disponíveis
GET    /api/gamification/stats          Stats do usuário (XP, nível, streak...)
GET    /api/gamification/daily-challenge  Desafio do dia
```

### Ideias
```
GET    /api/ideas               Gerar ideias (params: level, category, count)
POST   /api/ideas/save          Salvar ideia na lista de desejos
GET    /api/ideas/saved         Listar ideias salvas
DELETE /api/ideas/saved/:id     Remover ideia salva
```

### Usuários
```
GET    /api/users/profile       Perfil completo (autenticado)
PATCH  /api/users/profile       Atualizar perfil
GET    /api/users/:username     Perfil público
POST   /api/uploads/avatar      Upload de avatar (multipart/form-data)
```

### Admin (requer role: admin)
```
GET/POST/PUT/DELETE  /api/admin/projects         CRUD projetos
POST                 /api/admin/projects/:id/challenges/batch  Adicionar desafios em lote
POST                 /api/admin/projects/:id/exercises/batch   Adicionar exercícios em lote
POST                 /api/admin/seed-badges       Recriar badges
GET                  /api/admin/stats             Métricas gerais
```

---

## 🎮 Sistema de Gamificação

### XP e Níveis
- Fórmula de nível: `nível = floor(sqrt(xp / 100)) + 1`
- XP por ação:
  - Projeto concluído: 40–260 XP (conforme dificuldade)
  - Desafio extra: 25–60 XP
  - Exercício (1ª tentativa): 10 XP
  - Badge desbloqueada: 50–5000 XP

### Badges disponíveis (15 no seed)

| Badge | Trigger | Raridade |
|---|---|---|
| 🚀 Primeiro Projeto | 1 projeto concluído | Comum |
| 🟢 Mestre Iniciante | 15 projetos iniciantes | Raro |
| 🟡 Dev Intermediário | 20 projetos intermediários | Épico |
| 🔴 JS Master | 15 projetos avançados | Lendário |
| 🏆 Lendário | 50 projetos concluídos | Lendário |
| 🔥 Em Chamas | 3 dias de streak | Comum |
| ⚡ Semana Perfeita | 7 dias de streak | Raro |
| 💎 Dedicado | 30 dias de streak | Épico |
| ⚔️ Desafiador | 5 desafios extras | Comum |
| 🎯 Caçador de Desafios | 25 desafios extras | Raro |
| 💯 Quiz Ace | Exercício com 100% | Comum |
| 📝 Anotador | 10 notas pessoais | Comum |
| 💡 Visionário | 5 ideias salvas | Comum |
| ⚡ Speed Coder *(secreta)* | Projeto em < 30min | Raro |
| 🦉 Coruja *(secreta)* | 5 sessões após meia-noite | Raro |

### Streak
- Incrementado ao fazer login/completar atividade em dias consecutivos
- Reset automático se passar mais de 1 dia sem atividade
- Proteção de streak (lógica extensível no `User.updateStreak()`)

---

## 🔌 Socket.IO — Eventos em Tempo Real

### Servidor → Cliente
```js
// Conquista desbloqueada
socket.on('achievement', { type, xpEarned, leveledUp, newLevel, newBadges })

// Atualização do leaderboard
socket.on('leaderboard-updated', { leaderboard })

// Sincronização de código (modo colaborativo)
socket.on('code-changed', { userId, username, code, tab, timestamp })
```

### Cliente → Servidor
```js
socket.emit('join-project', projectId)   // Entrar na sala do projeto
socket.emit('leave-project', projectId)  // Sair da sala
socket.emit('code-update', { projectId, code, tab })  // Sincronizar código
socket.emit('subscribe-leaderboard')     // Receber updates do ranking
```

---

## 🚢 Deploy em Produção

### Frontend → Vercel

```bash
cd frontend
npm run build

# Configure no painel da Vercel:
# REACT_APP_API_URL=https://sua-api.render.com/api
# REACT_APP_SOCKET_URL=https://sua-api.render.com
```

### Backend → Render / Railway

```bash
# Variáveis de ambiente necessárias:
NODE_ENV=production
MONGODB_URI=mongodb+srv://...    # MongoDB Atlas
JWT_SECRET=<64 bytes hex>
JWT_REFRESH_SECRET=<64 bytes hex>
CLIENT_URL=https://seu-app.vercel.app
```

### MongoDB → Atlas (gratuito)
1. Crie conta em https://cloud.mongodb.com
2. Crie cluster M0 (free)
3. Configure IP Whitelist: `0.0.0.0/0`
4. Copie a connection string para `MONGODB_URI`

---

## 🧩 Adicionando Conteúdo

### Novo projeto via Admin API
```bash
curl -X POST http://localhost:5000/api/admin/projects \
  -H "Authorization: Bearer <ADMIN_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "slug": "meu-novo-projeto",
    "title": "Meu Novo Projeto",
    "emoji": "🎯",
    "level": "intermediate",
    "xpReward": 100,
    "description": "Descrição breve...",
    "tags": ["DOM", "API", "fetch"],
    "concepts": ["fetch API", "async/await", "JSON"],
    "tutorialSteps": [...]
  }'
```

### Tornar usuário admin
```js
// No MongoDB Atlas ou mongosh local:
db.users.updateOne(
  { email: "seu@email.com" },
  { $set: { role: "admin" } }
)
```

---

## 🛣️ Roadmap

### Fase 1 ✅ (Concluída — este repositório)
- [x] Autenticação JWT com refresh tokens
- [x] 50 projetos com tutoriais, desafios, exercícios e notas (seed)
- [x] Editor de código ao vivo com CodeMirror 6 + iframe sandbox
- [x] Sistema de XP, níveis e badges com triggers automáticos
- [x] Streak diário com cálculo baseado em data
- [x] Leaderboard global
- [x] Gerador de ideias por combinação de tags
- [x] Socket.IO para notificações em tempo real
- [x] Upload de avatar com Multer
- [x] API admin para gerenciar conteúdo
- [x] Docker Compose para desenvolvimento local

### Fase 2 (Próximos passos)
- [ ] Comentários em projetos com sistema de votos
- [ ] Compartilhamento de soluções (opt-in)
- [ ] Desafio diário automático (cron job)
- [ ] Notificações por email (Nodemailer)
- [ ] Algoritmo de recomendação de próximos projetos
- [ ] PWA + modo offline
- [ ] Integração GitHub OAuth
- [ ] Exportar currículo de aprendizado em PDF

### Fase 3 (Avançado)
- [ ] Sandbox de execução de código no servidor (Docker per-request)
- [ ] Testes automatizados para exercícios de código
- [ ] Análise de código com ESLint no servidor
- [ ] Sistema de mentoria (1:1 com instrutores)
- [ ] Integração com IA (OpenAI) para geração de ideias enriquecidas

---

## 🧪 Testes

```bash
# Backend
cd backend
npm test

# Frontend
cd frontend
npm test
```

---

## 📄 Licença

MIT — Veja [LICENSE](LICENSE) para mais detalhes.

---

## 🤝 Contribuindo

1. Fork o repositório
2. Crie uma branch: `git checkout -b feat/nome-da-feature`
3. Faça suas alterações e commits
4. Abra um Pull Request descrevendo a mudança

Para adicionar novos projetos à base, edite `backend/src/scripts/seed.js` seguindo o formato existente.

---

Feito com ❤️ para a comunidade JavaScript brasileira.
