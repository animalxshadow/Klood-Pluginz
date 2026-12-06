# Installation et mises à jour

Le skill vit dans le dépôt `animalxshadow/claude-config`, qui EST le dossier `~/.claude` de chaque Mac.

- **Sur un Mac déjà configuré** : rien à faire. À chaque ouverture de Claude Code, le hook `tirer-auto.sh` récupère la dernière version en arrière-plan (avance rapide uniquement : il ne touche jamais à des modifications locales). Pour forcer tout de suite : `claude-sync`.
- **Sur un Mac neuf** : `installer-sur-nouvelle-machine.sh` (voir la règle « Parité entre machines » du CLAUDE.md).
- **Vérifier** : dans Claude Code, `/agents` doit lister eclaireur, executant, verificateur, architecte, expert.
- **Mise à jour des modèles** : une veille hebdomadaire dans le cloud vérifie les nouveaux modèles, met à jour `references/modeles.md`, rejoue le banc d'essai (`eval/`) et ne publie que si le score reste au moins à 95 %.
