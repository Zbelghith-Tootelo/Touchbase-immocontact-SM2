# Touchbase – Immocontact SM2 (prototype)

Prototype statique (HTML/CSS/JS, `server.js` pour le serveur local) : Répertoire, Mes propriétés, Paramètres, Mon équipe, Messagerie, Tours de visites. Interface en français.

## Git : où travailler et pousser
- Travailler sur la branche locale du worktree : `claude/touchbase-immocontact-sm2-ace8f2`.
- Remote de référence : **`v3`** = `Zbelghith-Tootelo/Touchbase-immocontact-SM2` (branche `main`).
- Pousser avec : `git push v3 <branche>:main`.
- **Ne jamais** pousser vers `origin` (Buyers-Tour-V2, ancienne version) ni `backup` (Buyers-tour). Ne pas prendre `main` / `origin/*` comme référence.

## Outils configurés
- **GitHub CLI** : connecté (`gh auth status` → compte `Zbelghith-Tootelo`, via keyring).
- **MCP Figma desktop** : `figma-desktop` → `http://127.0.0.1:3845/mcp` (config locale). Nécessite l'app Figma desktop ouverte avec le serveur MCP activé (Dev Mode). Outils : `get_design_context`, `get_screenshot`, `get_metadata`, `get_variable_defs`, `get_figjam`, `get_motion_context`.

## État du travail (derniers commits)
Travail récent centré sur la Messagerie et les Tours de visites, en version mobile :
- Nouveau message : types (demande de visite, info, autre), envoi différé, détail d'un message avec barre d'actions collée en bas et menu Répondre.
- Enregistrer dans le tour de visites : bouton dès 2 propriétés du même client, ouverture directe du tour ; visites multiples sans acheteur.
- Mobile : « Nouveau message » dans le menu et bouton flottant ; bouton flottant « Ajouter une propriété » ; boutons pleine largeur ; mention « Fièrement canadien » uniquement sur le menu.

## Conventions
- Messages de commit en français, style descriptif (voir `git log`).
- Skill de marque disponible : `immocontact-brand-guidelines` (couleurs/typo Immocontact/Touchbase).
