# Publier SimuRadar pour ordinateur

Ce dépôt contient l’enveloppe Electron, le simulateur et le générateur de scénarios. Avant une publication, vérifiez que les fichiers web du projet sont synchronisés dans le dossier `app/` (via `npm run sync:app`) :

- `app/index.html` : le simulateur radar principal ;
- `app/generator.html` : le générateur de scénarios ;
- `app/coast_data.js`, `app/favicon-radar.png`, `app/favicon-carte.png` : ressources locales associées.

Copiez aussi dans `app/` toute nouvelle ressource locale réellement utilisée par ces pages (images, données JSON, scripts, feuilles de style, etc.) en conservant leurs chemins relatifs. Les scripts `npm start` et `npm run dist*` exécutent automatiquement `npm run sync:app` avant de lancer Electron ou `electron-builder`.

## Créer une version

Après avoir ajouté/validé les fichiers, créez un tag et poussez-le :

```sh
git tag v1.0.0
git push --tags
```

Le workflow GitHub Actions se déclenche sur un tag `v*`. Il construit les paquets Windows (installateur NSIS et version portable), Linux (AppImage et `.deb`) et macOS (`.dmg` et `.zip`, x64 et arm64), puis les joint à la Release correspondante. Les versions macOS ne sont pas signées.

Les fichiers sont disponibles dans **GitHub → Releases → la version publiée**, après la fin des tâches de compilation.

## Avertissement de sécurité

Comme l’application n’est pas signée/notarisée, macOS peut afficher un avertissement Gatekeeper à l’ouverture, et Windows peut afficher SmartScreen. Cela ne signifie pas que l’application est malveillante : le système ne peut simplement pas vérifier un éditeur signé. Ne l’exécutez que si vous faites confiance à la source. Pour une distribution publique, la signature macOS et la signature de code Windows sont recommandées.

## Notes techniques

Electron sert les fichiers de `app/` sur une adresse locale `127.0.0.1` : cela permet notamment à `fetch()` de lire des fichiers JSON locaux, contrairement à une page ouverte directement en `file://`. Les connexions HTTP(S) des pages vers les API de côte et de balisage ne sont pas bloquées par une CSP ajoutée par le kit. Le menu **Fichier** permet de basculer entre simulateur et générateur. Gardez leurs noms de fichiers et liens relatifs afin que la navigation déjà codée dans les pages continue de fonctionner.
