# 🎮 Lettro Game — Jeu de mots multijoueur en temps réel

Un jeu de mots multijoueur en temps réel où les joueurs forment des mots à partir de lettres aléatoires en 60 secondes.

## ✨ Fonctionnalités

- 🔤 Génération aléatoire de lettres à chaque partie
- ⏱️ Chronomètre de 60 secondes par manche
- 👥 Mode multijoueur en temps réel via WebSockets
- 🏆 Système de score en direct
- 📡 Synchronisation instantanée entre tous les joueurs

## 🛠️ Technologies utilisées

### Backend
- **Node.js** + **Express** — Serveur HTTP
- **TypeScript** — Typage statique
- **WebSockets** — Communication temps réel
- **PostgreSQL** — Base de données
- **Prisma** — ORM
- **Docker** — Conteneurisation

### Frontend
- **Next.js** — Framework React
- **TypeScript** — Typage statique
- **Tailwind CSS** — Styles
- **ESLint** / **Prettier** — Qualité du code

## 📁 Structure du projet

```
lettro-game/
├── backend de jeu Lettro/   # Serveur Node.js + WebSockets
│   ├── prisma/              # Schéma et migrations Prisma
│   ├── scripts/             # Scripts utilitaires
│   ├── src/                 # Code source TypeScript
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── tsconfig.json
│   └── package.json
└── lettro-game-web/         # Frontend Next.js
    ├── public/              # Assets statiques
    ├── src/                 # Code source
    ├── next.config.js
    ├── tailwind.config.js
    ├── tsconfig.json
    └── package.json
```

## 🚀 Installation et lancement

### Prérequis
- Node.js 18+
- PostgreSQL
- Docker (optionnel)

### 1. Cloner le projet

```bash
git clone https://github.com/kawtharjguirim/lettro-game.git
cd lettro-game
```

### 2. Backend

```bash
cd "backend de jeu Lettro"
npm install
cp .env.example .env
# Remplir DATABASE_URL dans .env
npx prisma migrate dev
npm run dev
```

Ou avec Docker :
```bash
docker-compose up
```

→ Backend sur http://localhost:8000

### 3. Frontend

```bash
cd lettro-game-web
npm install
npm run dev
```

→ Frontend sur http://localhost:3000

## 🎯 Comment jouer

1. Rejoins une partie ou crée une nouvelle salle
2. Attends que d'autres joueurs rejoignent
3. La partie démarre — des lettres aléatoires apparaissent
4. Forme le maximum de mots valides en 60 secondes
5. Le joueur avec le score le plus élevé gagne !

## 👥 Équipe

Développé dans le cadre du programme **InternTechLabs Summer Intern**.

## 📄 Licence

MIT