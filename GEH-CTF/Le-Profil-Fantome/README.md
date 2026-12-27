# GEH CTF — Le Profil Fantôme (1/2) : le dépôt

**Équipe :** Wolf Skin
**Participant :** l3gax22
**Catégorie :** OSINT
**Points :** 50

---

## 1. Domaine / Catégorie du défi

- **CTF :** Gabon Ethical Hacker (GEH) — Édition de Noël
- **Challenge :** Le Profil Fantôme (1/2) : le dépôt
- **Domaine :** Renseignement en sources ouvertes (OSINT)
- **Type :** Statique
- **Points :** 50

## 2. Intitulé et énoncé du défi

Un membre des Fils du Mayombe s'est vanté sur un forum sous l'alias `mvett_0x` en affirmant que ses outils étaient disponibles sur son dépôt Git.

L'objectif était de retrouver ce dépôt et d'identifier les informations qu'il avait tenté d'effacer.

### Éléments fournis

- Une archive nommée dossier_osint.zip, contenant un dossier et une copie du dépôt Git.
- Le réseau social Mbolo.
- L'archive web ArchivePanthere.

Les environnements et les identités mentionnés dans le défi sont fictifs.

## 3. Indices et raisonnement

### 3.1. Exploration de l'archive

J'ai commencé par extraire l'archive dossier_osint.zip afin d'examiner son contenu.

Après extraction, j'ai trouvé plusieurs éléments, notamment un répertoire nommé `outils-mayombe`.

En entrant dans ce répertoire, j'ai remarqué la présence d'un dossier caché `.git`.

Cette découverte était importante : elle indiquait que le dossier contenait une copie locale d'un dépôt Git, avec des informations permettant de consulter son historique.

### 3.2. Recherche de modifications suspectes

J'ai ensuite décidé d'examiner l'historique du dépôt pour identifier les modifications effectuées.

Deux messages de commit ont particulièrement attiré mon attention :

- `ajout config (oups)`
- `oups, suppression du .env`

Ces messages suggéraient qu'un fichier de configuration avait été ajouté, puis supprimé dans un commit ultérieur.

Je me suis alors demandé si le contenu de ce fichier pouvait encore être retrouvé dans les anciennes versions du dépôt.

C'est cette piste qui m'a orienté vers l'analyse de l'historique Git.

## 4. Solution détaillée

### Étape 1 : examiner le contenu de l'archive

Après avoir extrait l'archive, j'ai affiché le contenu du répertoire :

```bash
ls -la
```

J'ai ensuite accédé au dépôt identifié :

```bash
cd outils-mayombe
```

Puis j'ai affiché à nouveau son contenu, y compris les fichiers cachés :

```bash
ls -la
```

La présence du répertoire `.git` confirmait que je pouvais analyser l'historique du dépôt.

### Étape 2 : consulter l'historique des commits

J'ai utilisé la commande suivante :

```bash
git log --oneline --all --graph --decorate
```

Elle permet d'afficher les commits disponibles sous une forme compacte, avec une représentation de leur organisation.

J'ai ensuite exécuté :

```bash
git reflog
```

Cette commande m'a permis de consulter les mouvements des références Git et de repérer les commits intéressants.

J'ai obtenu notamment les entrées suivantes :

```text
daa9415  commit: maj scan
672f54b  commit: oups, suppression du .env
1ba83ee  commit: ajout config (oups)
b6804be  commit (initial): init
```

L'enchaînement des commits a révélé une piste importante :

- `1ba83ee` : ajout de la configuration.
- `672f54b` : suppression du fichier `.env`.

J'ai donc retenu le commit `1ba83ee`, puisqu'il correspondait à l'ajout du fichier recherché.

### Étape 3 : examiner le commit contenant le fichier

Pour afficher les modifications enregistrées dans ce commit, j'ai exécuté :

```bash
git show 1ba83ee
```

L'affichage a révélé le contenu du fichier `.env`, notamment une note personnelle :

```text
# note perso : clef du coffre = GEH{g1t_n_0ubl13_j4m41s}
```

La note contenait directement l'information recherchée : le flag du challenge.

## 5. Flag trouvé

```text
GEH{g1t_n_0ubl13_j4m41s}
```

## 6. Notions techniques abordées

### 6.1. Git et la gestion des versions

Git est un système de gestion de versions qui permet de suivre les modifications apportées à un projet.

Chaque commit représente un état enregistré du projet. Les anciennes versions peuvent rester accessibles même après la modification ou la suppression d'un fichier.

Dans ce challenge, cette particularité a permis de retrouver le contenu d'un fichier qui n'était plus présent dans la dernière version du dépôt.

### 6.2. Le répertoire `.git`

Le répertoire caché `.git` contient les données nécessaires au fonctionnement du dépôt, notamment les commits, les références et l'historique des modifications.

Sa présence dans l'archive a permis de comprendre que nous disposions d'une copie locale du dépôt et que son historique pouvait être analysé.

### 6.3. La commande `git log`

```bash
git log --oneline --all --graph --decorate
```

Cette commande permet de consulter l'historique des commits.

- `--oneline` : affiche chaque commit sur une seule ligne.
- `--all` : prend en compte les différentes références disponibles.
- `--graph` : représente graphiquement les relations entre les commits.
- `--decorate` : affiche les références associées aux commits.

Elle permet notamment de repérer des modifications intéressantes à partir des messages de commit.

### 6.4. La commande `git reflog`

```bash
git reflog
```

Cette commande permet de consulter l'historique des déplacements des références Git, notamment `HEAD`.

Elle peut aider à retrouver des commits qui ne sont plus directement visibles dans l'historique classique d'une branche, tant que les objets correspondants sont encore disponibles.

Dans ce challenge, elle a permis de repérer les commits liés à l'ajout et à la suppression du fichier `.env`.

### 6.5. La commande `git show`

```bash
git show 1ba83ee
```

Cette commande permet d'examiner un commit précis et les modifications qu'il contient.

Elle a été utilisée pour retrouver l'ajout du fichier `.env` dans le commit identifié.

### 6.6. Les fichiers `.env` et la gestion des secrets

Un fichier `.env` sert généralement à stocker des variables de configuration telles que :

- Des clés API.
- Des jetons d'accès.
- Des identifiants.
- Des paramètres propres à une application.

Ces informations ne doivent pas être publiées dans un dépôt accessible au public.

La suppression d'un fichier dans un nouveau commit ne garantit pas que son contenu a disparu de l'historique Git. Lorsqu'un secret est exposé, il faut également le révoquer ou le remplacer.

## 7. Bilan et points à retenir

Ce challenge m'a permis de comprendre l'importance de l'historique Git dans une investigation.

Les principaux points à retenir sont :

- Un fichier supprimé peut toujours être présent dans les anciens commits.
- Le répertoire `.git` peut contenir des informations utiles lors d'une investigation.
- `git log` et `git reflog` permettent d'explorer différentes informations sur l'historique d'un dépôt.
- `git show` permet d'examiner un commit précis.
- Les fichiers de configuration peuvent exposer des informations sensibles lorsqu'ils sont publiés par erreur.

**Leçon principale :** supprimer un fichier d'un dépôt Git ne signifie pas nécessairement que son contenu a disparu.
