---
name: glpi-dbal-pdo-mysql
description: "Passage de Doctrine DBAL de mysqli à pdo_mysql sur main (v13) — worktree, décisions de Johan"
metadata:
  node_type: memory
  type: project
  originSessionId: 9fb166fe-666e-48b9-ae1f-d7cf7c6b1dae
  modified: 2026-12-16T09:48:03.789Z
---

Démarré le 2026-12-16, suite du merge de [[glpi-doctrine-poc]] (#26369).
Worktree `/var/www/projects/teclib/glpi/feature/dbal-pdo-mysql`, branche `feature/dbal-pdo-mysql` (`--no-track`, depuis main a023f37761), base de test `glpi_tests_doctrine`.

Décisions de Johan (2026-12-16) :
- Émulation PDO des requêtes préparées (ATTR_EMULATE_PREPARES par défaut) : protocole texte, plus de repli `executeUnpreparedQuery()` ni de suivi des statements serveur.
- PHP 8.4 minimum pour main, pour `Pdo\Mysql::getWarningCount()` — à documenter dûment (CHANGELOG/UPGRADE, exigences).
- L'extension mysqli n'est plus exigée ; pdo_mysql la remplace ; les modes MYSQLI_* des méthodes dépréciées restent acceptés par valeur.

- SSL : parité mysqli conservée (décision du 2026-12-16) — `DEFAULT` comme liste de chiffrements quand aucune option SSL n'est donnée (PDO n'active SSL qu'avec une option non vide), vérification du certificat serveur désactivée sans CA. Plus strict possible plus tard avec une option explicite (`dbsslverify`).
- Poussée sur le fork le 2026-12-16 (d52e4e6169) pour une PR de pré-revue ouverte par Johan.

**Why:** étape prévue après DBAL, préalable aux autres plateformes (PostgreSQL).
**How to apply:** l'ancien chantier [[glpi-pdo-postgresql-project]] (abstraction maison) est largement obsolète ; y reprendre seulement ce qui sert. Le MariaDB local a dû charger ses tables de fuseaux horaires (fait par Johan) sinon DBTest échoue sur « Unknown time zone 'UTC' ».
