# Sécurité et cadre d'utilisation

## Cadre légal et éthique

- Toute action offensive (scan, exploitation, attaque d'authentification) est réalisée **uniquement** :
  - sur mes propres machines et dans mon réseau de laboratoire isolé ;
  - ou sur des plateformes qui l'autorisent explicitement (Root-Me, TryHackMe, Hack The Box).
- Aucun test sur un réseau ou un système tiers sans autorisation écrite.

## Isolation

- Les laboratoires offensifs ne sont jamais reliés directement au réseau domestique.
- Les machines volontairement vulnérables ne sont jamais exposées sur Internet.

## Hygiène du dépôt public

- Aucun mot de passe, clé privée, jeton ou fichier de configuration contenant un secret.
- Pas d'adresse IP publique, d'identifiants de box ou de numéros de série.
- Captures réseau et journaux anonymisés avant publication.
- Les adresses MAC réelles sont remplacées par des valeurs fictives.

## Bonnes pratiques d'administration

- Authentification SSH par clé, désactivation de la connexion root.
- Comptes d'administration distincts des comptes courants.
- Mises à jour régulières, sauvegardes testées.
- Authentification à deux facteurs sur les comptes en ligne du projet (GitHub, e-mail).
