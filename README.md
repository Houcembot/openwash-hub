# OpenWash Hub — Observatoire & Labo Open-Source du Lave-Linge

> **Avertissement sécurité (230 V)** : Ce dépôt est un espace de recherche et de documentation *clean-room* (aucun firmware propriétaire hébergé). Les lave-linge manipulent du secteur 230 V, de l'eau et des puissances de chauffe (~2 000 W). Ne jamais brancher un câble USB sur une carte raccordée au secteur sans isolation galvanique adaptée. Expérimentation à vos propres risques.

## Structure du projet
- `index.html` : Page vitrine & observatoire (prête pour GitHub Pages)
- `assets/` : Dossier prévu pour les 5 visuels du projet :
  - `montagne-machines.jpg`
  - `machine-debarras.jpg`
  - `equation-esp32.jpg`
  - `machine-souriante.jpg`
  - `machines-ailes.jpg`
- `.github/workflows/weekly-agent.yml` : Agent IA secrétaire hebdomadaire (GitHub Actions)
- `machines/_template/` : Gabarit pour documenter une machine saine / à carte HS
- `DEPLOY_NOTE.md` : Instructions complètes pour votre agent Linux de déploiement

## Licence
- Code / Workflows : MIT
- Documentation / Schémas : CC BY-SA 4.0
