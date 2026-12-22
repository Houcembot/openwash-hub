# DEPLOY_NOTE.md — Instructions de déploiement pour l'agent Linux

Objectif : Publier le dépôt **OpenWash Hub** sur GitHub, activer **GitHub Pages**, et configurer l'agent IA hebdomadaire (`weekly-agent.yml`).

## Prérequis sur la machine Linux
- `git`
- `gh` (GitHub CLI authentifié via `gh auth login`)
- Les 5 images `.jpg` placées dans `assets/` (sinon la page affiche automatiquement des SVG de secours).

## Étapes de déploiement automatisé

```bash
# 1. Se placer dans le dossier extrait
cd openwash_bundle

# 2. Initialiser le dépôt Git
git init -b main
git add .
git commit -m "Initial commit: OpenWash Hub v1"

# 3. Créer le dépôt public sur GitHub et pousser
REPO_NAME="openwash-hub"
gh repo create "$REPO_NAME" --public --source=. --remote=origin --push

# 4. Activer GitHub Pages sur la branche main / root
OWNER=$(gh api user --jq .login)
gh api -X POST "repos/$OWNER/$REPO_NAME/pages"   -f source[branch]=main   -f source[path]="/"

# 5. Configurer le secret pour l'agent IA hebdomadaire (remplacer par votre clé)
gh secret set GEMINI_API_KEY --body "VOTRE_CLE_API_GEMINI"

# 6. Vérifier le workflow manuellement
gh workflow run "Agent IA Secretaire Hebdomadaire"

echo "URL GitHub Pages (disponible sous 1-5 min) : https://$OWNER.github.io/$REPO_NAME/"
```

## Notes
- Pensez à mettre à jour l'objet `HUB_CONFIG` dans `index.html` avec vos vrais liens GitHub, Discord et Reddit une fois les canaux créés.
- Si vous n'utilisez pas Gemini, remplacez l'appel `fetch(...)` dans `.github/workflows/weekly-agent.yml` par OpenRouter/OpenAI et adaptez le secret correspondant.
