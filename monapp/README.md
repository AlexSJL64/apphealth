# Mon Corps — Routines & Protocoles 🌿

Application PWA (Progressive Web App) de routines corps et protocoles santé personnalisés.

## Contenu

- **💪 Routines Mouvement** : Trapèzes · Hanches · Fessiers (timers + sons)
- **🪮 Brossage à Sec** : Drainage lymphatique + protocole anti-folliculite (10 étapes)
- **📋 Protocole Santé** : SPM · Microbiote · Collagène · Lymphœdème · Quotidien · Suppléments

## Installation PWA (hors connexion)

1. Ouvre l'URL sur ton téléphone
2. Sur iPhone (Safari) : Partage → "Sur l'écran d'accueil"
3. Sur Android (Chrome) : Menu → "Ajouter à l'écran d'accueil"
4. L'app fonctionne hors connexion grâce au Service Worker

## Déploiement Netlify

1. Va sur [netlify.com/drop](https://netlify.com/drop)
2. Glisse le dossier `monapp/` dans la zone de dépôt
3. Copie l'URL générée → raccourci sur l'écran d'accueil

## Structure

```
monapp/
├── index.html      # Application complète (tout-en-un)
├── manifest.json   # Métadonnées PWA
├── sw.js           # Service Worker (cache hors connexion)
└── README.md       # Ce fichier
```

## Fonctionnalités

- ✅ Timers avec sons (bips 5 dernières sec, cloche changement de côté, fanfare fin)
- ✅ Fonctionne hors connexion (Service Worker)
- ✅ Installable sur l'écran d'accueil (PWA)
- ✅ Navigation par onglets
- ✅ Schéma corporel animé (brossage)
- ✅ Carte musculaire interactive (fessiers)
- ✅ Protocole cycle adapté aux 4 phases

---
*Application personnelle — usage privé*
