# G-Météo – Application météo

Application web permettant de consulter les conditions météorologiques actuelles et les prévisions sur 7 jours pour la ville de son choix.

G-Météo propose une interface responsive et dynamique, avec une présentation visuelle qui s'adapte aux conditions météorologiques.

## Démo en ligne

[Consulter G-Météo](https://vogel-gregory.github.io/g-meteo/)

## Aperçu

![Capture d'écran de G-Météo](screenshots/g-meteo.png)

## Fonctionnalités

- Recherche météorologique par nom de ville.
- Affichage des conditions météorologiques actuelles.
- Prévisions météorologiques sur 7 jours.
- Affichage des températures maximales et minimales.
- Informations complémentaires : vitesse du vent, heures de lever et de coucher du soleil.
- Adaptation de l'interface aux conditions météorologiques, avec des dégradés et des couleurs d'icônes adaptés.
- Affichage des données locales grâce à la prise en compte du fuseau horaire.
- Interface responsive adaptée aux différents formats d'écran, avec un affichage sans défilement sur ordinateur.
- Gestion des erreurs et des recherches infructueuses.

## Technologies utilisées

| Technologie    | Utilisation                                           |
| -------------- | ----------------------------------------------------- |
| HTML5          | Structure et sémantique de l'application              |
| CSS3           | Mise en page, effets visuels et design responsive     |
| JavaScript     | Logique applicative et manipulation du DOM            |
| Open-Meteo API | Géolocalisation des villes et données météorologiques |
| Weather Icons  | Icônes météorologiques                                |

## API et ressources

- [Open-Meteo](https://open-meteo.com/) – API de géocodage et données météorologiques.
- [Weather Icons](https://erikflowers.github.io/weather-icons/) – Bibliothèque d'icônes météorologiques.

## Structure du projet

```text
g-meteo/
│
├── css/
│   ├── styles.css
│   └── weather-icons.min.css
│
├── font/
│   ├── weathericons-regular-webfont.eot
│   ├── weathericons-regular-webfont.svg
│   ├── weathericons-regular-webfont.ttf
│   ├── weathericons-regular-webfont.woff
│   └── weathericons-regular-webfont.woff2
│
├── js/
│   └── script.js
│
├── screenshots/
│   └── g-meteo.png
│
├── index.html
└── README.md
```

## Compétences mises en pratique

Ce projet m'a permis de consolider et de mettre en application plusieurs compétences acquises au cours de ma formation Développeur Web et Web Mobile :

- **HTML5** : structuration sémantique et accessibilité.
- **CSS3** : responsive design, Flexbox, CSS Grid, variables CSS, effets visuels et gestion des différentes ambiances météorologiques.
- **JavaScript** : fonctions, tableaux, objets, boucles, conditions et manipulation du DOM.
- **Programmation asynchrone** : utilisation de `fetch()` et des promesses.
- **API REST** : récupération, traitement et exploitation de données externes au format JSON.
- **Gestion des erreurs** : validation des réponses HTTP et contrôle des données reçues.
- **Dates et heures** : manipulation des objets `Date` et prise en compte des fuseaux horaires.
- **Organisation du code** : séparation des ressources HTML, CSS et JavaScript.

## Réalisation

- **Logique JavaScript** : conçue et écrite par mes soins (appels à l'API, traitement et validation des données, gestion des erreurs, affichage). J'ai utilisé un assistant IA comme guide afin qu'il me propose des pistes d'optimisation, sans écrire le code à ma place, l'objectif étant de développer ma logique de programmation et de comprendre chaque ligne produite.
- **Design et CSS** : la refonte visuelle (mise en page, palettes adaptatives, cartes) a été réalisée avec l'aide d'une IA. Je l'ai ensuite relue, adaptée et modifiée, notamment pour retirer Bootstrap et harmoniser les commentaires.

## Auteur

**Grégory Vogel**

Développeur Web en reconversion – Formation DWWM (Développeur Web et Web Mobile).

Projet réalisé dans le cadre de ma formation et de la constitution de mon portfolio.
