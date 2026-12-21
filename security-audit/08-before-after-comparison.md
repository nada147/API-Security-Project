# Comparaison avant / après

## Référence des versions

| Dimension | Avant | Après source | Image actuellement exécutée |
|---|---|---|---|
| Référence | Commit original `b5fc307f3e5f875809b095b771108ef342a33724`, worktree detached propre pour les tests. | Sources de travail sur `secure-version`; changements staged et unstaged, sans commit sécurisé immuable. | Anciens tags `latest`; IDs listés dans [06-baseline-test-results.md](06-baseline-test-results.md). Ils ne sont pas attribués au SHA des sources. |
| Reproductibilité | SHA fixe + tests ciblés avec fixtures. | Tests unitaires et d'intégration source ciblés; pour construire une release, créer d'abord un commit/tag et enregistrer les digests. | Aucune image sécurisée n'a été reconstruite ou lancée pendant cette mission. |

## Résultats comparatifs

| Catégorie | Baseline expérimentale | Sources sécurisées / résultat attendu | État runtime |
|---|---|---|---|
| API1 — autorisation objet | Lecture de la demande d'un autre propriétaire renvoyée en `200`; test échoué. | Test identique passe; objets filtrés par propriétaire ou relation autorisée. | Pas encore testé dans une image sécurisée. |
| API2 — JWT | Test de validateur accepte un token non signé; API key générée sans `exp`; 2 assertions échouées. | `JwtProviderTest` passe sur sources sécurisées; algorithme/clé/expiration sont vérifiés. | Pas encore testé contre Identity reconstruit. |
| API5 — rôle/fonction | Mécanicien non assigné et utilisateur normal obtiennent `200` sur vues ciblées; tests échoués. | Tests de rôle/affectation passent sur sources sécurisées. | Pas encore testé dans une image sécurisée. |
| API7 — destination sortante | Mock reçoit l'URL choisie par le client; test échoué. | Mock reçoit une destination interne configurée, sans contrôle du corps client; test passe. | Aucun appel réseau réel; pas de test dans image sécurisée. |
| API8 — CORS/logs | CORS `*` renvoyé pour origine inconnue; tests baseline échoués. Logs Nginx exposent query/corps et chemin `/debug/` selon le code. | Tests Go CORS passent avec origine allowlistée; suppression de champs sensibles confirmée par revue des sources. | Tests navigateur, canari et inspection des journaux runtime en attente. |
| API10 — TLS | Callback baseline passe `verify=False` au client; test mock échoué; aucun handshake baseline. | Test mock TLS passe; certificats locaux sécurisés valident chaînes/SAN et config proxy. | Handshake interservices des nouvelles images en attente. |

## Parcours fonctionnels

Le GET `/health` sur `localhost:8888` a répondu `200` et la suite Workshop baseline isolée a passé 12 tests. Le JSON de la collection Postman a été validé, mais Postman/Newman n'était pas disponible et les requêtes mutatrices n'ont pas été envoyées à l'instance existante. Les parcours authentifiés complets restent à exécuter dans un stack de test isolé.

## Décision de reconstruction

**Oui, la reconstruction peut commencer dans un environnement isolé avec des tags d'image propres; non, les conteneurs existants ne doivent pas être remplacés à cette étape.** Les tests source de régression confirment les protections ciblées. Avant de reconstruire, fixer/consigner un SHA immuable de la version sécurisée (le checkout actuel est modifié mais non commité). La baseline fonctionnelle Postman complète n'est pas faite, la journalisation n'a pas été canariée en runtime et aucun handshake interservices des nouvelles images n'a été vérifié.

Après le build, tester les images isolément avec une base/volumes propres, exécuter les parcours Postman dans cet environnement et vérifier CORS, logs expurgés et handshakes TLS. Le déploiement/remplacement des conteneurs actuels reste distinct et nécessite un feu vert explicite.
