# Arabe Médine · تَعَلَّمِ الْعَرَبِيَّةَ

Application web gratuite pour **apprendre l'arabe en suivant la progression des 3 tomes de Médine** (*Durûs al-lugha al-'arabiyya*).
Responsive (mobile, tablette, ordinateur), installable comme une appli (PWA) et utilisable hors ligne.

## Contenu

| Niveau | Leçons | Thèmes |
|---|---|---|
| **Niveau 0 · Alphabet** | 28 lettres + voyelles | formes des lettres, voyelles, lettres solaires et lunaires, quiz |
| **Tome 1 · Les fondations** | 23 | هٰذَا / ذٰلِكَ, article, prépositions, iḍâfa, féminin, adjectif, pronoms, passé, présent, nombres, إِنَّ, لَيْسَ |
| **Tome 2 · Consolider** | 24 | duel, impératif, défense, كَانَ et إِنَّ, élatif, relatifs, nombres 11–1000, heure, subjonctif, apocopé, couleurs |
| **Tome 3 · Maîtriser** | 25 | passif, formes II à X, participes, maṣdar, ḥâl, tamyîz, compléments, vocatif, exception, verbes faibles, conditionnel |

Au total : **72 leçons**, **645 mots**, 360 phrases d'exemple et plus de 200 questions de grammaire.

## Fonctionnalités

- **Cours** : règles expliquées en français, exemples audio (synthèse vocale arabe), traduction masquable pour s'entraîner.
- **Vocabulaire** : cartes à retourner (swipe sur mobile) et liste avec audio.
- **Exercices** générés à chaque essai : grammaire, vocabulaire arabe ↔ français, écoute, remise en ordre de phrases.
- **Révision espacée** (boîtes de Leitner) : les mots des leçons validées reviennent au bon moment.
- **Lexique** avec recherche en arabe (avec ou sans voyelles) ou en français.
- XP, série de jours, étoiles par leçon, progression par tome.
- Mode sombre, option pour **masquer les voyelles** (ḥarakât), vitesse de la voix réglable.
- Export / import de la progression (stockée localement dans le navigateur, aucun compte, aucune donnée envoyée).

## Mettre l'appli en ligne avec GitHub Pages

1. Crée un dépôt sur GitHub (par ex. `arabe-medine`).
2. Envoie tous les fichiers de ce dossier à la racine du dépôt :
   ```bash
   git init
   git add .
   git commit -m "Première version"
   git branch -M main
   git remote add origin https://github.com/TON-PSEUDO/arabe-medine.git
   git push -u origin main
   ```
   (ou glisse-dépose les fichiers via « Add file › Upload files » sur github.com).
3. Dans le dépôt : **Settings › Pages › Build and deployment** → Source : *Deploy from a branch*, Branch : `main` / `/ (root)` → **Save**.
4. Après une minute, l'appli est disponible sur `https://TON-PSEUDO.github.io/arabe-medine/`.

Pour tester en local : `python3 -m http.server` dans le dossier, puis ouvre `http://localhost:8000`.

## Structure

```
index.html              page unique
css/style.css           styles (thème clair/sombre, responsive)
js/app.js               logique : routeur, quiz, révision, lexique, réglages
js/data/alphabet.js     lettres et voyelles
js/data/tome1.js        leçons du tome 1
js/data/tome2.js        leçons du tome 2
js/data/tome3.js        leçons du tome 3
sw.js                   service worker (hors ligne)
manifest.webmanifest    installation sur l'écran d'accueil
icons/                  icônes
```

## Modifier ou ajouter une leçon

Chaque leçon est un objet dans `js/data/tomeX.js` :

```js
{
  t: "Titre en français", ar: "الْعُنْوَانُ",
  g: ["Point de grammaire avec **gras** et de l'arabe كِتَابٌ détecté automatiquement"],
  ex: [["جُمْلَةٌ عَرَبِيَّةٌ.", "Traduction."]],
  v: [["كَلِمَةٌ", "mot"]],
  q: [["Question ?", ["bonne réponse", "mauvaise", "mauvaise"]]]  // la 1re option est la bonne
}
```

Après une modification, change `VERSION` dans `sw.js` pour que les utilisateurs reçoivent la mise à jour.

## Audio

L'audio utilise la synthèse vocale du navigateur. Si aucune voix arabe n'est installée :
- **Android** : Paramètres › Synthèse vocale › moteur Google › installer les données vocales « Arabe ».
- **iPhone / iPad** : Réglages › Accessibilité › Contenu énoncé › Voix › Arabe.
- **Windows** : Paramètres › Heure et langue › Voix › ajouter une voix arabe.

## Avertissement

Cette application est un **compagnon d'étude non officiel**. Elle suit la progression grammaticale des manuels de Médine du Dr V. Abdur Rahim, mais les explications, exemples, listes de vocabulaire et exercices sont rédigés pour l'appli : ce n'est pas une reproduction des livres. Pour progresser sérieusement, utilise-la avec les manuels et, si possible, un enseignant. La numérotation des leçons peut différer légèrement selon les éditions.

## Licence

Code sous licence MIT (voir `LICENSE`).
