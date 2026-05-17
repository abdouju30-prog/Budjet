# CLAUDE.md — MonBudget

## PROPRIÉTAIRE & VISION
- Repo : `abdouju30-prog/Budjet`
- App : `monbudget.html` — PWA budget personnel, single-file, zéro dépendance
- Stack : HTML/CSS/JS vanilla, localStorage, bilingue FR/AR (RTL/LTR auto)
- Devise : MAD par défaut, multi-devises
- Design : dark theme (#0a0f1e), gold (#c9a84c), teal (#2dd4bf), rose (#fb7185)
- Cible : mobile-first, installable (banner PWA natif)
- Fonts : Playfair Display (titres), DM Sans (corps), Noto Naskh Arabic (AR)

---

## DÉCISIONS ACTIVES
- Branche dev : `claude/setup-repo-installation-ViHYD`
- 184 agents The Agency installés → `~/.claude/agents/` (éphémère, voir CONTRAINTES)
- Source agents : `msitarzewski/agency-agents` (pas maitarzewski)
- Stratégie mémoire : ce CLAUDE.md dans le repo git = seule persistance cross-session
- Tout le code dans `monbudget.html` — pas de split fichiers sauf si explicitly demandé

---

## PATTERNS QUI FONCTIONNENT
```bash
# Réinstaller les agents après nouvelle session web
git clone https://github.com/msitarzewski/agency-agents.git /home/user/agency-agents
bash /home/user/agency-agents/scripts/install.sh --tool claude-code --no-interactive

# Clone sans prompt terminal
GIT_TERMINAL_PROMPT=0 git clone <url> <dest>

# Push branche
git push -u origin claude/setup-repo-installation-ViHYD
```
- GitHub MCP : restreint à `abdouju30-prog/Budjet` uniquement
- curl fonctionne pour tester l'accessibilité d'un repo avant de cloner

---

## ERREURS À NE PAS RÉPÉTER
- `maitarzewski/agency-agents` → 404. Correct : `msitarzewski/agency-agents`
- `git clone https://` sans `GIT_TERMINAL_PROMPT=0` → bloque sur credentials
- Installer agents sans commiter → perdus au redémarrage container web
- Chercher CLAUDE.md local avant d'en créer un — évite l'écrasement
- Ne pas utiliser `gh` CLI → non disponible en session web, utiliser MCP GitHub

---

## CONTRAINTES SYSTÈME
- Session web/téléphone = container éphémère : `~/.claude/` repart à zéro à chaque session
- Seul `abdouju30-prog/Budjet` (git) persiste entre sessions
- `~/.claude/agents/` n'est PAS dans le repo → réinstallation manuelle requise chaque session
- GitHub MCP restreint à `abdouju30-prog/Budjet` — pas d'accès aux repos externes via MCP
- Modèle actif : claude-sonnet-4-6
- Ne jamais mentionner le modèle dans les commits/PR
