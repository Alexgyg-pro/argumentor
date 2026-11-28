# Recommandations pour Argumentor — à l'attention de Claude Code

> Document rédigé par Claude (claude.ai) après examen de la version en ligne (https://argumentor-a33q.vercel.app/) et du dépôt `Alexgyg-pro/argumentor` (dernier commit examiné : 5 avril 2026, « data: clean computed fields from sample JSON files »).
> Le Product Owner est Alexandre (alexgyg). Ce document est une **demande de travail** : suis-le dans l'ordre des priorités, et **pose la question au PO** pour tout ce qui est marqué « Décision PO ».

---

## 0. Règles de travail

- Travaille sur une branche dédiée (par exemple `feat/scoring-v2`), avec des commits petits et lisibles, en français comme le reste du dépôt.
- **Ne change pas le format des fichiers JSON d'argumentaire** au-delà de ce qui est décrit ici. Les fichiers existants (dont `public/samples/*.json`) doivent continuer à s'importer sans erreur : seul le champ `value` (0,0 à 1,0) est saisi par l'utilisateur, et il garde son sens de « force a priori ».
- Les champs calculés ne doivent jamais être enregistrés dans le JSON : mets à jour `stripComputedFields` en conséquence.
- Avant de modifier un texte d'aide ou un libellé visible, vérifie qu'il n'est pas concerné par une « Décision PO » (section 5).
- Termine chaque priorité par `npm run lint` et `npm run build` sans erreur, puis par les tests de la section 1.6.

---

## 1. Priorité 1 — Réécrire le calcul des scores

### 1.1 Le problème

Le calcul actuel (`src/utils/scoreUtils.js`, règles décrites dans `docs/rules.md`) produit deux effets contraires à l'intuition. Ils ont été vérifiés en exécutant le code actuel.

**a) Réfuter une objection fait basculer la thèse, même sans argument pour.**
- Une thèse attaquée par une seule objection C1 (valeur 0,5) a un score de **−1,24**.
- Si l'on réfute C1 par un argument c1C1, lui-même soutenu par trois faits (valeur 0,5 chacun), le score monte à **+6,15**, alors qu'aucun argument ne soutient la thèse.
- Causes :
  1. `computeGlobalScore` additionne le poids de **tous** les nœuds de l'arbre, à tous les niveaux. Un fait compte donc pour lui-même, puis une seconde fois à travers son parent. Le score mesure en partie le **nombre** d'arguments.
  2. Le poids d'une objection réfutée devient **négatif** (C1 : −0,46). Multiplié par le signe « contre la thèse », il compte comme un **soutien**. Or une objection réfutée devrait être neutralisée, pas retournée.

**b) Ajouter un soutien affaiblit un argument.**
- Un argument sans enfant (valeur 0,5) a un poids de 0,50.
- Avec un seul argument de soutien (valeur 0,5), son poids tombe à **0,46**.
- Cause : dès qu'un nœud a des enfants positionnés, son poids est `tanh(somme des valeurs des enfants)`, et **sa propre valeur est ignorée**.

**Incohérences annexes :**
- Le commentaire de `computeScores` et l'infobulle du chip W dans `ArgumentTree.jsx` annoncent pour une feuille un poids égal à `2 × valeur − 1`, alors que le code utilise `value`.
- Le poids d'une feuille est compris entre 0 et 1, celui d'un nœud interne entre −1 et +1 : les deux échelles ne sont pas comparables.
- `validity` et `relevance` sont additionnées pour former le poids. Or, dans la théorie d'Asheim et de Næss sur laquelle repose l'application, un argument doit être **à la fois** tenable (valide) et pertinent : un argument vrai mais sans pertinence ne vaut rien. Une somme ne rend pas compte de cela, un produit si.

### 1.2 Le modèle cible

On adopte une « sémantique graduelle » issue de la recherche en argumentation computationnelle : le modèle **DF-QuAD** (Rago, Toni, Aurisicchio et Baroni, « Discontinuity-Free Decision Support with Quantitative Argumentation Debates », KR 2016). Il est adapté ici aux deux dimensions de la grille d'Asheim et de Næss.

**Principes :**
1. Chaque argument part de sa **valeur propre** (`value`, de 0 à 1), qui représente sa tenabilité a priori.
2. Ses soutiens la font monter vers 1, ses attaques la font descendre vers 0, avec des rendements décroissants. **Aucune grandeur ne devient négative** : un argument complètement réfuté vaut 0.
3. C'est la **force calculée** d'un enfant, et non sa valeur brute, qui agit sur son parent. La réfutation remonte donc l'arbre.
4. Le score de la thèse ne dépend **que de ses arguments directs** (les enfants de `root`). Plus de double comptage.
5. La force d'un argument est le **produit** de sa tenabilité et de sa pertinence.

**Fonctions de base :**

```
// Agrégation de plusieurs forces (probabiliste « ou ») : 0 si la liste est vide
aggregate([s1, ..., sn]) = 1 − (1 − s1) × (1 − s2) × ... × (1 − sn)

// Combinaison d'une valeur de base v0 avec une attaque agrégée Fa et un soutien agrégé Fs
combine(v0, Fa, Fs) =
    si Fa ≥ Fs : v0 − v0 × (Fa − Fs)
    sinon      : v0 + (1 − v0) × (Fs − Fa)
```

`combine` reste toujours dans [0 ; 1]. Si les attaques et les soutiens s'équilibrent, la valeur de base est inchangée.

**Pour chaque argument `n` (calcul récursif, des feuilles vers la racine) :**

```
enfants positionnés = enfants dont causa ∈ {"pro", "contra"}   // "neutralis" est ignoré

tenabilité(n) = combine(
    n.value ?? 0.5,
    aggregate(force des enfants contra de nature "validity"),
    aggregate(force des enfants pro    de nature "validity")
)

pertinence(n) = combine(
    1.0,                                  // pertinence présumée, sauf contestation (voir Décision PO 5.3)
    aggregate(force des enfants contra de nature "relevance"),
    aggregate(force des enfants pro    de nature "relevance")
)

force(n) = tenabilité(n) × pertinence(n)
```

Remarque : pour une feuille, `force = value`. Les argumentaires existants gardent donc le même comportement tant qu'on n'ajoute pas de sous-arguments.

**Pour la thèse (`root`) :**

```
Fs = aggregate(force des enfants directs de root avec causa "pro")
Fa = aggregate(force des enfants directs de root avec causa "contra")
σ  = combine(0.5, Fa, Fs)                  // acceptabilité de la thèse, dans [0 ; 1]
score affiché = 20 × (σ − 0.5)             // dans [−10 ; +10], 0 = équilibre
```

La nature (validité ou pertinence) des enfants directs de la racine n'a pas de sens par rapport à une thèse : on les traite tous comme agissant sur son acceptabilité.

`computeGlobalScore` n'a plus besoin de `argumentCodes` ni de `estPourThese`. Garde ces structures pour l'affichage des codes et des couleurs, mais retire leur usage du calcul.

### 1.3 Champs calculés

Remplace les champs calculés actuels (`rawValidity`, `rawRelevance`, `validity`, `relevance`, `weight`) par :

| Champ | Sens | Intervalle |
|---|---|---|
| `tenability` | tenabilité (validité) calculée | 0 à 1 |
| `relevance` | pertinence calculée | 0 à 1 |
| `strength` | force = tenabilité × pertinence | 0 à 1 |

`stripComputedFields` doit supprimer ces trois champs **et** les anciens (`rawValidity`, `rawRelevance`, `validity`, `weight`), pour nettoyer les vieux fichiers à l'import.

### 1.4 Interface

- **`src/components/arguments/ArgumentTree.jsx`** (chips de score, vers les lignes 210-235) :
  - « V » affiche `tenability`, « R » affiche `relevance`, « W » devient « F » et affiche `strength` (toutes entre 0 et 1, deux décimales). Le libellé exact « V » ou « T » dépend de la Décision PO 5.1.
  - Mets à jour les infobulles (`title`) pour qu'elles décrivent le nouveau calcul, sans mention de « courbe en S », de valeurs négatives ou de `2 × valeur − 1`.
  - Le chip « val. » reste : c'est la valeur saisie.
- **Bandeau du score global** : inchangé visuellement (−10 à +10). Vérifie que le dégradé et le curseur fonctionnent avec la nouvelle formule.
- **`src/components/forms/ArgumentForm.jsx`** : le curseur « Valeur » reste. Ajoute sous le curseur une aide d'une ligne : « Force a priori de l'argument, avant prise en compte de ses sous-arguments. » Supprime le bloc commenté des anciens curseurs « Validité » et « Pertinence » (lignes 206-245 environ), devenu inutile.

### 1.5 Textes et documentation à mettre à jour

- `src/components/help/contents/theory.js`, section « La quantification des arguments » : réécris-la selon les principes de 1.2, dans le même ton que le reste de l'aide (simple, sans formule mathématique, avec un exemple). Idées à faire passer :
  - chaque argument part de la valeur que vous lui donnez ;
  - ses soutiens le renforcent, ses objections l'affaiblissent, sans jamais passer sous zéro ;
  - un argument réfuté ne compte plus ; il ne se retourne pas contre son camp ;
  - un argument vrai mais hors sujet ne vaut rien : la force est le produit de la validité et de la pertinence ;
  - les premiers arguments comptent beaucoup, les suivants de moins en moins : deux arguments forts valent mieux que dix faibles ;
  - le score de la thèse ne dépend que des arguments principaux, qui portent en eux la force de toute leur branche.
- `src/components/help/contents/instructions.js`, section « Les scores et la notation » : même mise à jour, en supprimant les mentions de valeurs négatives et de courbe en S.
- `docs/rules.md` : remplace les règles de calcul par celles de 1.2, et mentionne la référence DF-QuAD.

### 1.6 Tests

Ajoute `vitest` en dépendance de développement, un script `"test": "vitest run"` dans `package.json`, et un fichier `src/utils/scoreUtils.test.js`.

Notation des cas : chaque feuille a `value = 0.5` et `natura = "validity"` sauf mention contraire. Tolérance : 0,01.

| Cas | Arbre | Résultat attendu |
|---|---|---|
| A | Aucun argument | score = 0,00 |
| B | Un argument pour | score = +5,00 |
| C | Une objection | score = −5,00 |
| D | Objection C1, contestée par c1C1 (contra, validité), lui-même soutenu par trois faits (pro, validité) | force de c1C1 = 0,9375 ; tenabilité de C1 = 0,0313 ; score = −0,31 |
| E | Un argument pour P1, soutenu par un fait (pro, validité) | force de P1 = 0,75 (et non plus 0,46) ; score = +7,50 |
| F | P1 pour, `value = 0.9`, contesté en pertinence par un argument contra de nature `relevance` avec `value = 0.8` | tenabilité 0,90 ; pertinence 0,20 ; force 0,18 ; score = +1,80 |
| G | Deux pour et un contre | score = +2,50 |
| H | Dix pour, chacun `value = 0.1` | score = +6,51 |
| I | Un pour, `value = 0.9` | score = +9,00 |
| J | Un argument `neutralis` seul | score = 0,00 |

Le cas D est le test de non-régression principal (il valait +6,15 avec l'ancien calcul). Les cas H et I vérifient que dix arguments faibles pèsent moins qu'un argument fort.

Ajoute aussi un test d'import : chacun des trois fichiers de `public/samples/` doit se charger et produire un score fini entre −10 et +10, sans champ calculé dans l'arbre après `stripComputedFields`.

---

## 2. Priorité 2 — Corrections de bugs

1. **Exemples de l'aide** : dans `src/components/help/HelpModal.jsx` (ligne 38 environ), l'exemple « Augmentation des loyers » a la description de l'exemple Mars (« Il faut tenter de coloniser Mars »). Remplace-la par la thèse réelle du fichier `public/samples/loyers.json` : « Les loyers vont augmenter ». Vérifie aussi les nombres d'arguments et de références affichés pour chaque exemple : ils sont écrits en dur et peuvent ne plus correspondre aux fichiers.
2. **PDF** : dans `src/components/pdf/PdfDocument.jsx` (ligne 307 environ), l'énoncé de l'argument est affiché deux fois (`{argument.claim}` répété). Ligne 318 environ, le PDF affiche `argument.validity` et `argument.relevance`, qui sont des champs calculés et peuvent être absents. Affiche à la place la nature traduite (« Validité » ou « Pertinence »), et, si l'arbre transmis au PDF contient les scores, la force.
3. **Nature non traduite** : dans `ArgumentTree.jsx` (ligne 208 environ), la nature s'affiche brute (`validity` ou `relevance`, en anglais) en bas de chaque carte. Affiche « Validité » ou « Pertinence » (ou le libellé retenu à la Décision PO 5.1).
4. **Mise en page étroite** : dans un panneau d'environ 780 px de large, les boutons d'action des cartes d'arguments sont coupés sur la droite. Vérifie le comportement des cartes entre 375 px et 800 px de large.
5. **Pied de page** : `src/components/layout/Footer.jsx` affiche « © 2025 Argumentor - Développé par alexgyg avec DeepSeek ». Voir Décision PO 5.4.

---

## 3. Priorité 3 — Coquilles dans l'aide

Dans `src/components/help/contents/` :

- `welcome.js` : « assez basque » → « assez basique ».
- `theory.js` :
  - « Asheim défini deux types » → « Asheim définit deux types » ;
  - « La validité ét la pertinence » → « La validité et la pertinence » ;
  - « c'est ce qu'on prouvé les sondes soviétiques » → « c'est ce qu'ont prouvé les sondes soviétiques » ;
  - « Vénus était décrire comme couverte d'océans » → « Vénus était décrite comme couverte d'océans » ;
  - « selon qu'ils s'appliquent » → « selon qu'elles s'appliquent » (il s'agit des notions).
- Relis l'ensemble des textes d'aide pour les autres fautes de frappe ou d'accord, **sans modifier le style ni le contenu**. Liste tes corrections dans le message de commit.

---

## 4. Priorité 4 — Ajouts au backlog (à ne pas implémenter maintenant)

Ajoute ces user stories à `docs/Backlog.md`, section « Long term Backlog », dans le style des stories existantes. **Ne les implémente pas sans demande explicite du PO.** Elles viennent d'une réflexion sur la théorie de l'argumentation menée avec le PO (document « Argumenter : le vrai, le juste, le beau »).

1. **Thèse analytique** — En tant qu'utilisateur, je veux être alerté quand je juge plusieurs contre-arguments tenables et pertinents, que je n'ai aucun argument pour, et que je maintiens pourtant ma thèse : elle est peut-être vraie par définition (analytique) et doit être précisée pour devenir discutable (synthétique). Source : Asheim, Brede et Thommessen, *Språk og argumentasjon* (1983), section « Argumentasjon og analytisitet ».
2. **Arguments superflus** — En tant qu'utilisateur, je veux être averti quand un argument n'ajoute rien à la force de son camp par rapport aux arguments déjà présents (même source, règle 7 des pro et contra).
3. **Lieux en paires** — En tant qu'utilisateur, je veux une bibliothèque d'arguments-types qui vont par paires (l'expert contre le bon sens, la tradition contre le progrès, la comparaison contre l'exception, la précaution contre le coût de l'inaction, le modéré contre le principe…). Quand j'invoque l'un, l'outil me montre l'autre, que mon adversaire utilisera. Il me permet aussi de signaler un double standard chez l'adversaire. Sources : Perelman et Olbrechts-Tyteca (lieux de la quantité et de la qualité), Llewellyn (1950), Hirschman (1991).
4. **Adversaire filou** — En tant qu'utilisateur, je veux m'entraîner contre une IA qui joue un contradicteur de mauvaise foi (homme de paille, attaque personnelle, glissement de thèse, appel à l'autorité, changement de pôle), répondre en temps limité, puis recevoir un débriefing des tours repérés et manqués. Source : Schopenhauer, *L'Art d'avoir toujours raison*.
5. **IA arbitre** — En tant qu'utilisateur, je veux une analyse de mon arbre par une IA qui ne sait pas de quel côté je suis, pour éviter sa complaisance envers moi.
6. **Garant** — En tant qu'utilisateur, je veux un champ facultatif « garant » sur chaque argument : la règle ou la norme implicite qui le rend pertinent (Toulmin). Je veux un signal quand il n'est pas renseigné sur un argument de pertinence.
7. **Stase** — En tant qu'utilisateur, je veux étiqueter chaque argument selon la question qu'il traite (fait, définition, qualité, compétence), pour repérer quand le débat change de terrain.
8. **Historique de la thèse** — En tant qu'utilisateur, je veux garder les versions successives de la thèse (T0, T1…), pour détecter les glissements de thèse en cours de débat.
9. **Questions critiques** — En tant qu'utilisateur, je veux, pour les arguments-types courants (autorité, analogie, conséquences, corrélation), une liste de questions critiques à cocher (Walton).
10. **Principe de charité** — En tant qu'utilisateur, je veux qu'on me demande de formuler la meilleure version de la thèse adverse avant de valider ma préparation.

---

## 5. Décisions PO à poser avant d'agir

Pose ces questions au PO, une à une, au moment où elles deviennent bloquantes. Ne tranche pas seul.

1. **« Validité » ou « Tenabilité » ?** L'application traduit *holdbarhet* par « validité ». En logique française, « validité » désigne plutôt la force du lien entre prémisses et conclusion, ce que Næss appelle la pertinence. « Tenabilité » (ou « solidité ») éviterait la confusion. Faut-il changer le libellé dans l'interface et l'aide ? (Les valeurs internes `validity` et `relevance` peuvent rester inchangées dans le JSON pour la compatibilité.)
2. **Forme « Prescriptif »** : le formulaire d'argument propose « Descriptif / Normatif / Prescriptif », mais l'aide ne définit que descriptif et normatif, et la Backlog prévoit plutôt « Esthétique ». Faut-il supprimer « Prescriptif », le définir, ou le remplacer par « Esthétique » désactivé ?
3. **Pertinence a priori** : le modèle cible présume chaque argument pleinement pertinent (base 1,0) tant qu'il n'est pas contesté en pertinence. Le PO veut-il un second curseur facultatif « pertinence a priori » dans le formulaire ?
4. **Pied de page** : faut-il mentionner « avec DeepSeek et Claude » (l'application a été commencée avec DeepSeek puis poursuivie avec Claude Code), et mettre l'année à jour ?
5. **Exemples** : après le nouveau calcul, les scores des trois exemples vont changer. Le PO veut-il ajuster les valeurs des arguments des exemples, ou les laisser telles quelles ?

---

## 6. Définition de « terminé »

- Le nouveau calcul est en place, les dix cas de test passent, les trois exemples s'importent.
- `npm run lint`, `npm run test` et `npm run build` passent sans erreur.
- Les textes d'aide et `docs/rules.md` décrivent le calcul réellement implémenté.
- Les bugs de la priorité 2 sont corrigés (hors décisions PO en attente).
- Le backlog est complété.
- Un court récapitulatif est fourni au PO : ce qui a été fait, ce qui attend une décision, et les questions éventuelles.
