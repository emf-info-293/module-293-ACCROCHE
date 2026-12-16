# Module 293 – Exercice d'accroche

## Présenter le unihockey

Tu vas réaliser une petite page web pour présenter le unihockey. L'objectif est de créer un **bloc de contenu** avec une image à gauche et un titre accompagné d'un paragraphe à droite. Cet exercice te permet de t'entraîner à structurer une page HTML, à utiliser une feuille de style séparée et à placer des éléments avec **Flexbox**.

**Durée indicative :** 30 à 45 minutes.  
**Technologies :** HTML5 et CSS3.  
**Affichage de référence :** ordinateur.

## Travail demandé

1. Crée une page `index.html` à la racine du dépôt.
2. Crée un dossier `styles` et, à l'intérieur, une feuille de style `styles.css`.
3. Lie ta feuille de style à la page HTML.
4. Dans le contenu principal, crée **un seul bloc de présentation** contenant :
   - à gauche, l'image fournie : `images/unihockey.svg` ;
   - à droite, un titre `h1` et un paragraphe `p` placés l'un au-dessus de l'autre.
5. Utilise **Flexbox** pour disposer l'image et le texte côte à côte et les centrer verticalement.
6. Ajoute un texte alternatif pertinent à l'image. Donne un titre à la page, précise que sa langue est le français et utilise l'encodage UTF-8.

### Texte à afficher

**Titre :**

> Découvre le unihockey

**Paragraphe :**

> Le unihockey est un sport d'équipe rapide et accessible. Avec une canne et une balle légère, les joueuses et les joueurs coopèrent pour marquer des buts et partager le plaisir du jeu.

## Résultat attendu sur ordinateur

![Exemple du bloc de présentation : illustration de unihockey à gauche et texte à droite](maquettes/resultat.svg)

[Ouvrir l'exemple en grand](maquettes/resultat.svg)

L'image est un repère : de petites différences de retours à la ligne sont acceptées. Il n'y a pas de menu, de tableau ni de deuxième bloc à réaliser. L'exercice ne demande pas de media queries.

## Détails des styles

| Élément | Mise en forme demandée |
|---|---|
| Page | Police Verdana, sans-serif ; texte noir ; largeur maximale de 800 px ; centrée horizontalement |
| Bloc de présentation | Fond bleu pâle `#e8f2f5` ; marge intérieure de 20 px ; image et texte alignés verticalement avec Flexbox ; espace de 20 px entre les deux |
| Image | Largeur de 200 px ; hauteur adaptée pour conserver ses proportions |
| Titre `h1` | Gras ; couleur bleu foncé `#164b60` ; taille 26 px |
| Paragraphe | Taille 16 px ; texte aligné à gauche |

## Vérifie ton travail

- [ ] J'ai créé une page HTML et une feuille CSS séparée dans le dossier `styles`.
- [ ] La feuille CSS est correctement liée à la page.
- [ ] L'image s'affiche et possède un texte alternatif.
- [ ] L'image est à gauche et le titre et le paragraphe sont à droite.
- [ ] J'ai utilisé Flexbox pour la disposition du bloc.
- [ ] Les textes et les styles correspondent à la consigne.
- [ ] J'ai enregistré et déposé tous mes fichiers dans mon dépôt GitHub.
