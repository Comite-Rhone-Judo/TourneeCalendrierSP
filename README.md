# Carnet de tournée

Application iPhone pour suivre une tournée de vente de calendriers en porte-à-porte. Elle remplace le carnet papier : une page par adresse, une case par porte, saisie d'un simple appui.

Elle s'installe depuis Safari sur l'écran d'accueil, sans passer par l'App Store, et fonctionne **sans réseau**. Les données restent sur le téléphone ; une sauvegarde automatique sur GitHub est possible.

## Fonctionnalités

- **Immeubles** : RDC et 5 étages prêts à saisir, 6 portes par étage, 2 passages par porte. Étage sans porte en un appui, étage supplémentaire si besoin.
- **Saisie par appuis** sur la case : 1 = **A** (absent), 2 = **X** (vente), 3 = **R** (refus), 4 = **–** (porte condamnée), 5 = vide.
- **Repassage** : les statuts d'un passage précédent sont verrouillés ; on remplit la seconde case. Un appui long rouvre une case pour la corriger.
- **Plusieurs bâtiments à une même adresse** (cages d'escalier séparées) : champ « Bâtiment ou escalier ».
- **Commerces** : nom, adresse et un statut Vente / Non.
- **Digicode** : case à cocher et code, affichés en haut de la page de l'immeuble.
- **Liste des adresses** triée par rue et par numéro, avec recherche et rues repliables.
- **Carte** du quartier (avec réseau) : repères colorés selon l'avancement, D pour digicode, C pour commerce.
- **Année suivante** : reprise des adresses, étages, codes et portes condamnées, avec des cases vides. Les tournées passées restent consultables.
- **Sauvegarde** : automatique sur un dépôt GitHub privé, ou manuelle dans un fichier.

## Installation

1. Créez un dépôt sur GitHub (par exemple `tournee`) et déposez à la racine tous les fichiers de ce dossier.
2. Dans **Settings > Pages**, choisissez **Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. Attendez l'adresse `https://VOTRE-COMPTE.github.io/tournee/` (onglet **Actions**, coche verte).
4. Sur l'iPhone, ouvrez cette adresse dans **Safari**, touchez **Partager**, puis **Sur l'écran d'accueil**.
5. Ouvrez l'application depuis son icône, puis une seconde fois en mode avion pour vérifier qu'elle fonctionne sans réseau.

> **Attention** : supprimer l'icône de l'écran d'accueil efface les données. Activez la sauvegarde GitHub ou sauvegardez dans un fichier avant toute réinstallation.

## Mise à jour

1. Remplacez les fichiers dans le dépôt et attendez la fin du déploiement (onglet **Actions**, coche verte).
2. Ouvrez l'application avec du réseau : un bandeau vert **Nouvelle version installée** apparaît, touchez-le.
   Sinon : **Réglages > Rechercher une mise à jour**. Le numéro de version est affiché dans Réglages.

Les données existantes sont conservées d'une version à l'autre.

## Sauvegarde automatique sur GitHub

Les données ne vont **jamais** dans le dépôt de l'application, qui est public pour GitHub Pages. Elles vont dans un second dépôt, privé.

1. Créez un dépôt **privé**, par exemple `tournee-data`, en cochant **Add a README**.
2. Créez un jeton : photo de profil > **Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token**.
   - **Repository access** : *Only select repositories* > `tournee-data`.
   - **Permissions** : *Contents* > **Read and write** (*Metadata* en lecture s'ajoute seul).
   - Notez la date d'expiration et copiez le jeton (`github_pat_…`) : il n'est affiché qu'une fois.
3. Dans l'application : **Réglages > Sauvegarde automatique sur GitHub**, saisissez `compte/tournee-data`, collez le jeton, touchez **Vérifier et activer**.

L'envoi part quand l'application est ouverte et qu'il y a du réseau ; une saisie faite hors réseau part au retour de celui-ci. La liste indique l'heure du dernier envoi ou l'échec. Après une réinstallation, refaites l'étape 3 : l'application propose de récupérer les données.

| Message | Solution |
|---|---|
| Jeton refusé ou expiré | Recollez le jeton ou créez-en un autre |
| Dépôt introuvable avec ce jeton | Corrigez le nom ou ajoutez le dépôt au jeton |
| Le jeton n'a pas le droit d'écrire | Passez *Contents* en *Read and write* |
| Ce dépôt est public | Passez le dépôt de données en privé |

## Carte

Dans **Réglages**, indiquez le code postal et la ville de référence, puis touchez **Carte** dans la liste. France uniquement, réseau obligatoire.

Les positions viennent de la Base Adresse Nationale et le fond de carte du Plan IGN (Géoplateforme). Elles sont gardées sur le téléphone et ne sont demandées qu'une fois par adresse. Ces services reçoivent uniquement l'adresse recherchée, jamais les codes, les notes ni les statuts.

## Changer l'icône d'une application installée

L'iPhone garde l'icône choisie à l'installation. Sauvegardez (GitHub ou fichier), supprimez l'icône, réinstallez depuis Safari, puis restaurez les données.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète (interface, données, sauvegarde, carte) |
| `sw.js` | Fonctionnement hors ligne et mises à jour |
| `manifest.webmanifest` | Nom et icône de l'application installée |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Icônes |
| `leaflet.js`, `leaflet.css` | Bibliothèque de carte [Leaflet](https://leafletjs.com) 1.9.4 (licence BSD-2) |

Les données sont enregistrées dans le stockage local du navigateur (clé `tournee-calendriers-v1`), avec une copie de secours dans IndexedDB.
