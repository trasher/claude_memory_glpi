---
name: glpi-release-archive-size
description: "Archive de release/nightly GLPI > 100 Mo — branches 11.0 et 12.0 reduce-release-archive-size (cronos), xz retenu, pièges min/non-min"
metadata:
  node_type: memory
  type: project
  originSessionId: 78340cbf-183c-4a87-9d8a-51f23973b3f5
  modified: 2026-12-10T07:58:58.921Z
---

Nightlies 12.0/bf et main en échec : le push de `glpi/<ver>.tar.gz` vers glpi-project.github.io est refusé par GitHub (fichier > 100 Mo, ~110-112 Mo en déc. 2026). Ce n'est pas la limite des artefacts.

Branches locales sur cronos, non poussées :
- `11.0/reduce-release-archive-size` (août 2026), première version, contenant le défaut décrit plus bas.
- `12.0/reduce-release-archive-size` (2026-12-10), reprise pour la v12, demandée par Johan : source maps, `.po` tronqués, polices tc-lib-pdf-font (freefont + dejavu condensed/extralight), pas de minification des chunks/workers/modules ES → 71,2 Mo en tgz (suffit pour la limite de 100 Mo).
- `12.0/release-archive-xz` (2026-12-10) : le commit `.tar.xz` seul, séparé à la demande de Johan (45,6 Mo combiné au nettoyage). Le workflow nightly y accepte aussi `.tgz`, car la matrice construit encore 11.0.

Johan considère que la seule solution valable est le `.tar.xz` (gain de ~35 %).

Pièges trouvés en v12 (et présents dans le commit v11 « min/non-min ») :
- `Html::getMiniFile()` cherche le `.min` dans `GLPI_ROOT/lib/...` au lieu de `public/lib/...` : il ne trouve jamais rien, donc `Html::script()`/`css()` servent toujours le non-min (swagger-ui, cropper, cytoscape).
- `FrontEndAssetsExtension::jsPath()`/`cssPath()` en mode debug renvoient le non-min sans vérifier qu'il existe.
→ supprimer les non-minifiés de `public/lib` casse ces pages tant que ces deux points ne sont pas corrigés. Le 1er est corrigé sur la branche locale `11.0/fix-getminifile-public-dir` (2026-12-10) ; le 2e reste à faire avec la suppression.

Unifont : Johan veut la garder (décision du 2026-12-10).

Webpack émet aussi des workers Monaco nommés par hash hex (ex. `d015c573070cb87a6343.js`).

Hors sujet, mais repéré : `SourceCodeIntegrityChecker::getGLPIRelease()` écrit la réponse JSON de l'API dans le fichier d'archive (le `$client->get($url)` est ignoré).

**Why:** la session d'analyse du 2026-11-26 avait refait le chiffrage sans retrouver la branche v11.
**How to apply:** repartir de ces branches ; voir [[glpi-merge-up-flow]], [[glpi-pull-request-target-default-branch]].
