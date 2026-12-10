# Car Wash — mises à jour

Ce dépôt sert uniquement à distribuer l'appli Android **Car Wash** (IME Pierre Merli).
Il ne contient aucune donnée : les données restent sur les appareils.

- `version.json` : dernière version disponible (l'appli le consulte une fois par jour).
- `Car-Wash.apk` : l'APK signé. Android n'installe une mise à jour que si elle est signée avec la même clé que l'appli déjà installée.

Pour publier une nouvelle version : remplacer `Car-Wash.apk`, puis augmenter `versionCode` et `versionName` dans `version.json`.
