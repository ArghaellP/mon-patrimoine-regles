# Mon patrimoine : règles fiscales publiées

Ce dépôt public ne contient qu'un fichier : `tax-rules.manifest.json`, le manifeste signé des règles fiscales (IFI, plus-values) que l'application de bureau « Mon patrimoine » peut vérifier et appliquer sur demande de son utilisateur. Il ne contient ni code, ni donnée personnelle.

## Contenu du manifeste

- les paramètres réglementaires utilisés par les pages « IFI » et « Plus-values » : seuil et début de barème de l'IFI, abattement sur la résidence principale, franchise de cession des cryptoactifs, durée de report des moins-values, taux global indicatif ;
- l'année d'imposition visée, la date de vérification des sources, la date de publication, un numéro de séquence croissant et la version minimale de l'application requise ;
- les références des sources officielles consultées (intitulés, sans lien).

## Authenticité

Le manifeste est signé (Ed25519) par le mainteneur. L'application embarque la clé publique correspondante (identifiant `bf5c5aebcfc926e2`), vérifie la signature avant toute utilisation, refuse une version plus ancienne que celle qu'elle utilise déjà, et n'applique rien sans la confirmation de l'utilisateur. Un fichier modifié ou signé par une autre clé est rejeté.

## Ce que ce n'est pas

Une aide au suivi, pas un calcul d'impôt ni un conseil juridique, fiscal ou patrimonial. Les règles évoluent chaque année : vérifiez toujours les montants sur impots.gouv.fr.

## Confidentialité

L'application télécharge ce fichier sans aucun identifiant ni cookie. Comme pour tout accès web, l'hébergeur voit l'adresse IP de la requête. Aucune donnée de patrimoine n'est transmise.

© G. Pulizzi 2026
