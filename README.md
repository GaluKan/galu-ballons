# 🎈 Galu Ballons

Jeu interactif pour live TikTok : les spectateurs éclatent des ballons en envoyant des cadeaux (1 pièce = 1 chance).

- **Éditeur** : `https://galukan.github.io/galu-ballons/`
- **Overlay** : lien privé généré dans l'onglet « Live » de l'éditeur (à coller dans TikTok Live Studio, 1920×1080)

## Sécurité
- Un @ TikTok = un token. Seule l'empreinte SHA-256 du token est stockée dans Firestore.
- Les règles de la base sont dans `firestore.rules` (à coller dans Firebase → Firestore → Règles).
- Ne partage jamais ton token ni ton lien d'overlay.

## Technique
- Un seul fichier `index.html` (version de développement).
- Cadeaux reçus via la WebSocket d'Euler Stream, base Firebase Firestore (offre Spark gratuite).
