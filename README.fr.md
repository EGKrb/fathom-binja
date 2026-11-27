# fathom-binja : Binary Ninja et le débogueur Fathom côte à côte

[![CI](https://github.com/EGKrb/fathom-binja/actions/workflows/ci.yml/badge.svg)](https://github.com/EGKrb/fathom-binja/actions/workflows/ci.yml)
[![Licence](https://img.shields.io/badge/licence-GPL--3.0-blue)](LICENSE)

*[English](README.md) · Français*

Un plugin [Binary Ninja](https://binary.ninja), `fathom_binja`, qui synchronise Binary Ninja avec [Fathom](https://github.com/EGKrb/Fathom) (un débogueur basé sur x64dbg) : la vue suit le programme débogué, les points d'arrêt et « exécuter jusqu'ici » se posent depuis Binary Ninja, et les traces enregistrées par Fathom sont surlignées.

Ce dépôt est le dossier `binja` de Fathom, seul. Il est développé dans Fathom, qui a aussi la commande `binja` (plus bas).

## Le plugin `fathom_binja` (éditions payantes : Personal, Commercial...)

L'édition Free de Binary Ninja n'exécute aucun plugin et n'a pas d'API ; avec une autre édition, le plugin parle à Fathom par [pybridge](https://github.com/EGKrb/pybridge). Dans Fathom, `pybridge.start` (pybridge écoute sur 127.0.0.1:27041) ; dans Binary Ninja, menu **Plugins > Fathom** :

| Commande | |
| --- | --- |
| Connect | trouve le module de la vue dans le programme débogué (même nom de fichier) et fait correspondre les adresses de la vue à celles du programme (le module peut être chargé ailleurs) |
| Follow the debugger | la vue suit le pointeur d'instruction du programme débogué, à chaque arrêt (à nouveau : arrête de suivre) |
| Show in Fathom | le désassemblage de Fathom va à l'adresse sélectionnée |
| Set / Delete breakpoint | à l'adresse sélectionnée |
| Run to here | le programme débogué s'exécute jusqu'à l'adresse sélectionnée |
| Import a trace | une trace exportée par Fathom (`TraceExport`, json) : les instructions exécutées sont surlignées, avec une étiquette donnant le nombre de fois |

**Installation** : téléchargez `fathom_binja.zip` depuis la [dernière release](https://github.com/EGKrb/fathom-binja/releases/latest) (le plugin avec le client Python de pybridge, `x64dbg_bridge.py`, déjà dedans) et extrayez le dossier `fathom_binja` dans `%APPDATA%\Binary Ninja\plugins`. Depuis ce dépôt, copiez `x64dbg_bridge.py` de [pybridge](https://github.com/EGKrb/pybridge) (`python\x64dbg_bridge.py`) dans `fathom_binja`, ou donnez son dossier dans `FATHOM_PYBRIDGE`. pybridge sert un client à la fois.

## La commande `binja` de Fathom (toutes les éditions, Free comprise)

```
binja                      // le module de la sélection (sinon cip)
binja mymodule.decrypt     // le module qui contient cette adresse, ouvert à celle-ci
```

Fathom lit le module **en mémoire** (décompressé ou patché tel qu'il est, à son adresse de chargement), l'écrit en fichier PE (`%TEMP%\Fathom\binja\<module>_<base>\`) et l'ouvre dans Binary Ninja à l'adresse, par l'URL `binaryninja:` de Binary Ninja (qui demande confirmation). L'image étant à son adresse de chargement, les adresses sont celles du programme débogué. Binary Ninja est cherché dans `%LOCALAPPDATA%\Programs\Vector35\BinaryNinja` (installation par utilisateur) et `%ProgramFiles%\Vector35\BinaryNinja` ; `FATHOM_BINARYNINJA` donne un autre `binaryninja.exe` (ou son dossier). `$result` = l'identifiant du processus de Binary Ninja.

## Tests

- [`tests/test_sync_offline.py`](tests/test_sync_offline.py) (la CI) : `sync.py` face à un débogueur de substitution : correspondance des adresses, commandes envoyées, suivi, traces, `plugin.json`.
- [`tests/test_binja.py`](tests/test_binja.py) : la même chose face à un vrai Fathom (headless, pybridge), et le plugin lui-même (`__init__.py`) chargé avec un module `binaryninja` de substitution : `python tests/test_binja.py --release <dossier d'une release de Fathom> --target <un programme de test>`, avec `FATHOM_PYBRIDGE` sur le dossier `python` de pybridge hors du dépôt de Fathom.
- Dans Fathom, [`extracmds/tests/test_tools.py`](https://github.com/EGKrb/Fathom/blob/main/extracmds/tests/test_tools.py) lance la commande `binja` avec un Binary Ninja de substitution qui reçoit l'URL.

## Licence

GPL-3.0-or-later ([`LICENSE`](LICENSE)), comme Fathom. Binary Ninja est un produit commercial de Vector 35, qui ne fait pas partie de ce dépôt.
