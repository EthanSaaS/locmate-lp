# LocMate — landing page

Page d'attente de LocMate (gestion locative pour les agences immobilières de Monaco). Elle présente le produit et recueille les demandes de démonstration.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Toute la page : structure, styles et scripts, sans dépendance à installer |
| `logo-mark.svg` | Symbole du logo |
| `produit-carte.jpg`, `produit-finances.jpg` | Captures du produit affichées dans la page |
| `og-image.jpg` | Image affichée quand le lien est partagé (1200 × 630) |
| `robots.txt` | Consignes pour les moteurs de recherche |

Les polices (Bricolage Grotesque, Plus Jakarta Sans) sont chargées depuis Google Fonts.

## Voir la page en local

Ouvrir `index.html` dans un navigateur, ou servir le dossier :

```sh
python3 -m http.server 8080
```

## Parcours de demande de démo

1. Le visiteur saisit son e-mail (formulaire du hero, de la dernière section, ou bouton de la barre du haut).
2. Une fenêtre s'ouvre avec quatre étapes : nom de l'agence, outils utilisés (choix multiple), nombre de biens, prénom et nom.
3. Un écran de confirmation s'affiche une fois la dernière étape enregistrée.

### Enregistrement des réponses

La page envoie chaque étape en `POST` JSON à `API + '/api/lead'`. La variable `API` est définie en haut du script de `index.html`.

- **`API` vide (réglage actuel hors `localhost`) : rien n'est enregistré.** Le parcours se déroule quand même jusqu'à la confirmation. À corriger avant toute mise en ligne publique, en y mettant l'adresse du service qui reçoit les inscriptions.
- Sur `localhost`, `API` vaut `http://localhost:4600` (moteur de prospection local).

Corps envoyé, complété au fil des étapes :

```json
{
  "id": "identifiant de fiche renvoyé par le premier appel, vide au départ",
  "c": "paramètre ?c= de l'URL, pour relier le visiteur à une agence prospectée",
  "email": "prenom@agence.mc",
  "agency": "Nom de l'agence",
  "tool": "LockImmo + Excel",
  "which": "nom de l'autre logiciel, si « Autre logiciel » est coché",
  "lots": "101 à 200 biens",
  "first": "Prénom",
  "last": "Nom",
  "stage": "email | en_cours | terminee"
}
```

Réponse attendue : `{"ok": true, "id": "…"}` avec un statut 200, ou `{"error": "…"}` avec un statut d'erreur. Les appels d'un même visiteur doivent compléter une seule fiche (par `id`, à défaut par e-mail).

## Reste à faire avant la mise en ligne publique

- Renseigner l'adresse e-mail de contact : quatre emplacements marqués `<mark>adresse e-mail de contact</mark>` dans les fenêtres légales en bas de `index.html`.
- Brancher `API` sur un service d'enregistrement des inscriptions.
- Nom de domaine et certificat HTTPS.
- Référencement, une fois le domaine en place :
  - dans `index.html`, ajouter `<link rel="canonical" href="https://DOMAINE/">` et `<meta property="og:url" content="https://DOMAINE/">`, et remplacer `og-image.jpg` par son adresse complète dans `og:image` et `twitter:image` ;
  - dans `robots.txt`, ajouter la ligne `Sitemap:` et créer `sitemap.xml` ;
  - sur le serveur, retirer la ligne `X-Robots-Tag "noindex, nofollow"` de `/etc/nginx/sites-available/locmate` : elle empêche volontairement l'indexation tant que le site n'est joignable que par son adresse IP.

## Hébergement

VPS Hostinger, Ubuntu 26.04, adresse `2.25.9.43`. La page est statique : un serveur web qui sert ce dossier suffit.
