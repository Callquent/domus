<p align="center"><img src="public/logo.svg" width="96" alt="Logo Domus"></p>

# Domus

**Le suivi des tâches ménagères.**

## Fonctionnalités

- Tâches récurrentes avec indication des retards.
- Filtres par pièce.
- Historique et calendrier.

## Aperçu

*Captures réalisées avec des données de démonstration.*

### Tâches à faire

![Tâches à faire](docs/captures/accueil.png)

### Sur téléphone

<p align="center"><img src="docs/captures/mobile.png" width="300" alt="Domus sur téléphone"></p>

## Démarrage

```bash
npm install
npx prisma db push
npm run dev
```

| Commande | Action |
| --- | --- |
| `npm run postinstall` | `prisma generate` |
| `npm run dev` | `next dev` |
| `npm run build` | `prisma generate && next build` |
| `npm run start` | `next start` |

## Documentation technique

npm install
npx prisma migrate dev --name init
npm run dev

http://localhost:3000
