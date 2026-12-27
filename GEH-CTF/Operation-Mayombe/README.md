# Write-up — GEH CTF : Opération Mayombe

## 1. Domaine / Catégorie du défi

- **CTF :** GEH CTF – Édition de Noël
- **Challenge :** Opération Mayombe
- **Domaine :** Investigation / recherche d'informations dissimulées
- **Points :** 25 points
- **Technique utilisée :** Observation, lecture entre les lignes et extraction de caractères.

## 2. Intitulé et énoncé du défi

### Opération Mayombe

Le challenge nous présente une mission dans laquelle une information importante aurait été dissimulée au sein de la communauté GEH (Gabon Ethical Hacker).

L'objectif est d'examiner les informations accessibles aux membres de la communauté WhatsApp afin de retrouver un message caché et de reconstituer le flag.

L'énoncé donne également un indice important :

« Ne vous contentez pas de lire les messages échangés. Certaines informations peuvent être dissimulées dans des espaces que l'on consulte rarement. »

Le format du flag est :

`geh{..._...}`

## 3. Indices et raisonnement

### 3.1. Première observation : lire entre les lignes

Après avoir pris connaissance de l'énoncé, je me suis rendue dans la communauté WhatsApp indiquée pour examiner les informations disponibles.

J'ai trouvé un message intitulé :

**GABON ETHICAL HACKER – COMMUNAUTÉ**

En lisant attentivement ce message, j'ai remarqué quelque chose d'inhabituel : plusieurs lignes commençaient par des caractères qui semblaient mis en évidence.

Il s'agissait notamment de lettres et de chiffres placés au début des lignes.

J'ai donc pensé que ces caractères n'étaient pas là par hasard et qu'ils pouvaient constituer une partie du message caché.

### 3.2. Extraction des caractères

J'ai commencé par relever les premiers caractères des différentes lignes.

Dans la première partie du message, j'ai obtenu :

`7 C 9 A M`

J'ai ensuite remarqué qu'il y avait un espace entre cette partie et le paragraphe suivant.

Plutôt que de considérer cet espace comme une simple séparation de paragraphes, j'ai pensé qu'il pouvait avoir une importance dans la construction du flag.

### 3.3. Une première piste qui ne fonctionnait pas

Au début, je n'avais pas encore bien compris comment les différentes parties devaient être séparées.

J'ai donc essayé une première interprétation en m'appuyant sur les chiffres 3, 4 et 7.

Cependant, les résultats obtenus ne correspondaient pas à ce que j'attendais.

J'ai alors repris le message pour le relire plus attentivement.

### 3.4. Le détail qui a permis de comprendre

En relisant le message, je suis tombée sur cette phrase :

**« 4 éléments constituent le premier fragment. »**

Cette phrase m'a permis de mieux comprendre la séparation des caractères.

En effet, dans la première partie, nous avions relevé :

`7 C 9 A M`

Mais l'indice précisait que le premier fragment devait contenir quatre éléments.

J'ai donc retenu les quatre premiers caractères :

`7C9A`

Le caractère `M`, situé après ces quatre éléments, devait appartenir à la partie suivante.

J'ai ensuite relevé les caractères du paragraphe suivant :

`4 Y 0 M B 3`

En conservant le `M` qui précédait ce paragraphe, j'ai obtenu :

`M4Y0MB3`

J'ai également remarqué que les chiffres pouvaient remplacer certaines lettres :

- `4` correspond à `A`.
- `0` correspond à `O`.
- `3` correspond à `E`.

On obtient ainsi :

`MAYOMBE`

Le mot **MAYOMBE** correspondait justement au nom de l'opération mentionné dans l'énoncé.

Les différents indices commençaient donc à prendre leur sens.

## 4. Solution

En regroupant les deux fragments identifiés, nous obtenons :

- Premier fragment : `7C9A`
- Deuxième fragment : `M4Y0MB3`

L'énoncé indiquait que les deux parties devaient être séparées par un underscore (`_`).

Il suffisait donc de respecter le format du flag fourni dans le challenge.

### Flag reconstitué

`geh{7C9A_M4Y0MB3}`

## 5. Flag

`geh{7C9A_M4Y0MB3}`

## 6. Ce que j'ai retenu

Ce challenge m'a appris qu'il ne faut pas toujours chercher des informations dans des endroits compliqués.

Un simple message peut contenir des informations dissimulées dans sa présentation.

J'ai également retenu quelques points importants :

- Faire attention aux caractères inhabituels.
- Observer les premières lettres et les premiers chiffres des lignes.
- Ne pas négliger les espaces et les séparations entre les paragraphes.
- Relire les indices lorsqu'une première piste ne fonctionne pas.
- Ne pas tirer de conclusion trop rapidement.

**Parfois, il ne suffit pas de lire un message. Il faut aussi savoir observer la manière dont il est écrit.**
