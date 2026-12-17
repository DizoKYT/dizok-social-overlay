# DIZ0K Social Counters

Overlay transparent minimaliste pour Streamlabs Desktop (1920×1080).

## Fichiers
- `index.html` : overlay visuel.
- `README.md` : instructions.

## Important
Le compteur visuel est prêt, mais les chiffres ne sont pas encore connectés aux plateformes.
Ne mettez jamais de clé API, token Twitch, clé Google ou secret TikTok dans `index.html` :
ce dépôt est public et ces informations seraient visibles par tous.

L'overlay attend une URL d'API qui renvoie ce JSON :
```json
{"twitch":123,"youtube":456,"tiktok":789}
```
Quand le service sécurisé sera configuré, collez son URL dans `COUNTS_API_URL` dans `index.html`.

## Hébergement GitHub Pages
1. Dans le dépôt GitHub, cliquez sur **Add file > Upload files**.
2. Envoyez `index.html` et `README.md` à la racine du dépôt.
3. Cliquez sur **Commit changes**.
4. Ouvrez **Settings > Pages**.
5. Dans **Build and deployment**, choisissez **Deploy from a branch**.
6. Branche `main`, dossier `/ (root)`, puis **Save**.
7. Attendez la publication. L'URL prendra la forme :
   `https://dizokyt.github.io/dizok-social-overlay/`

Cette URL héberge l'overlay, mais les vrais compteurs nécessitent encore un service API sécurisé.
