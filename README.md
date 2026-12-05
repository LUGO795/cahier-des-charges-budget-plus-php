# Ondea Budget Plus — Cahier des charges · version PHP

**Faire passer l'application de budget personnel sur un serveur, en PHP 8, PDO et MySQL, avec une architecture MVC sécurisée, sans rien changer à son interface.**

Partie back-end du titre professionnel **Développeur web et web mobile (DWWM)** · RNCP 37674 · Bloc BC02
Centre de formation MODE 83 · Draguignan

🔗 **Version en ligne :** [lugo795.github.io/cahier-des-charges-budget-plus-php](https://lugo795.github.io/cahier-des-charges-budget-plus-php/)

![Tableau de bord attendu d'Ondea Budget Plus, thème sombre, sur ordinateur](img/d-tableau-de-bord.webp)

*Écran de référence : le tableau de bord, identique dans la version PHP (thème sombre, ordinateur).*

---

## Bienvenue dans la partie back-end !

Vous avez construit **Ondea Budget Plus** en HTML, CSS et JavaScript pendant la partie front-end. Ce cahier des charges est votre feuille de route pour lui donner un vrai serveur : une base **MySQL**, un serveur **PHP 8** organisé en **MVC**, l'accès aux données avec **PDO**, une sécurité côté serveur et un déploiement documenté sous **XAMPP** (Apache sur le port 90).

L'interface ne change pas : l'utilisateur ne doit voir aucune différence, sauf que ses données sont maintenant rangées et protégées par le serveur.

| | |
|---|---|
| **La suite du projet** | L'interface déjà construite reçoit un vrai serveur et une vraie base de données. |
| **Le référentiel** | Les 4 compétences du bloc back-end du titre DWWM. |
| **Très précis** | Chaque table, chaque route, chaque règle de sécurité, chaque critère de finalisation. |
| **Évaluable** | Livrables, jalons et grille d'évaluation fournis. |

---

## Sommaire

1. Présentation du projet
2. Le lien avec le titre DWWM
3. Le public et les parcours
4. Les contraintes techniques
5. L'architecture des fichiers
6. Le modèle de données
7. La charte graphique
8. L'accessibilité
9. La sécurité côté serveur
10. Les exigences fonctionnelles
11. Les règles de conversion
12. Le jeu de tests de recette
13. Les livrables
14. Le planning et les jalons
15. La grille d'évaluation
16. Annexes

---

## Les captures de l'application

### Thème sombre et thème clair

| Page « Catégories » — thème sombre | Tableau de bord — thème clair, texte agrandi |
|:---:|:---:|
| ![Page Catégories d'Ondea Budget Plus en thème sombre](img/d-categories.webp) | ![Tableau de bord d'Ondea Budget Plus en thème clair avec texte agrandi](img/clair.webp) |

### Version téléphone (390 px)

Le menu se replie derrière le bouton à trois traits.

| Tableau de bord | Ajouter une opération |
|:---:|:---:|
| <img src="img/m-tableau-de-bord.webp" alt="Tableau de bord d'Ondea Budget Plus sur téléphone" width="300"> | <img src="img/m-ajouter.webp" alt="Écran d'ajout d'une opération d'Ondea Budget Plus sur téléphone" width="300"> |

### Après un rechargement

![Panneau du découvert avec un budget de 2 500 € et un découvert de 400 €](img/dash2.webp)

*Après rechargement, les données relues dans MySQL donnent exactement les mêmes chiffres.*

### Référence de l'exigence EF-15

![Page d'aide d'Ondea Budget Plus quand la base MySQL ne répond pas](img/page-aide.webp)

*La page d'aide affichée quand MySQL est arrêté.*


### Référence de l'exigence EF-16

![Panneau « Mes retraits d'argent » du tableau de bord d'Ondea Budget Plus, avec le bouton Retrait dans la barre du haut](img/retraits.webp)

*Le panneau « Mes retraits d'argent » sous le découvert, et le bouton « Retrait » à côté de « Dépense » (thème sombre).*

---

## La page web

La version web reprend tout le contenu du cahier des charges, avec la même présentation que celui de la partie front-end et les captures de l'application.

**Lisibilité et confort**
- **Clair et sombre :** la page suit le réglage de l'appareil, et un bouton soleil / lune permet de changer de thème.
- **Taille du texte :** les boutons A− et A+ vont de 90 % à 135 % et affichent la taille en cours.
- **Contraste élevé :** un bouton dédié, pour les personnes malvoyantes.
- Le thème, la taille et le contraste choisis restent mémorisés au retour sur la page.

**Navigation**
- Sur ordinateur, le sommaire reste visible à gauche et met en avant le chapitre en cours ; une barre dorée en haut indique la progression de lecture.
- Sous 1 100 px, le sommaire s'ouvre en tiroir avec le bouton à trois traits (la touche Échap le referme).
- Bouton de retour en haut, lien d'accès direct au contenu pour le clavier, bouton « Copier » sur les blocs de code.

**Petits écrans**
- Aucun défilement horizontal, de 280 à 1 440 px de large.
- Sur téléphone, chaque tableau s'affiche en fiches, avec le nom de la colonne au-dessus de chaque valeur.

---

## Contenu du dossier

```
3-cahier-des-charges-php/
├── index.html      la page du cahier des charges
├── fonts/          polices embarquées (aucune connexion nécessaire)
├── README.md       ce fichier
└── img/            captures de l'application
    ├── d-tableau-de-bord.webp
    ├── d-categories.webp
    ├── clair.webp
    ├── m-tableau-de-bord.webp
    ├── m-ajouter.webp
    ├── dash2.webp
    ├── page-aide.webp
    └── retraits.webp
```

## Publier sur GitHub Pages

1. Créez le dépôt **`cahier-des-charges-budget-plus-php`** sur le compte `lugo795`.
2. Envoyez le contenu de ce dossier à la racine du dépôt (avec le dossier `img/`).
3. Dans **Settings → Pages**, choisissez **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Après une ou deux minutes, la page est en ligne à l'adresse : https://lugo795.github.io/cahier-des-charges-budget-plus-php/

> Le nom du dépôt doit être exactement `cahier-des-charges-budget-plus-php` : c'est l'adresse indiquée dans la page (lien canonique et image de partage sur les réseaux sociaux).

---

© Ondea Web Studio · Jean-Claude Lugo — Centre de formation MODE 83, Draguignan
