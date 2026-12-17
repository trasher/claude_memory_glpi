---
name: git-identity
description: "Identité git de Johan — adresse Teclib sur GLPI, adresse perso ailleurs ; config à vérifier sur une nouvelle machine"
metadata:
  node_type: memory
  type: user
  originSessionId: 9fb166fe-666e-48b9-ae1f-d7cf7c6b1dae
  modified: 2026-12-16T10:44:45.562Z
---

Sur le dépôt GLPI, les commits de Johan sont signés `jcwiklinski@teclib.com` ; partout ailleurs, `johan@x-tnd.be` (nom : Johan Cwiklinski).

Sur tantale, `~/.gitconfig` (global, adresse perso) et `.git/config` du dépôt `/var/www/webapps/glpi` (local, adresse Teclib, partagé par toutes ses worktrees) ont été créés le 2026-12-16 : sans config, git avait signé `trasher@tantale.lan`.

**How to apply:** sur une nouvelle machine ou un nouveau clone, vérifier `git config user.email` avant de commiter.
