# Architecture

## Technologies

Le prototype de Nidou est développé avec :

* **React Native** — développement de l'application mobile ;
* **Expo** — environnement de développement et outils mobiles ;
* **TypeScript** — typage et robustesse du code ;
* **Expo Router** — navigation basée sur les fichiers.

## Structure du projet

L'organisation du projet suit une séparation entre les écrans, composants, données et constantes.

```text
nidou/
├── app/
├── assets/
├── components/
├── constants/
├── data/
├── dist/
├── app.json
├── package.json
└── tsconfig.json
```

### `app/`

Contient les écrans et la navigation de l'application.

### `components/`

Contient les composants réutilisables de l'interface.

### `assets/`

Contient les ressources graphiques du projet : images, icônes et autres fichiers nécessaires à l'application.

### `constants/`

Contient les constantes utilisées dans l'application.

### `data/`

Contient actuellement les données utilisées pour alimenter le prototype.

Ces données peuvent être simulées dans la version de démonstration.

## Données réelles

La connexion aux services scolaires externes n'est pas encore considérée comme fonctionnelle dans le prototype.

Une architecture backend pourra être ajoutée lorsque les intégrations réelles seront développées.
