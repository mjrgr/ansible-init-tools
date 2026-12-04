# CLAUDE.md — ansible-init-tools

Bootstrap d'un poste Debian/Ubuntu, Fedora/RHEL ou WSL (x86_64/aarch64) : `scripts/bootstrap.sh` ne pose que le binaire mise
pinné (sudo) ; **tout le reste est déclaré dans `mise/config.toml`** et appliqué par `mise bootstrap` dans un ordre fixe —
`[bootstrap.packages]` + sources apt / COPR dnf (sudo), `[bootstrap.files]` (`/etc/containers`), `[bootstrap.repos]` (oh-my-zsh
et plugins), `[dotfiles]` (symlinks vers le repo), `[bootstrap.user]` (login shell), `[tools]` pinnés par `mise.lock`, puis la
**tâche fichier `bootstrap`** (`mise/tasks/bootstrap`, exécutée en dernier par `mise bootstrap`) pour ce qui ne se déclare pas :
seeds `*.local`, Nerd Font, thèmes btop, fzf-git, hooks Claude (`claude-settings.py`), plugins/skill herdr, `chsh` via sudo,
unit herd-publish. Premier run = `make setup` (prérequis `git make`). Plus aucun Ansible ; `MIGRATION.md` pour un poste provisionné
par l'ancien setup.

## Layout (non évident)

- `mise/config.toml` : config **globale** — l'entrée `[dotfiles]` `~/.config/mise` → `mise/` (posée par `make setup` avant même
  `mise bootstrap`), donc `[tools]`, `[env]` et les tâches s'appliquent partout. Depuis le clone sans ce lien, c'est une config projet
  (`mise trust` requis) et les chemins de locks diffèrent (voir Pièges).
- `mise/config.server.toml` : profil headless (`env = ["server"]` dans `~/.config/mise/miserc.local.toml`, gitignoré). Redéclare
  chaque paquet GUI avec `env = "desktop"` (jamais sélectionné) : apt n'a pas de `state = "absent"`, une clé identique dans le
  fichier d'env remplace celle de base. Exporte `BOOTSTRAP_PROFILE=server` (garde touchegg dans la tâche). Nouveau paquet GUI →
  aussi ici. Les sources apt restent posées (pas de condition côté mise). Banc : `MISE_ENV=server make test`.
- `mise/mise.lock` : URLs + sha256 par outil pour `linux-x64` et `linux-arm64` (`lockfile_platforms`). Jamais édité à la main :
  `make lock` ; `make lock-audit` (offline) exige les deux plateformes avec digest (sha256, ou sha512 que `mise upgrade --bump` écrit pour
  la plateforme native), sauf backends `core:`/`cargo:` (rustup/cargo vérifient).
- `[tool_alias]` : noms courts pour les outils hors registry (`github:`) ou réassignés (`helmfile`, `neovim`). Deux outils d'une même
  release (kwok / kwokctl) = alias + `matching_regex` ; jamais `asset_pattern` templaté (le lock
  fige l'asset rendu sur l'hôte, donc amd64 pour arm64).
- Plugins kubectl sans krew : `kubectl-<nom>` sur PATH suffit (`kubectl-cnpg`, `krelay` → `kubectl-relay`, `kubectl-whoami` ;
  `stern` seul). `access-matrix` (rakkess) abandonné : v0.5.1 sans asset, v0.5.0 sans arm64 → le lock 2 plateformes refuse.
- `pypi:` (openstackclient) et `npm:` (ccstatusline, cloudcli…) : pas d'URL par plateforme, mise écrit un lock uv / « aube » (hash de
  chaque paquet) sous `mise/locks/`, référencé par digest dans `mise.lock` (versionné) ; `python` en outil mise pour que pypi résolve le graphe.
- aqua d'abord (URL de release directe, checksums/cosign/SLSA du registry) ; `github:` seulement sans entrée registry — il passe par
  `api.github.com` (quota anonyme 60/h) → `MISE_GITHUB_TOKEN` en CI et derrière un proxy partagé.
- `mise/tasks/` : file tasks auto-découvertes (`bootstrap`, `check`, `rollback`). Chaque script source `scripts/lib/dotfiles.sh`
  (`REPO` via `readlink -f $0`, `link_dotfile`, `copy_template`, `fetch_if_changed`, `changed` = seul signal de changement).
  cwd d'une tâche = `$HOME` (config root global), pas le repo. `mise bootstrap --skip services,user` en conteneur (pas de manager
  systemd ; `[bootstrap.user]` lance `chsh` sans sudo et demande un mot de passe — la tâche le refait via `sudo -n`).
- `[dotfiles]` : sources relatives à `mise/` (`../dotfiles/...`), mode `symlink` ; mise **refuse** d'écraser un vrai fichier
  (`--force-dotfiles`, sans backup). `~/.config/mise` est une entrée comme les autres (source `.`).
- `scripts/lib/claude-settings.py` : merge/strip des hooks et chaînage statusLine dans `~/.claude/settings.json` (fichier de l'utilisateur,
  jamais templaté). Par event, seule l'entrée dont la commande contient le basename du script est à nous (`is_ours`) : les autres
  (herdr, context-mode…) restent, à l'enregistrement comme au rollback ; un fichier déjà à jour ressort identique. `scripts/uninstall-ansible.sh`, `scripts/cleanup-legacy.sh` : dry-run par défaut, `--yes` pour appliquer.
- `dotfiles/` : sources versionnées, liées (pas copiées) dans `$HOME`. `*.local` gitignorés, seuls les `*.local.example` sont versionnés.
  `.zshenv` met les shims mise sur PATH (shells non interactifs : MCP, `wsl.exe -- herdr`, unit systemd) ; `.zshrc` active mise **avant**
  OMZ, car tous les `command -v` qui suivent en dépendent. `~/bin`, `~/.local/bin`, `~/go/bin` et `GOPATH` viennent de `[env]`
  (`_.path`, placé **devant** les outils mise : `~/.cargo/bin` n'y va pas, `.zshenv` source `~/.cargo/env`).
- `mise/tasks/rollback` : unit → hooks Claude (`EVENTS` de `claude-settings.py`) → thèmes btop → `mise dot unapply --yes`.
- `test/` : `run.sh` (banc conteneur, repo monté `:ro` puis copié ; `BASE_IMAGE=ubuntu:22.04|fedora:43`), `Dockerfile` (sudo + git +
  user, le bootstrap fait le reste), `lock-audit.py`.

## Commandes

```bash
make lint                 # shellcheck + yamllint + parse config mise + lock-audit
make setup                # premier run : binaire mise (sudo) + trust + lien ~/.config/mise + `mise bootstrap --yes`
make bootstrap            # mise bootstrap --yes (ARGS="--dry-run" | "--only packages" | "--skip tools") = mise run setup
make install | bump       # mise run install (depuis le lock) | mise run bump = mise upgrade --bump (réécrit config + lock, installe)
make upgrade              # mise bootstrap packages upgrade (sudo, paquets déclarés seulement) + bump + check = mise run upgrade
make check                # mise run check : chaque outil répond, lock-audit, mise doctor sans problème, unit herd-publish active
make bump-mise            # pin mise (version + sha256 x64/arm64) dans scripts/bootstrap.sh → latest (VERSION=vX pour choisir), puis scripts/bootstrap.sh
make dotfiles | rollback  # mise dot apply + mise run bootstrap | mise run rollback
mise bootstrap status | --dry-run                # état par partie | ce qui bougerait
mise install kubectl helm                        # deux outils
make test                 # `mise bootstrap --skip services,user,tools` x2 en conteneur ; 2e run = rien d'appliqué ni de "changed:"
make test-clis            # packages + mise run install x2 + `mise bootstrap packages upgrade` (ne doit rien remonter) ;
                          # puis `mise run check` (CHECK_VERBOSE=1) ; lock inchangé
make test-rollback | test-wezterm | shell
make lock | lock-audit    # régénère mise.lock | audit offline
make drift                # mise outdated
make scan | hooks         # gitleaks (image pinnée par digest) ; hooks = core.hooksPath .githooks
```

`mise run` installe les outils manquants avant d'exécuter une tâche : `make test` installe donc aussi les 72 outils
(`MISE_TASK_RUN_AUTO_INSTALL=false` pour l'éviter, comme le job `pin-bump`).

Pas de `--check` : valider en conteneur. `mise lock` et `mise install` ont besoin du réseau ; `mise.lock` doit être en 0644 (mise
l'écrit en 0600, le conteneur ne le lirait pas).

## Conventions

- Pins concrets partout ; `claude = "latest"` est l'exception (figé par le lock, `mise upgrade claude`).
- Une tâche imprime `changed: …` pour chaque action réelle et rien sinon — c'est l'assertion d'idempotence du banc.
- Outil qui a besoin d'un paquet système (linker, lib) → `[bootstrap.packages]` (`apt:` **et** `dnf:`, noms réels de paquets, pas
  des provides : `wget2-wget`, `util-linux`), jamais dans `[tools]`.
- `command-instead-of-shell`-like : tout `curl` passe par `fetch_if_changed` ou vérifie un sha256 ; pas de `curl | sh` non pinné sauf
  l'installeur oh-my-zsh (comportement historique, `creates`-guardé).
- yamllint ne couvre plus que `.github/` (`truthy.check-keys: false` pour `on:`).

## Ajouter un outil

1. Entrée dans `[tools]` de `mise/config.toml` (`mise ls-remote <tool>` pour la version ; registry = `mise registry | grep`). Hors registry :
   alias `github:owner/repo` + `matching_regex` couvrant amd64 **et** arm64.
2. `make lock` puis `make lock-audit` et `make lint`.
3. `make test-clis` (ou `mise install <tool>` + `<tool> --version` sur les deux archs en CI).
4. Table « Included CLIs » du README ; `scripts/cleanup-legacy.sh` si l'outil avait une copie Ansible sous `/usr/local/bin`.

## Ajouter un dotfile

Source sous `dotfiles/<groupe>/`, une entrée `[dotfiles]` dans `mise/config.toml` (`"~/cible" = { source = "../dotfiles/...", mode =
"symlink" }`) ; mise crée les répertoires parents et `mise dot unapply` défait l'entrée. Ce qui n'est pas un symlink (fichier
téléchargé, merge JSON, lien vers un outil mise) va dans `mise/tasks/bootstrap`, avec son retrait dans `rollback`. Nouvel event de hook
Claude → `EVENTS` + `hooks_for` dans `claude-settings.py`.

## CI (`.github/workflows/ci.yml`)

push `main`, PR, `workflow_dispatch`, cron lundi 06:17 UTC. Actions pinnées par SHA (Dependabot `github-actions` uniquement).
`MISE_GITHUB_TOKEN: ${{ github.token }}` global. Jobs : `lint`, `secrets` (gitleaks historique), `dotfiles`/`rollback`/`clis`
(ubuntu 22.04, 26.04, fedora 43, 26.04 arm64), `wezterm-config`. Hors gate : `lock-drift` (cron/dispatch : `mise lock` puis
`git diff --exit-code`) et `pin-bump` (cron/dispatch depuis `main` seulement : `mise run bump`, branche `bump/pins` force-pushée,
PR unique créée/éditée, CI dispatchée dessus car un push au token du workflow ne déclenche pas `pull_request` ; fermée quand plus rien
ne bouge). Prérequis repo : Settings → Actions → « Allow GitHub Actions to create and approve pull requests », sinon
`gh pr create` échoue (`not permitted to create or approve pull requests`).

## Pièges

- Les locks uv/aube sont écrits sous `locks/` quand `mise/` est la config **globale** (`~/.config/mise` → repo) et sous `.mise/locks/`
  quand c'est une config projet, chemins inscrits dans `mise.lock` : banc et jobs CI créent le symlink avant toute commande mise.
- Lock généré sur un hôte : `mise lock` résout **toutes** les plateformes de `lockfile_platforms` ; un `matching_regex` qui n'en couvre
  qu'une fait échouer le lock entier.
- GitHub 500/403 transitoires sur `mise lock` : relancer (403 = quota API → token).
- `mise upgrade --bump` réécrit `config.toml` **avant** le lock : s'il échoue sur un outil, les autres pins sont bumpés sans lock
  (lock-audit le signale) → `make lock` puis `make test-clis`. Sur l'hôte migré, `~/.config/mise` → repo = config globale :
  `make lock` passe `--global` tout seul.
- `mise bootstrap` exécute **la tâche nommée `bootstrap`** en fin de run : ne pas y mettre autre chose que le « finish » idempotent.
  Le fichier dnf `vscode.repo` et le debconf apt passent par le hook `pre-packages` (un `[bootstrap.files]` s'appliquerait sur
  toutes les distros et casserait sur apt : parent `/etc/yum.repos.d` absent).
- `aqua.baked_registry = true` : mise embarque le registry aqua de sa date de build. Un fix registry plus récent (vu : kyverno 1.20.0,
  nouveau workflow signataire, cosign refuse au lock) n'est visible qu'avec une mise buildée après → `make bump-mise` puis
  `make bootstrap`. Sinon l'outil va dans `BUMP_EXCLUDE` (`env` de `[tasks.bump]`, seul endroit) le temps que mise suive.
- Le backend d'un outil installé est figé dans `installs/<tool>/.mise.backend.toml` : changer l'alias puis `make lock` met le lock à
  jour, mais `mise install` garde le dossier existant → `mise uninstall --all <tool> && mise install <tool>` (codex `github:` → `aqua:`,
  2026-11-24 ; `aqua:openai/codex` = codex + codex-code-mode-host + codex-exec-server). Un lock qui 404 sur l'autre plateforme (vu
  codex 0.170.0) vient de mise-versions pas encore à jour pour ce tag, pas de la version de mise : réessayer au bump suivant.
- `sudo mise …` (self-update, install) : sudo nu perd le proxy → timeouts sur mise.jdx.dev/GitHub. mise n'est jamais mis à jour par
  `self-update` : c'est le pin de `scripts/bootstrap.sh` qui compte, et ce script porte le proxy à travers `sudo env`.
- `mise run` cwd = `$HOME` : chemins relatifs interdits dans les tâches, tout passe par `$REPO`/`$DOTFILES`.
- Les outils sont par utilisateur : `sudo kubectl` ne les voit pas (`sudo env "PATH=$PATH" …`).
- WSL : `~/.kube` peut être un drvfs (chmod → EPERM) ; ne jamais réimposer un `mode` sur un répertoire existant. Unit systemd user
  → `systemd=true` dans `/etc/wsl.conf`.
- Les démons (podman…) sont installés, jamais démarrés ni activés.
- Ubuntu 22.04 (glibc 2.35) est la plus vieille cible : un binaire qui ne tourne pas dessus casse `test-clis`.
