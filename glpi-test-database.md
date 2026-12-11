---
name: glpi-test-database
description: Base MySQL et configuration à utiliser pour lancer la suite PHPUnit de GLPI
metadata:
  node_type: memory
  type: project
  originSessionId: 480bac13-2fe3-493f-b485-81358ee965dd
  modified: 2026-12-11T11:14:47.603Z
---

La base `glpi_claude` est celle mise à disposition pour lancer les tests GLPI. Les identifiants
MySQL sont à reprendre du `tests/config/config_db.php` d'un checkout déjà configuré (par exemple
`/var/www/webapps/glpi`) ; attention, le mot de passe y est écrit sous forme URL-encodée et doit
être décodé pour être utilisé en ligne de commande.

Dans un worktree neuf, `tests/config/` est vide (gitignoré) et la suite s'arrête sur
« Configuration file for tests not found ». Installation :

```
php bin/console tools:locales:compile   # sinon l'install échoue sur locales/en_GB.mo manquant
php bin/console database:install -r -f --db-host=localhost --db-name=glpi_claude \
    --db-user=glpi --db-password=<mot de passe> --no-interaction --no-telemetry --env=testing
```

Échecs pré-existants sans rapport avec le code testé, sur numaios : les 5 assertions
de `UserTest::test*PdfFont*` / `testPdffontPreference` (polices PDF absentes) et 2 tests LDAP
sautés (extension `php-ldap` non installée). Voir [[glpi-checkout-location]].

Sur cronos, `glpi_claude` n'existe pas et l'utilisateur MySQL `glpi` ne peut pas la créer (erreur 1044, constaté le 2026-11-26) : demander une base à Johan plutôt que réinstaller une base partagée avec d'autres worktrees.

Sur cronos, `tests/config/config_db.php` pointe sur `glpi_atoum`, qui suit la 12.0. Pour une branche 11.0, Johan a accepté le 2026-12-11 qu'on utilise `glpi_26252_tests` (base 11.0, mise à jour en 11.0.15-dev) : sauvegarder la config, changer `dbdefault`, lancer `database:update --env=testing`, puis restaurer `glpi_atoum`. Demander avant chaque mise à jour de schéma.
