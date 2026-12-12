# Instructions partagées pour toutes les IA (Antigravity, Claude, Gemini)

Ce projet (**Medieval Contract Builder** sous Unreal Engine 5.7 + Blender) est développé avec plusieurs assistants IA. Respecte systématiquement les règles ci-dessous.

## 1. Sources de vérité à consulter avant d'agir

- **Game Design Document (v2)** : `docs/GDD.md` — fait foi pour les mécaniques, contrôles, UI, équilibrage, assets et planning.
- **ADR & Handoff Multi-IA** : `docs/adr/README.md` (et les fichiers `docs/adr/000X-*.md`) — contient les décisions d'architecture actées, les écarts connus et l'état exact de la dernière session.

## 2. Protocole ADR & continuité entre IA

1. Lis `docs/GDD.md` et `docs/adr/README.md` avant de modifier le repo, Unreal ou Blender.
2. **À la fin de chaque tâche** — et **impérativement avant d'arriver à court de tokens / de contexte** — mets à jour la section **État courant & Handoff Multi-IA** dans `docs/adr/README.md` (date, IA utilisée, ce qui a été modifié, consignes manuelles en attente, prochaine étape).
3. Si une tâche introduit ou modifie une décision d'architecture, de structure de données ou de gameplay, crée ou mets à jour un ADR numéroté dans `docs/adr/`.

## 3. Préférences de réponse de l'utilisateur

1. **Ne pas afficher le chemin complet des fichiers** dans tes messages : utilise uniquement le nom du fichier (ou un chemin relatif court) pour garder la réponse lisible.
2. **Regrouper toutes les consignes manuelles pour l'utilisateur à la fin du message**, dans une section dédiée claire (ex. `### À faire de ton côté`), afin qu'il sache immédiatement tout ce qu'il doit faire.
3. Répondre en **français**, de manière concise et factuelle.
