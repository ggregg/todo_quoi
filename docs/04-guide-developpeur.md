# Guide du développeur — installer, lancer, tester, faire évoluer TodoQuoi

> Public : développeur qui reprend le projet (profil visé : senior TS/Vue, débutant Rust).
> Ce guide est **tenu à jour à chaque incrément** (règle du `CLAUDE.md`).
> Le *quoi* est dans [`01`](01-specification-fonctionnelle.md), le *pourquoi* dans
> [`02`](02-architecture.md) et les [ADR](adr/README.md), le Rust utile dans [`03`](03-guide-rust-pour-dev-ts.md).

## Sommaire
1. [Installer l'environnement](#1-installer-lenvironnement)
2. [Lancer l'application](#2-lancer-lapplication)
3. [Construire et installer l'application](#3-construire-et-installer-lapplication)
4. [Tester et vérifier](#4-tester-et-vérifier)
5. [Se repérer dans le code](#5-se-repérer-dans-le-code)
6. [Parcours d'une action de bout en bout](#6-parcours-dune-action-de-bout-en-bout)
7. [Recettes : faire évoluer le code](#7-recettes--faire-évoluer-le-code)
8. [Déboguer](#8-déboguer)
9. [Définition de « terminé » et flux Git](#9-définition-de--terminé--et-flux-git)
10. [Problèmes connus](#10-problèmes-connus)

---

## 1. Installer l'environnement

### Outils requis

| Outil | Version | Rôle |
|---|---|---|
| Rust (`rustup`, `cargo`) | ≥ 1.90 (édition 2024, cf. `Cargo.toml`) | Cœur, adaptateurs, coquille Tauri |
| Node.js | ≥ 22 LTS | Outillage du front (Vite, vitest) — **pas** utilisé à l'exécution |
| pnpm | 12.x (épinglé par `packageManager` dans `package.json`) | Paquets du front, scripts |
| macOS : Xcode Command Line Tools | — | Compilateur C, SDK, WebKit |
| Windows : Visual Studio Build Tools (charge « Développement Desktop en C++ ») | 2022 ou + | Compilateur MSVC, SDK Windows |
| Windows : WebView2 | — | Moteur web de l'app ; déjà présent sur Windows 11 |

Aucun outil global supplémentaire (pas de `tauri-cli` global : il est en dépendance de dev du dépôt).

### macOS

```bash
xcode-select --install
```
```bash
brew install pnpm node
```
Rust par l'installeur officiel `rustup` (la formule Homebrew `rustup` est *keg-only* et demande de
régler le `PATH` à la main) :
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### Windows (PowerShell)

```powershell
winget install Rustlang.Rustup OpenJS.NodeJS.LTS pnpm.pnpm
```
```powershell
winget install Microsoft.VisualStudio.2022.BuildTools --override "--add Microsoft.VisualStudio.Workload.VCTools --includeRecommended --passive"
```
Rouvrir le terminal, puis `rustup default stable`.

### Récupérer le projet

```bash
git clone <url-du-depot> TodoQuoi && cd TodoQuoi
```
```bash
pnpm install
```
Le premier `pnpm dev` ou `cargo build` télécharge et compile les crates (plusieurs minutes) ; les suivants sont incrémentaux.

Vérifier que tout fonctionne : `cargo test --workspace && pnpm test` doivent être verts.

### Réglages d'éditeur conseillés
- **RustRover** ou **VS Code + rust-analyzer** pour le Rust ; **WebStorm** ou **VS Code + Vue (Official)** pour le front.
- Formatage à l'enregistrement : `rustfmt` (Rust), Prettier (front, config `ui/.prettierrc.json`).
- Fins de ligne : **LF** partout (imposé par `.gitattributes`). Sous Windows : `git config core.autocrlf false`.

---

## 2. Lancer l'application

| Besoin | Commande | Remarque |
|---|---|---|
| App complète (Rust + front, rechargement à chaud du front) | `pnpm dev` | Le Rust est recompilé et l'app relancée à chaque modification Rust |
| Front seul dans un navigateur, données fictives | `pnpm ui:dev` → <http://localhost:5173> | Aucune compilation Rust ; passerelles « en mémoire » |
  | Build de production | `pnpm build` | Binaire `target/release/todoquoi(.exe)`, paquets dans `target/release/bundle/` (installeurs : I7) |
| Build de production, binaire seul | `pnpm tauri build --no-bundle` | Pas d'empaquetage : rien à télécharger (cf. NSIS, §3) |
| Doc du code Rust | `cargo doc --workspace --no-deps --open` | Générée depuis les `//!` et `///` |

### Bases de données
Ordre de priorité : variable `TODOQUOI_DATA_DIR` (une seule base), puis les bases ajoutées dans
l'app (`⌘,` / `Ctrl+,` ou « + » du bandeau, enregistrées dans `settings.json` du dossier de
configuration de l'app), sinon un dossier **local** à l'appareil (`<données locales de l'app>/fr.todoquoi.desktop/espace-local`). Pour essayer
sans toucher au réglage :

macOS / Linux :
```bash
TODOQUOI_DATA_DIR="$HOME/tmp/todoquoi-essai" pnpm dev
```
Windows (PowerShell) :
```powershell
$env:TODOQUOI_DATA_DIR="$env:USERPROFILE\tmp\todoquoi-essai"; pnpm dev
```
**Développer sur un dossier jetable**, jamais sur le dossier réel du drive. Le format des fichiers est
décrit dans `02-architecture.md` §4 ; on peut les ouvrir dans n'importe quel éditeur.

### Coffre et tâches chiffrées (I6, ADR-0010)
- Un coffre **par base**, créé au premier clic sur 🔒 (panneau de détail) ; cadenas sur la pastille
  de la base pour verrouiller / déverrouiller. En développement, utiliser un mot de passe jetable
  sur un dossier jetable (`TODOQUOI_DATA_DIR`) : **un mot de passe perdu rend les notes
  chiffrées irrécupérables**, y compris pour nous.
- Le coffre est décrit dans `manifest.json` (`vault`) ; une tâche chiffrée garde son fichier
  `tasks/<id>.md` : tout l'en-tête en clair (titre compris), seule la note est chiffrée (format :
  architecture §4.2).
- « Se souvenir sur cet appareil » range la clé dans le Trousseau macOS / Gestionnaire
  d'identification Windows (service `TodoQuoi`, compte `vault-<key_id>`) — **pas en
  développement**, sauf `TODOQUOI_KEYCHAIN=1` (voir Problèmes connus). Pour l'oublier :
  déverrouiller en décochant la case, ou supprimer l'entrée dans Trousseaux d'accès / Gestionnaire
  d'identification.
- **Médias d'une note chiffrée** : chiffrés aussi, nommés `media/<empreinte>.<ext>.tqe` (empreinte
  HMAC avec la clé du coffre). Chiffrer / déchiffrer une tâche renomme ses médias et efface les
  anciennes copies que plus aucune note ne cite. Ouvrir une pièce jointe chiffrée passe par une
  copie déchiffrée dans `$TMPDIR/todoquoi-ouverts/` (macOS) ou `%TEMP%\todoquoi-ouverts\`
  (Windows), effacée au verrouillage d'un coffre et au lancement suivant.
- **Verrouillage automatique** : 15 min sans activité par défaut, réglable dans la fenêtre
  « Bases » (`vaultAutoLockMinutes` dans `settings.json` de l'appareil, `0` = jamais). Minuteur
  Rust (`src-tauri/src/auto_lock.rs`, toutes les 20 s) ; l'interface signale frappes et clics
  (`vault_activity`, au plus toutes les 30 s par fenêtre). Les coffres gardés dans le trousseau
  ne se verrouillent pas seuls. Pour l'essayer vite : choisir 5 min.
- **Changer le mot de passe** : menu de la pastille de la base (« ⋯ » ou clic droit). Seule
  l'enveloppe de la clé change dans `manifest.json`.
- Les fenêtres de tâche détachées ont les mêmes boutons de coffre ; toutes les fenêtres suivent
  l'état des coffres par l'événement `vaults-changed`.
- Navigateur (`pnpm ui:dev`) : coffre **simulé** (`InMemoryVaultGateway`), rien n'est chiffré.

### Archives (I8, ADR-0015)
- Bouton **Archiver** (boîte) dans l'en-tête du panneau de détail et des fenêtres de tâche :
  archive la tâche et ses sous-tâches actives. S'il reste des tâches ouvertes, le cœur les compte
  (`get_archive_impact`) et l'interface demande confirmation ; ensuite, toast « Annuler » (8 s),
  qui restaure (`unarchive_tasks`).
- Bouton **Archives** de la barre de liste (à côté de « Toutes / Ouvertes / Terminées ») :
  `list_tasks` reçoit `archives: 'shown'` et les archives apparaissent à leur place, grisées.
  Choix mémorisé dans le stockage local de la webview (clé `todoquoi.archives`, comme
  `todoquoi.expanded`) ; pour repartir de zéro en développement : `localStorage.removeItem(
  'todoquoi.archives')` dans la console de la webview.
- Une archive ouverte est en **lecture seule** : bandeau « Restaurer » (`unarchive_tasks`),
  corbeille possible (R17, avec ses sous-tâches archivées). L'interface refuse les modifications
  avec un message (`useTaskTree`, `useTaskDetail`) ; le cœur les refuse de toute façon (une archive
  est introuvable parmi les tâches actives).
- **Sélection multiple** (spec §5.5) : `Maj+↑/↓`, `Maj+clic`, `Mod+clic` dans la liste, puis
  `Mod+Maj+A`, `Suppr` ou la barre de sélection (`SelectionBar.vue`). Les commandes prennent
  toujours une liste d'identifiants, même pour une seule tâche : `archive_tasks`,
  `unarchive_tasks`, `get_archive_impact`, `delete_tasks`, `restore_tasks`
  (`invoke('archive_tasks', { taskIds: [...] })`). L'état de la sélection vit dans
  `ui/src/application/treeSelection.ts` (affichage seulement) ; ce que fait le groupe est décidé
  par `tq_domain::rules::group` (ancêtres d'abord, chaque tâche une fois, une seule date).
- **Recherche** : avec « Archives » activé, `search_tasks` reçoit `archives: 'shown'` et les
  résultats archivés portent `archived: true`. Les archives entrent dans l'index quand `archive/`
  est lu (`load_archived` : bouton « Archives », restauration, purge…) : juste après le démarrage,
  bouton relâché, l'index n'en contient pas encore — c'est voulu, elles ne sont pas cherchées.
  Une archive chiffrée n'est trouvée que par son titre et ses étiquettes.
- Sur disque : `<base>/archive/<id>.md`, même format avec `archived_at`. Le dossier fait foi :
  un fichier rangé à la main dans `archive/` est archivé, un fichier ressorti dans `tasks/` est
  actif.
- Le **premier archivage** d'une base passe `schema_version` de `manifest.json` à 3 : une build
  plus ancienne refuse ensuite cette base. Archiver dans un dossier jetable en développement, et
  mettre l'app à jour sur tous les appareils avant d'archiver dans une base partagée.
- Simuler un doublon de synchronisation (R18) : copier un fichier de `tasks/` dans `archive/`
  en y ajoutant `archived_at`, puis agir dans la liste. La version la plus récente reste, l'autre
  va dans `.conflicts/`, sauf si elle ne diffère que par l'archivage.

### Réglages de l'appareil (I7, spec §5.7)
- Fenêtre **Réglages** (`⌘/Ctrl+,`, bouton ⚙ de la barre haute, ou « Gérer les bases ») : bases,
  thème, langue, verrouillage automatique des coffres, durée de la corbeille, compression des
  images, nom de l'appareil.
- Tout est dans `settings.json` du dossier de configuration de l'app (`app_config_dir` :
  `~/Library/Application Support/fr.todoquoi.desktop/` sous macOS,
  `%APPDATA%\fr.todoquoi.desktop\` sous Windows), **sauf le thème**, gardé dans le stockage local de la
  webview (il doit être posé avant le premier affichage ; commun à toutes les fenêtres).
- Nom de l'appareil : celui de la machine, enregistré au premier lancement (`device_name`). Le
  changer ou changer la durée de la corbeille reconstruit l'assemblage et recharge les fenêtres.

### Ce qui tourne à l'exécution
Seul le binaire Rust : il embarque le front compilé et le sert à sa webview. Node/Vite n'existent
qu'en développement (cf. `02-architecture.md` §1.1).

---

## 3. Construire et installer l'application

Version de production (optimisée, sans console de développement), **sans certificat de
développeur** (signature de code et notarisation hors périmètre V1, spec §2). Toutes les commandes
se lancent à la racine du dépôt.

### Étape 1 — Choisir le numéro de version (facultatif)
Le numéro est dans **trois** fichiers, à garder identiques :
`src-tauri/tauri.conf.json` (`"version"`, celui des installateurs), `Cargo.toml` racine
(`[workspace.package] version`) et `package.json` racine.

### Étape 2 — Construire
Vérifications d'abord (§4, « Vérifications obligatoires avant commit »), puis :

```bash
pnpm tauri build --bundles app,dmg
```

```bash
pnpm tauri build --bundles nsis
```

- La première commande (macOS) produit `target/release/bundle/macos/TodoQuoi.app` et
  `target/release/bundle/dmg/TodoQuoi_<version>_<arch>.dmg` (`aarch64` sur Mac Apple, `x64` sur
  Mac Intel). Compter environ une minute après une première compilation. Ne pas ouvrir le volume
  `dmg.*` dans le Finder pendant la construction (cf. Problèmes connus, `hdiutil`).
- Signature **ad hoc** (`bundle.macOS.signingIdentity: "-"`) : `codesign`, fourni avec macOS,
  signe tout le paquet sans certificat. Sans elle, seul le binaire porte la signature posée par
  l'éditeur de liens, et un autre Mac refuse l'app (« endommagée »). Le message
  `skipping app notarization` est normal. Vérifier :
  `codesign --verify --deep --strict target/release/bundle/macos/TodoQuoi.app` (rien n'est
  affiché si tout va bien).
- La seconde se lance **sous Windows** et produit l'installateur
  `target\release\bundle\nsis\TodoQuoi_<version>_x64-setup.exe` (NSIS, en français).
  **Modification Système** : au premier `build` sous Windows, l'outil de Tauri **télécharge NSIS**
  (dans `%LOCALAPPDATA%\tauri\NSIS`) pour fabriquer l'installateur.
- Pourquoi NSIS plutôt que `.msi` : installation **pour l'utilisateur seul**, sans droits
  administrateur, dans `%LOCALAPPDATA%\TodoQuoi` ; mise à jour en relançant simplement un
  installateur, même sans changer de numéro de version. Un `.msi` reste possible
  (`pnpm tauri build --bundles msi`, télécharge WiX ; installation pour toute la machine, avec
  droits administrateur, et mise à jour seulement si le numéro de version augmente).
- Les deux reconstruisent l'interface (`pnpm --filter ui build`) avant le binaire : rien à faire
  à la main. Pour repartir de zéro en cas de doute : `cargo clean --release` (efface
  `target/release`, la compilation suivante sera longue).

### Étape 3 — Installer (ou mettre à jour)
**macOS**
1. Quitter TodoQuoi s'il tourne (⌘Q).
2. Ouvrir le `.dmg` (double-clic), glisser **TodoQuoi** sur **Applications** ; s'il y est déjà,
   choisir **Remplacer**. Éjecter le disque ensuite.
3. Premier lancement :
   - sur le Mac qui l'a construite, rien à faire : le `.dmg` n'a pas été téléchargé, macOS ne le
     met pas en quarantaine ;
   - sur un autre Mac (`.dmg` copié par AirDrop, un drive, un navigateur), macOS bloque l'app
     (« Apple ne peut pas vérifier… »). Fermer le message, puis Réglages Système →
     Confidentialité et sécurité → « Ouvrir quand même » (depuis macOS 15, le clic droit →
     Ouvrir ne suffit plus). À refaire après chaque nouvelle installation.
4. Si un coffre est mémorisé (« Se souvenir sur cet appareil »), le Trousseau demande une fois
   l'autorisation après chaque mise à jour (la signature ad hoc change à chaque build) :
   mot de passe de session, puis **Toujours autoriser**.

**Windows**
1. Quitter TodoQuoi s'il tourne.
2. Double-cliquer sur `TodoQuoi_<version>_x64-setup.exe`. SmartScreen avertit (installateur non
   signé) : « Informations complémentaires » → « Exécuter quand même ». Pas de droits
   administrateur demandés.
3. Mise à jour : relancer le nouvel installateur ; il remplace la version en place (il propose de
   réinstaller si c'est le même numéro).
4. Désinstaller : Paramètres → Applications → TodoQuoi. **Ne pas cocher** « Supprimer les données
   de l'application » : elle effacerait aussi les réglages et la base locale de l'appareil
   (`espace-local`). Les bases sur un drive ne sont jamais touchées.

### Ce que l'installation garde
- **Les données ne bougent pas** : les bases sont dans leurs dossiers (drive ou local), les
  réglages dans `settings.json` (§2 « Réglages de l'appareil »). Désinstaller ne les efface pas.
- L'app installée et `pnpm dev` ont le **même identifiant** (`fr.todoquoi.desktop`) : ils partagent
  réglages et bases. Ne pas les lancer en même temps sur les mêmes bases.
- L'app installée utilise le **trousseau du système** (« Se souvenir sur cet appareil »), que
  `pnpm dev` n'utilise pas (cf. Problèmes connus).

### Ancien identifiant `fr.todoquoi.app` (avant l'I7)
L'identifiant est devenu `fr.todoquoi.desktop` (`.app` est l'extension des applications macOS,
Tauri le déconseille). Au premier lancement, l'app **copie** les dossiers de l'ancien identifiant
(réglages, base locale de l'appareil) et met à jour les chemins de `settings.json`
(`src-tauri/src/identifier_migration.rs`). L'ancien dossier reste, en secours : une fois la
nouvelle version vérifiée, il peut être supprimé à la main
(`~/Library/Application Support/fr.todoquoi.app` sous macOS ; `%APPDATA%\fr.todoquoi.app` et
`%LOCALAPPDATA%\fr.todoquoi.app` sous Windows). Le thème revient à « Système » (il était dans le
stockage de la webview, propre à l'identifiant). L'ancienne app installée (`TodoQuoi.app`) est
remplacée par la nouvelle au glisser dans Applications.

### Icône et compatibilité
- Icône : source `src-tauri/icons/source/app-icon.svg` ; après l'avoir modifiée,
  `pnpm tauri icon src-tauri/icons/source/app-icon.svg` régénère toutes les tailles (supprimer
  ensuite les dossiers `src-tauri/icons/android/` et `src-tauri/icons/ios/`, inutiles).
- macOS 12 minimum (`bundle.macOS.minimumSystemVersion`) : les couleurs du thème utilisent
  `light-dark()` (WebKit de Safari 17.5). Windows : WebView2 (installé avec Windows 11).

---

## 4. Tester et vérifier

### Où sont les tests

| Couche | Emplacement | Outil | Ce qu'on y teste |
|---|---|---|---|
| Domaine | `mod tests` en bas de chaque fichier de `crates/domain/src` | `cargo test` (tables de cas ; `proptest` écarté, §16 de l'archi) | Règles pures (R1–R18), invariants des types |
| Application | `crates/application/tests/use_cases.rs` | `cargo test` + fakes de `crates/testing` | Cas d'usage, sans disque ni horloge réelle |
| Contrat des ports | `crates/testing/src/contract.rs` | appelé par le fake **et** par l'adaptateur réel | Même garanties pour le faux et le vrai |
| Adaptateurs | `crates/adapters/*/tests/` | `cargo test` | Fichiers réels (dossier temporaire), corpus Markdown |
| Front | `ui/src/**/*.test.ts` | `vitest` | Composables, règles d'affichage, clavier |

### Commandes

| Commande | Effet |
|---|---|
| `cargo test --workspace` | Tous les tests Rust |
| `cargo test -p tq_domain` | Une crate (`tq_application`, `tq_adapter_fs_markdown`, `tq_adapter_note_markdown`…) |
| `cargo test -p tq_domain closure` | Les tests dont le nom contient `closure` |
| `cargo test -- --nocapture` | Affiche les `println!` des tests |
| `pnpm test` | Tests du front (une passe) |
| `pnpm --filter ui exec vitest` | Tests du front en mode surveillance |

### Vérifications obligatoires avant commit

```bash
cargo fmt --all --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test --workspace
```
```bash
pnpm lint && pnpm test
```
`pnpm lint` = `vue-tsc` (types) + ESLint + Prettier. Corriger automatiquement : `cargo fmt --all` et
`pnpm --filter ui lint:fix`.

Lints Rust notables (`Cargo.toml`, `clippy.toml`) : `unwrap_used` interdit, `too_many_lines` à 40,
`missing_docs`, `unsafe_code` interdit. Une exception se justifie par
`#[expect(clippy::…, reason = "…")]`, jamais par un `allow` silencieux.

---

## 5. Se repérer dans le code

```
crates/domain/               Règles métier pures : Task, TaskTree, rules/ (closure, hierarchy, trash), search/
crates/application/          ports/ (traits) + use_cases/ (un fichier par cas d'usage) + session, stamper, indexing
crates/testing/              Fakes des ports, TaskBuilder, contrats partagés
crates/adapters/system/      Horloge, UUID v7, nom de l'appareil
crates/adapters/fs_markdown/ Stockage : un fichier Markdown + TOML par tâche, médias (sha256)
crates/adapters/note_markdown/ Conversion note Markdown ⇄ document TipTap (ADR-0007), texte cherchable des notes
crates/adapters/memory_index/ Index de recherche en mémoire (port SearchIndex)
crates/adapters/multi_base/  Plusieurs bases vues comme une (composites, ADR-0009)
crates/adapters/crypto/      Coffre : Argon2id + XChaCha20-Poly1305 (ports VaultKeys, Cipher — ADR-0010)
crates/adapters/keyring/     Trousseau de l'OS (port KeyringStore : « Se souvenir sur cet appareil »)
src-tauri/                   Composition root (composition.rs), commandes, DTO, événements, protocole tq-media://
ui/src/domain/               Types TS miroirs des DTO
ui/src/ports/                Interfaces TaskGateway, MediaGateway, VaultGateway… (seul accès au cœur)
ui/src/infrastructure/       tauri/ (invoke) et in-memory/ (navigateur, tests)
ui/src/application/          Composables (useTaskTree, useStatusFlow…) : orchestration d'affichage
ui/src/presentation/         Composants Vue ; editor/ = éditeur TipTap et ses vues de nœuds
docs/                        Spec, architecture, guides, ADR
poc/                         POC I0 (archivés, ne pas faire évoluer)
```

Règle de dépendance (vérifiée par Cargo : une crate ne peut pas importer ce qu'elle ne déclare pas) :
`domain` ← `application` ← `adapters` ← `src-tauri`. Côté front : `presentation` → `application` → `ports` ← `infrastructure`.

Retrouver une notion Rust expliquée dans le code : `grep -rn "\[rust\]" crates src-tauri`.

---

## 6. Parcours d'une action de bout en bout

Exemple : **clore une tâche** (`Espace`), règles R1 et R2.

| # | Où | Rôle |
|---|---|---|
| 1 | `ui/src/application/keyboard.ts` | `Espace` → action `toggleDone` |
| 2 | `ui/src/application/useStatusFlow.ts` → `close()` | Demande l'impact (`getCloseImpact`) ; s'il reste des sous-tâches ouvertes, ouvre la boîte de confirmation (R2) |
| 3 | `ui/src/ports/TaskGateway.ts` → `closeTask()` | Le contrat ; le composable ne connaît que lui |
| 4 | `ui/src/infrastructure/tauri/TauriTaskGateway.ts` | `invoke('close_task', { taskId, scope })` |
| 5 | `src-tauri/src/commands/status.rs` → `close_task` | Traduit le DTO (`parse_task_id`, `CloseScopeDto → CloseScope`) et lance le cas d'usage dans un fil (`run`, `spawn_blocking`) |
| 6 | `crates/application/src/use_cases/close_task.rs` | Charge l'arbre (`TreeSession`), horodate (`Stamper`), clôt, calcule la proposition R1, enregistre, publie l'événement |
| 7 | `crates/domain/src/task.rs` → `Task::close` ; `rules/closure.rs` | **La décision** : déjà close ? dans la corbeille ? quel parent proposer ? |
| 8 | `crates/adapters/fs_markdown/src/storage.rs` | Écriture atomique du fichier de la tâche |
| 9 | `src-tauri/src/events.rs` | Émet `tasks-changed` vers toutes les fenêtres |
| 10 | `useTaskTree.ts` (`onTasksChanged`) ; `useStatusFlow.ts` | L'arbre se rafraîchit ; si `proposeClosingParent`, nouvelle confirmation (R1) |

L'assemblage (qui reçoit quel port) est fait **une seule fois** dans `src-tauri/src/composition.rs`.

**Mise en forme des listes** (spec §5.3) : `list_tasks` renvoie les tâches **et** une `ListLayout`
par liste (vue effective, origine, enfants filtrés et triés), calculées par `tq_domain::view`.
L'UI (`treeView.ts`) se contente de suivre `children` ; l'éditeur `ViewMenu.vue` appelle
`customize_list_view` / `inherit_list_view`.

**Variante lecture seule — rechercher** (`Mod+F`) : `SearchBox.vue` → `useSearch.ts` (pause de
frappe 120 ms) → `TaskGateway.searchTasks` → `invoke('search_tasks')` → `commands/search.rs` →
`SearchTasks` → port `SearchIndex` (`memory_index`) → `tq_domain::search::search_documents`.
L'index n'est jamais rempli par la recherche : il suit le dépôt grâce au décorateur
`IndexingTaskRepository` (§6 de l'archi).

---

## 7. Recettes : faire évoluer le code

### Ajouter un cas d'usage
1. **Domaine d'abord** si une règle est nouvelle : fonction pure dans `crates/domain/src/rules/` + tests unitaires.
2. Fichier `crates/application/src/use_cases/<verbe_objet>.rs` : struct avec ses ports en `Arc<dyn …>`, `new`, `execute(&self, command) -> Result<…, AppError>`. Le déclarer dans `use_cases/mod.rs`.
3. Tests dans `crates/application/tests/use_cases.rs` avec `crates/testing` (`TestApp`, `TaskBuilder`).
4. Brancher dans `src-tauri/src/composition.rs` : champ dans `AppState` + construction.

### Ajouter une couleur ou une taille de texte (ADR-0012, ADR-0013)
Couleur : quatre endroits, tenus ensemble : `TEXT_COLORS` en Rust (`crates/adapters/note_markdown/src/formatting.rs`)
et en TypeScript (`ui/src/presentation/editor/formatting.ts`), les variables `--text-<nom>` des
deux thèmes (`ui/src/presentation/styles.css`, plus les règles `span[data-color=…]` de
`NoteEditor.vue` et `FormatMenus.vue`), le libellé `format.<nom>` (`ui/src/i18n/fr.ts`). Un nom
inconnu du Rust n'est jamais écrit dans le fichier.

Taille : `TEXT_SIZES` dans les deux mêmes fichiers, la valeur en `em` (règles
`span[data-size=…]` de `NoteEditor.vue` et `.size-sample` de `FormatMenus.vue`), une entrée de
`SIZE_CHOICES` (`FormatMenus.vue`) et son libellé `format.size<Nom>`. Compléter le corpus
`crates/adapters/note_markdown/tests/corpus/06-tailles.md`.

### Ajouter une langue (i18n prête, I7)
1. `ui/src/i18n/en.ts` : `export const en: Messages = { … }` — le compilateur exige **toutes** les
   clés du français.
2. `ui/src/i18n/index.ts` : une entrée dans `LOCALES` et dans `DICTIONARIES`.
3. Réglages : activer la liste « Langue » (`PreferencesSections.vue`) et appeler `setLocale`.
4. Les dates passent déjà par `formatDateTime` / `formatDay` (langue de l'interface). Les
   messages d'erreur du cœur sont en français ; une autre langue traduirait d'après `UiError.code`.

### Thème et accessibilité
- Couleurs : `ui/src/presentation/styles.css`, chacune donnée pour le clair et le sombre
  (`light-dark(clair, sombre)`, uniquement pour des couleurs). Toute nouvelle couleur de texte
  doit garder un contraste **AA** (4,5:1) sur `--surface` et `--bg` dans les deux thèmes ; texte
  sur l'accent ou le rouge : `--on-accent`.
- Tout élément cliquable a un nom accessible (texte, `aria-label` ou `title`) et se manipule au
  clavier ; le focus clavier reste visible (`:focus-visible`). Les animations s'arrêtent si le
  système demande de les réduire.

### Ajouter une icône
Une entrée dans `ICONS` de `ui/src/presentation/AppIcon.vue` : le contenu d'un `<svg viewBox="0 0 24 24">`
dessiné au trait (`stroke`, pas de `fill` sauf pastille), aligné sur la grille 24 × 24, comme les
autres. Puis `<AppIcon name="…" />`. Pas d'emoji dans l'interface : leur rendu change d'un système à
l'autre.

### Exposer une commande à l'interface
1. `src-tauri/src/commands/<famille>.rs` : fonction `#[tauri::command] async`, **mince** (DTO → commande → `run(...)` → DTO).
2. DTO dans `src-tauri/src/dto.rs` (`#[serde(rename_all = "camelCase")]`).
3. Enregistrer dans `generate_handler![…]` (`src-tauri/src/lib.rs`).
4. Front : méthode dans le port (`ui/src/ports`), implémentations **Tauri et en mémoire** (`ui/src/infrastructure`), types dans `ui/src/domain`.
5. Commande pour une nouvelle fenêtre ou permission : vérifier `src-tauri/capabilities/default.json`.

### Ajouter un port et son adaptateur
1. Trait dans `crates/application/src/ports/` (petit, une responsabilité), avec son type d'erreur.
2. Fake dans `crates/testing/src/fakes.rs` ; si le comportement doit être identique, une fonction de **contrat** dans `crates/testing/src/contract.rs`, appelée par le fake et par l'adaptateur.
3. Adaptateur dans `crates/adapters/<nom>/` (nouvelle crate si nouvelle technologie), qui traduit ses erreurs techniques en erreurs du port.
4. Assemblage dans `composition.rs`.

### Ajouter une dépendance (crate ou paquet npm)
Politique : ADR-0006 et `02-architecture.md` §16. Se demander d'abord si < ~50 lignes testées suffisent
ou si Tauri / la plateforme web le fournit. Sinon : l'ajouter à l'inventaire §16 **avec sa justification**,
obtenir l'accord du mainteneur, puis seulement installer.

### Décision structurante
Nouvel ADR dans `docs/adr/` (numéro suivant, format des existants), référencé dans `docs/adr/README.md` et `02-architecture.md`.

---

## 8. Déboguer

| Côté | Moyen |
|---|---|
| Front (webview) | Dans l'app lancée par `pnpm dev` : clic droit → **Inspecter** (outils de développement WebKit sous macOS, Edge sous Windows). Console, réseau (`tq-media://`), Vue. |
| Front sans Rust | `pnpm ui:dev` dans un navigateur + Vue DevTools |
| Rust | Le terminal de `pnpm dev` affiche les sorties et les paniques. `RUST_BACKTRACE=1 pnpm dev` pour la pile complète. |
| Rust pas à pas | RustRover / VS Code (CodeLLDB) : déboguer un test (`cargo test`) est le plus simple ; pour l'app, attacher le débogueur au processus `todoquoi` |
| Erreurs reçues par l'UI | Toujours un `UiError { code, message }` (`src-tauri/src/error.rs`) ; le `code` permet de retrouver la variante d'origine |
| Données | Ouvrir les fichiers `.md` du dossier de données ; ils sont lisibles et modifiables à la main |

---

## 9. Définition de « terminé » et flux Git

Une tâche ou un incrément est terminé quand :
- [ ] les vérifications du §4 passent (fmt, clippy, tests Rust ; lint, tests front) ;
- [ ] chaque fichier Rust nouveau a son `//!`, chaque élément public son `///`, et les notions Rust nouvelles leur `// [rust]` ;
- [ ] la spec (`01`), l'architecture (`02`), un ADR si décision structurante, et **ce guide** (`04`) et le guide Rust (`03`) sont à jour ;
- [ ] la fonctionnalité a été essayée dans l'app réelle (`pnpm dev`), pas seulement en tests.

Flux Git : une branche par incrément (`feat/i<n>-<sujet>`) ou par sujet (`docs/…`, `fix/…`) ;
messages au format `type(portée): résumé` en français ; fusion locale **en avance rapide** dans `main` ;
pas de PR. Pas de secret ni de donnée réelle dans le dépôt (fixtures fictives uniquement).

---

## 10. Problèmes connus

| Symptôme | Cause / solution |
|---|---|
| Glisser-déposer de fichier inopérant dans l'éditeur | Tauri intercepte les fichiers déposés par défaut : désactivé par `"dragDropEnabled": false` (fenêtre principale) et `.disable_drag_drop_handler()` (fenêtres de tâche). À conserver pour toute nouvelle fenêtre. |
| Image / audio ne s'affiche pas | Vérifier la CSP de `src-tauri/tauri.conf.json` (`img-src` / `media-src` doivent inclure `tq-media:` et `http://tq-media.localhost` pour Windows). |
| App installée : « Erreur : le média doit être envoyé en binaire brut » en collant ou glissant un fichier dans une note (`pnpm dev` marche) | La CSP (`src-tauri/tauri.conf.json`) ne s'applique qu'à l'app construite. Sans `connect-src 'self' ipc: http://ipc.localhost`, elle bloque l'IPC de Tauri, qui se rabat sur un transport JSON (console : `IPC custom protocol failed`) : les commandes ordinaires marchent encore, pas l'envoi des octets bruts d'un média. Un test de `commands/media.rs` vérifie la directive. Toute nouvelle origine appelée par `fetch` s'ajoute à `connect-src`. |
| macOS : le micro ne fonctionne pas | La clé `NSMicrophoneUsageDescription` de `src-tauri/Info.plist` doit être présente ; autoriser l'app dans Réglages → Confidentialité. |
| macOS : accès refusé à `~/Documents` ou au drive depuis un outil en ligne de commande | Protection TCC : autoriser le terminal dans Réglages → Confidentialité → Fichiers et dossiers. |
| Dossier du drive qui ne répond pas (fichiers « à la demande ») | Prévu : toute E/S sur le drive a un délai maximal ; scan périodique (I5). |
| `vue-tsc` échoue après mise à jour de TypeScript | `vue-tsc` n'accepte pas encore TypeScript 7 : TypeScript reste épinglé en `^6`. |
| Windows : fichiers modifiés sans changement visible | Fins de ligne : vérifier `core.autocrlf=false` ; le dépôt est en LF. |
| Clic sur un lien de note sans effet | Voulu : la webview ne navigue jamais (elle quitterait l'app). `Mod+clic` ou « Ouvrir » passe par `open_link`, qui refuse tout sauf `http`, `https`, `mailto`. |
| Glisser une tâche ne fait rien | Les repères n'apparaissent que là où le dépôt est possible (pas dans ses propres sous-tâches). Le cœur revérifie (R11). |
| Indicateur rouge « Drive inaccessible » | Le dossier ne répond pas dans les 15 s (drive hors ligne, premier accès lent) : nouvel essai toutes les 3 s, rien n'est perdu. |
| Déverrouiller un coffre prend plusieurs secondes en développement | Argon2id (64 Mio, 3 passes) non optimisé : `argon2` et `blake2` sont compilés en `opt-level = 3` même en `dev` (`Cargo.toml` racine, `[profile.dev.package.*]`). Si c'est lent, vérifier que ces lignes sont toujours là. |
| macOS : le Trousseau demande l'autorisation à chaque relance | L'entrée est liée à la signature du binaire, qui change à chaque build de développement. Depuis le correctif, **une build de développement n'utilise plus le trousseau** (« Se souvenir » y est sans effet). Pour l'essayer : `TODOQUOI_KEYCHAIN=1 pnpm dev` (macOS) / `$env:TODOQUOI_KEYCHAIN="1"; pnpm dev` (Windows), en acceptant les demandes. Une entrée créée avant reste dans le trousseau : la supprimer dans Trousseaux d'accès (service `TodoQuoi`). |
| La note d'une tâche reste verrouillée après déverrouillage | Elle a été chiffrée par un **autre** coffre (`key_id` du fichier ≠ celui du manifeste, cf. ADR-0010) ou son texte chiffré est abîmé : elle reste scellée, rien n'est écrasé. |
| Une image d'une note chiffrée ne s'affiche pas (404 `tq-media`) | Le coffre qui l'a chiffrée est fermé, ou c'est un autre coffre que celui de la base (`key_id`, ADR-0010). Déverrouiller la base ; en dernier recours, le fichier `.tqe` est intact dans `media/`. |
| « Révéler dans le Finder » refusé sur une pièce jointe | Voulu pour une note chiffrée : le fichier sur disque est chiffré (`.tqe`), rien de lisible à montrer. « Ouvrir » passe par une copie déchiffrée temporaire. |
| `pnpm tauri build` : `bundle_dmg.sh` échoue sur `hdiutil: couldn't unmount "diskNN" - Ressource occupée` | Le disque temporaire du `.dmg` est resté monté (Spotlight ou le Finder l'inspectait au moment du démontage) ; les avertissements `deprecated` de `hdiutil` sont sans gravité. Démonter le volume `dmg.*` (`hdiutil detach /Volumes/dmg.XXXX` ; s'il répond « Impossible d'éjecter le volume car il est en service », `hdiutil detach -force /Volumes/dmg.XXXX` : c'est le volume temporaire du build, rien à perdre), effacer `target/release/bundle/macos/rw.*.dmg`, relancer le build. Vérifier qu'aucun `dmg.*` ne reste monté (`ls /Volumes`) : il peut en rester un par essai raté. Ne pas ouvrir le volume dans le Finder pendant la construction. |
| Linux : « Se souvenir sur cet appareil » sans effet | Voulu jusqu'en I7 : pas de trousseau géré, le coffre fonctionne. |
| Windows : `Une stratégie de contrôle d'application a bloqué ce fichier. (os error 4551)` pendant `cargo build` / `cargo test` / `pnpm dev`, ou une rafale de `error[E0463]: can't find crate for 'thiserror'` / `cannot find attribute 'error'` sans rapport avec le code | **Smart App Control** (Windows 11) bloque les binaires fraîchement compilés et non signés : scripts `build_script_build.exe`, binaires de test, et DLL de proc-macro (`thiserror_impl-*.dll`, `serde_derive-*.dll`) — dans ce dernier cas `rustc` ne peut pas charger la macro et annonce `E0463` au lieu de `4551`. Ce n'est pas le code. Vérifier : `Get-MpComputerStatus \| Select SmartAppControlState`, puis Observateur d'événements → `Microsoft/Windows/CodeIntegrity/Operational`, événement 3077 (il nomme le fichier bloqué). Relancer la commande passe parfois, mais pas toujours (constaté le 2026-12-01 : debug et release bloqués à chaque essai, même dans un `--target-dir` neuf). Smart App Control n'a ni liste d'exclusion ni prise en compte d'une signature auto-signée : la seule sortie fiable est de le désactiver (Sécurité Windows → Contrôle des applications et du navigateur → Smart App Control), choix système à peser — lire sur cette page si la réactivation reste possible sans réinstaller Windows. |
| Windows : fenêtre noire quelques secondes au premier lancement d'un binaire release | Vérification de l'exécutable neuf (Smart App Control) et démarrage de WebView2 : l'interface apparaît ensuite. |
| Windows : premier `pnpm tauri build` long | L'installateur NSIS demande l'outil NSIS, que Tauri **télécharge** au premier build dans `%LOCALAPPDATA%\tauri\NSIS`. Pour un `.msi` (`--bundles msi`) : WiX 3, téléchargé dans `%LOCALAPPDATA%\tauri\WixTools314` (nécessite VBScript, fonctionnalité Windows facultative). Sans installateur : `pnpm tauri build --no-bundle`. |
| Tests de `drive_folders` qui trouvent un vrai drive | `detect_in` reçoit le dossier personnel, les variables et les lecteurs Google Drive (`G:\…`) en paramètres : un test ne doit jamais dépendre des disques de la machine. |
| Liste plus lente, ou « le dossier de la base ne répond pas », avec le bouton « Archives » enfoncé | Chaque rafraîchissement relit alors `archive/` en plus de `tasks/`, fichiers « à la demande » compris. Relâcher le bouton si le drive est lent ; rien n'est perdu. |
| La recherche ne trouve pas une archive chiffrée par un mot de sa note | Voulu (ADR-0015) : une archive chiffrée est indexée sans sa note, pour qu'aucun texte déchiffré ne reste en mémoire après le verrouillage du coffre. Restaurer l'archive pour la chercher par sa note. |
| `Mod+Maj+A` sur une sélection mêlant archives et tâches actives n'a rien restauré | Voulu (spec §5.5) : les tâches actives sont archivées ; on ne restaure que si la sélection ne contient que des archives (ou bouton « Restaurer » de la barre de sélection). |
| Restaurer une archive, purger la corbeille ou chiffrer une tâche répond « le dossier de la base ne répond pas » | Ces actions lisent `archive/`, y compris les fichiers « à la demande » pas encore téléchargés (ADR-0015) : la lecture attend le drive. L'action se termine en arrière-plan ; réessayer un instant plus tard. |
| Une build plus ancienne refuse une base : « format plus récent (version 3…) » | La base contient des archives (`schema_version` 3, ADR-0015) : mettre TodoQuoi à jour sur cet appareil. |
| Simuler un autre appareil en développement | Modifier à la main un fichier de `tasks/` (ou en copier un en `<id> (1).md`) pendant que l'app tourne : la liste se met à jour en ≤ 3 s, la copie est réglée et rangée dans `.conflicts/`. |
