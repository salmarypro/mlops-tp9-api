# TP09 - Bilan

## Mesures (etapes 6 et 7)
| Mesure                          | req/s | mediane  | p95      |
|---------------------------------|-------|----------|----------|
| Modele charge une seule fois    | 18    | 50.6 ms  | 82.9 ms  |
| Modele recharge a chaque appel  | 6     | 163.2 ms | 286.6 ms |
| 1 processus, 20 clients         | 28    | 700.7 ms | 1235 ms  |
| 2 processus, 20 clients         | 33    | 508.8 ms | 1309 ms  |

## Securite (etapes 9 a 16)
| Pratique             | Attaque             | Brouillon | Version securisee |
|----------------------|---------------------|-----------|-------------------|
| 1 HTTPS              | espion              | cle X-API-Key et dossier lisibles en clair | octets chiffres illisibles |
| 2 Cle d'API          | dictionnaire        | cle 'admin' trouvee en 11 essais | aucune des 14 cles ne fonctionne |
| 3 Secrets            | docker history      | ENV API_KEY visible dans l'historique et par printenv | aucune cle dans l'image |
| 4 Validation         | entrees piegees     | 200 pour montant negatif, nuit=7 et champ en plus ; 500 pour les 3 autres | 422 pour les 6 entrees |
| 5 Limite de debit    | 100 requetes        | 100 reponses 200 | 60 reponses 200 puis 40 reponses 429 |
| 6 Erreurs discretes  | montant = abc       | 500 Internal Server Error (21 caracteres) avec debug=False | 422 avec message de validation, sans chemin ni trace |
| 7 Sans privileges    | touch dans models/  | root, touch reussi (modele_pirate.pkl cree) | utilisateur app, Permission denied |
| 8 Journal            | lecture des logs    | cle et dossier du client ecrits en clair | seulement id, version, probabilite, duree ; les 401, 422, 429 racontent l'attaque |
