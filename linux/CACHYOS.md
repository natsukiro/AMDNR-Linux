# AMDNR-Linux pour CachyOS (branche `cachyos-0.3.5.8.30`)

Décisions prises le 2026-12-09 avant tout développement. Ce fichier est la référence
de la branche ; toute dérive doit y être consignée.

## Périmètre

- Inclus : le pont et le lanceur Linux acceptent, vérifient et exécutent les binaires
  Windows de la release `Alpha0.3.5.8.30` (hôte 0.3.5.8.30, lmxxf 0.4.6.2, Mochi 0.1.1),
  et la PR #61 amont (sous-rectangles FFX, profondeur en handle NT partagé) est fusionnée.
- Exclus : Anywhere, Desktop NR/Magpie, le Launcher WPF, ACM/HDR Windows 11, Alt-Tab,
  Play Anywhere, Daniel (NeuralHub), WrongGPU.
- Le code C++ amont publié s'arrête à 0.3.4.2 : les nouveautés 0.3.5.x n'existent qu'en
  binaires et ne sont pas recompilées.

## Étapes (chacune validée avant la suivante)

0. Fork v0.3.7 (correctif pile de signaux noyau 7.3.x) + hôte 0.3.5.8R2, passe neuronale
   vérifiée sur la machine cible.
1. Hôte 0.3.5.8.30 + lmxxf 0.4.6.2.
2. Mochi 0.1.1 (sans HIP ; modèles extraits localement de `nvngx_dlssnr.dll` 310.9.16 par
   `dlssnr_extract_model.exe` sous Wine, stockés dans `~/.local/share/amdnr-linux/models/`,
   jamais versionnés).

Critère de validation : `OptiScaler.log` montre le backend neuronal initialisé sans `[E]`,
15 min sans plantage, capture MangoHud FSR4 vs NR, contrôle visuel par l'utilisateur.
Jeu de test : Cyberpunk 2077 (Cities: Skylines II en D3D12 est cassé, voir plus bas).

## Plateforme

- ROCm : celui du système (`/opt/rocm`, paquets CachyOS 10.2, `libamdhip64.so.7`) par défaut ;
  le paquet privé ROCm 7.2.4 (`fetch-rocm.py`) reste en secours.
- Proton : GE-Proton11-17 principal (seul validé) ; proton-cachyos-slr 11.0 accepté avec le
  contournement `AMDHIP64_7.DLL` existant.
- Paquet : PKGBUILD local `amdnr-linux-git`, installation dans `/opt/amdnr-linux`, entrée
  `.desktop` corrigée. Aucun binaire publié sur GitHub : le PKGBUILD télécharge les assets
  amont aux SHA-256 épinglés (instantané du 2026-12-09, les assets du tag ayant été remplacés
  sous le même nom) et compile le pont et vkd3d-proton localement.
- Profil machine : seul un modèle (`profile.example.toml`) est versionné ; le profil réel vit
  dans `~/.config/amdnr-linux/profile.toml`. Machine de référence : RX 9070 XT (gfx1201),
  Ryzen 7 5800X3D, noyau CachyOS 7.3.x, KDE Wayland, 3440×1440 à 157 Hz, HDR désactivé en jeu.
- Backend neuronal par défaut : lmxxf ; Mochi activé par jeu jusqu'à validation.

## Écarts constatés pendant l'étape 0 (2026-12-09)

- **ROCm système 10.2 inutilisable sous Wine pour l'instant.** Sous GE-Proton11-17,
  `hipStreamCreate` renvoie 2 (mémoire insuffisante) juste après un `hipMalloc` réussi, de
  manière reproductible (`exception_context`). Le même appel fonctionne en natif. Le ROCm
  privé 7.2.4 (`fetch-rocm.py`) devient donc la valeur par défaut, et il passe tout le banc GPU.
  Les en-têtes du pont restent ceux de `rocm-hip-sdk` (système). Piste pour plus tard : faire
  passer `AMD_LOG_LEVEL` dans la liste blanche de `test.py`.
- **`d3dcompiler_47` ≥ 10.0.14393 obligatoire.** La version 10.0.10074 (sha `8c4376…`, celle
  qu'utilisaient les installations CS2, AoM et l'ancien `amdnr-pkg`) fait échouer la compilation
  du shader codec de lmxxf (« optimization did not converge »). La 10.0.17134.12 passe. Le chemin
  du compilateur va dans le profil local, jamais dans le dépôt.
- **`libelf1` réépinglé** en `0.186-1ubuntu0.2` : la `0ubuntu0.1` n'est plus sur
  archive.ubuntu.com (404).

- **CS2 n'est pas un jeu de test D3D12.** `-force-d3d12` donne un écran noir même sans
  AMDNR (`Kernel 'KDepthDownsample8DualUav' not found` en boucle). CS2 reste en DX11. La passe neuronale
  y tourne quand même : OptiScaler fait passer le DX11 par D3D12 pour FSR
  (`Dx11Upscaler=ffx_12`), et lmxxf traite ces images (corrigé le 2026-12-09, voir plus bas).
- **Le garde-fou de signaux ne se chargeait pas sous pressure-vessel** (umu, Steam Linux
  Runtime) : un nom nu dans `LD_PRELOAD` n'est cherché que dans le cache ld.so de l'hôte.
  Corrigé : chemin absolu, copié dans `~/.cache/amdnr-linux/preload/` si le chemin du jeu
  contient des espaces.

## Validation

- **Étape 0 validée le 2026-12-09** sur Cyberpunk 2077 (GOG, D3D12, FSR 4.1.1), GE-Proton11-17,
  préfixe `~/.cache/amdnr-linux/test-prefixes/cp2077`, lanceur `~/Games/cp2077-amdnr.sh` :
  `[NR-STATE] runtime=lmxxf state=on`, plus de 7 200 images traitées par lmxxf, aucune erreur,
  fermeture propre, image jugée bonne par l'utilisateur (comparaison NR on/off en jeu).
- **Étape 1** : hôte 0.3.5.8.30 et lmxxf 0.4.6.2 épinglés dans `manage.py`. L'archive lmxxf
  porte désormais la version de lmxxf (`AMDNR-lmxxf-0.4.6.2.zip`) et n'apparaît pas dans
  `SHA256SUMS.txt` : son empreinte vient de l'API GitHub. Banc GPU complet réussi.
  `AMDNRFinalImageFlow.dll` (transfert d'image d'Anywhere/Desktop NR, exclus du périmètre)
  n'est pas inclus dans le paquet. Validée par l'utilisateur sur Cyberpunk le 2026-12-09
  (11 505 images lmxxf, aucune erreur, fermeture propre).
- **Étape 2 validée le 2026-12-09** sur Cyberpunk 2077 : Mochi 0.1.1, réseau
  CC_SILVER_AARDWOLD, 6 857 images, aucune erreur hors Streamline, fermeture propre, « ça marche »
  de l'utilisateur après bascules NR on/off. Overlay : `NR Mochi 0.1.1 VK Full 4.8 ms`.
  - **Écart : pas de D3D12 direct.** Le test canari du passthrough D3D12 demande
    `IAmdExtD3DDevice5`, absent de vkd3d-proton (0x80004002) : Mochi tourne par son pont Vulkan
    sur RADV, qui compile lui-même les SPIR-V (les binaires PAL de `aco/rdna4` ne servent pas).
  - `nvngx_dlssnr.dll` 310.9.16 vient de Hogwarts Legacy (Streamline). L'extraction est
    déterministe ; `dlssnr.bin` et `dlssnr-small.bin` sont épinglés, avec l'extracteur et la DLL.
  - Les `dlssnr-amd/` de l'hôte (29 nov.) et du composant (7 déc.) se recouvrent sur 133
    fichiers, dont 28 diffèrent : le composant, plus récent, l'emporte, comme quand le lanceur
    Windows l'installe par-dessus le mod.
  - Les poids INT4 des presets ultra/balanced/performance sont générés par Mochi au premier
    usage ; seul le preset par défaut a été vérifié en jeu.
  - lmxxf reste le runtime par défaut ; `manage.py set-runtime <jeu> mochizuki` choisit Mochi.

- **Critère non rempli à la lettre** : étapes validées par l'utilisateur, mais sessions de
  5, 8,5 et 3,5 min (15 min prévues) et aucune capture MangoHud FSR4 vs NR.

## Dépôt et version

- Fork GitHub de `hassanm0301/AMDNR-Linux` ; remote `upstream-windows` =
  `3zwr1/AMD-NR---OptiScaler`. `main` reste identique à hassanm0301 ; le travail vit sur
  `cachyos-0.3.5.8.30`. Pas de PR vers hassanm0301 pour l'instant.
- Version : `v0.3.8-cachyos`.
- Installations existantes (CS2, Age of Mythology Retold) migrées en place après validation,
  avec sauvegarde ; l'ancien paquet 0.3.5.6 et `/tmp/opencode` ne sont pas touchés.

## Paquet, profil et migrations (2026-12-09)

- `linux/packaging/arch/PKGBUILD` (`amdnr-linux-git`) compile le pont et vkd3d-proton sur la
  machine, installe l'arbre dans `/opt/amdnr-linux` avec le `BINARY-SHA256SUMS` que vérifie
  `setup.py`, plus `amdnr-linux-manager`, `amdnr-linux-manage` et l'entrée `.desktop`.
  Installé sur la machine de référence. L'ancienne entrée utilisateur, qui pointait vers une
  AppImage dans `/tmp/opencode` avec `NoDisplay=true`, est sauvegardée sous
  `~/.cache/amdnr-linux/backups/desktop-*` pour que l'entrée du paquet s'affiche.
- `setup.py` (donc le gestionnaire) prépare désormais 0.3.5.8.30 + lmxxf 0.4.6.2 ; `--mochi`
  ajoute Mochi si ses réseaux sont déjà extraits.
- Le pont compilé par le PKGBUILD diffère octet par octet de celui de `linux/build` (chemins
  de compilation) ; un paquet préparé depuis `/opt/amdnr-linux/linux/build` passe tout le banc
  GPU. Seule la copie `file://` du PKGBUILD a été construite : la version versionnée clone
  vkd3d-proton et ses sous-modules depuis GitHub.
- Profil : modèle `linux/packaging/profile.example.toml` ; profil réel dans
  `~/.config/amdnr-linux/profile.toml`.
- Migrations (sauvegardes sous `~/.cache/amdnr-linux/backups/`, réglages explicites de
  l'utilisateur reportés sur les nouveaux défauts) :
  - Cyberpunk 2077 : paquet avec Mochi, `NrBackend=mochizuki`.
  - Age of Mythology Retold : 0.3.5.6 → paquet avec Mochi, lmxxf ; l'ini contenait
    `[DlssNr] Enabled=false`, conservé (NR est donc coupé). Pas relancé après migration.
  - Cities: Skylines II : paquet lmxxf seul (sans les réseaux de Mochi). Relancé le 2026-12-09 :
    menu atteint, lmxxf actif par le chemin DX11 → D3D12 d'OptiScaler (7 800 images, aucune
    erreur), fermeture propre (code 0).
- Relance d'Age of Mythology Retold le 2026-12-09 :
  - avec le hook AMDNR (`AMDNR_HOOK=1`) : plantage C0000005 (écriture en `0x94E`, à
    `AoMRT_s.exe+0x30219E0`) environ 10 s après le démarrage, avant le premier affichage. C'est le
    plantage que décrit `AoM-Retold.sh`, qui l'attribuait à tort au noyau 7.3.8 et à la glibc 2.44.
    **Cause trouvée** : OptiScaler pose des détours sur les fonctions FSR2 que `AoMRT_s.exe`
    exporte (`[FSR-INPUTS] api=fsr2exe source=export module=AoMRT_s.exe hooked=1`).
    **Correctif** : `[Inputs] EnableFsr2Inputs = false` dans l'`OptiScaler.ini` du jeu.
    Vérifié par trois lancements de 60 s : avec FSR2 et FSR3 coupés, puis avec FSR2 seul coupé, le
    jeu atteint le menu principal avec AMDNR chargé (0 `[E]`) ; le lancement témoin avec `auto`
    replante à la même adresse en 17 s. Pas encore vérifié en partie.
    Conséquence : OptiScaler ne peut plus remplacer le FSR2 intégré au jeu ; le FSR2 natif tourne
    tel quel s'il est choisi. `libxess` reste interceptée, donc XeSS en jeu est la voie probable
    pour qu'OptiScaler prenne la main (non vérifié).
    `manage.py install` remplace l'ini par celui du paquet : après une réinstallation, il faut
    remettre ce réglage ;
  - sans le hook (lancement par défaut) : le jeu affiche « Another process may be tampering with
    the game » (message de `AoMRT_s.exe` lui-même), puis atteint le menu principal après « OK ».
    Test A/B le même jour : après désinstallation complète d'AMDNR (aucune DLL du paquet dans le
    dossier), l'alerte apparaît à l'identique. Elle ne vient donc pas de la migration ni d'AMDNR.
    Le paquet a été réinstallé ensuite avec le même `OptiScaler.ini`.

## Passage au lanceur Linux officiel pour AoM (2026-12-12)

- Lanceur officiel « AMD NR Launcher for Linux » alpha4 (préversion `linux-alpha4`, lanceur
  0.3.5.139, sha256 `4e23c42e…`) installé par son assistant : `~/Applications/AMDNR-Launcher.AppImage`,
  `~/.local/bin/amdnr-cli`, données dans `~/.local/share/AMDNR`. Hôte téléchargé : AMD-NR
  `0.3.5.8.31 Final`, Mochi 0.1.1 (modèles faits depuis le `nvngx_dlssnr.dll` 310.9.16 de
  Hogwarts Legacy), ROCm 10.2.0 déjà présent dans `/opt/rocm`.
- C'est une implémentation indépendante de ce fork : couche Linux 0.2.4 (pont HIP sur le ROCm du
  système, couche Vulkan `fdtap`, vkd3d-proton `cae8353` + 3 correctifs, `d3dcompiler_47` libre),
  sans garde-fou de signaux. Elle tourne sur le noyau 7.3.8 sans lui.
- L'interface refuse AoM (« No DLSS, FSR or XeSS file found ») parce que son FSR2 est intégré à
  l'exécutable. `amdnr-cli add-manual` puis `amdnr-cli install` (runtime par défaut) l'installent
  quand même ; proxy `dxgi.dll` « parked », chargé par `amdnr-cli run --game
  manual-age-of-mythology-retold --`, ligne utilisée par `AoM-Retold.sh`.
- L'installation officielle réécrit `OptiScaler.ini` : `[Inputs] EnableFsr2Inputs = false` a été
  remis à la main.
- Test : menu principal atteint, 0 `[E]`, aucun plantage sur 80 s. Nouveauté : le jeu passe
  désormais par son chemin DLSS (NGX) ; OptiScaler crée un contexte FSR 3.X qui exécute FSR
  4.1.2 (2029×849 → 3440×1440). L'upscaler du jeu est donc intercepté, ce qui rend la génération
  d'images théoriquement possible dans AoM. NR reste coupé (`Enabled=false`).
- **Test Frame Generation AoM (2026-12-12)** — 11 configurations testées. Enum FG extraite du
  binaire (`strings dxgi.dll`) : NoFG, XeFG, FSRFG, DLSSG, NvngxFG, FSRFG30, Reprojection,
  Upscaler, ForceXeLL, Nukems. `OptiFG` est un nom de section ini, pas une valeur enum.
  - Tests 1–9 (confondus : `sed` non-scopé a aussi activé OutputScaling, DLSS, CAS, Magnifier,
    AmdRtgi, AmdLook en plus de FrameGen ; `upscale=5160x2160` en test 7 confirmait
    OutputScaling actif) :
    - `auto/auto` → `NoFG->NoFG`. `EnableFsr2Inputs=auto` + FG → non concluant.
    - `XeFG/XeFG` → `XeFG->NoFG`. `XeFG/FSRFG` → swapchain créé, NoteIdlePresent.
    - `FSRFG/FSRFG` → idem. `OptiFG/OptiFG` → `NoFG->NoFG` (non reconnu).
    - `Upscaler/FSRFG` → swapchain créé, NoteIdlePresent.
    - `Upscaler/XeFG` → contexte XeFG créé, NoteIdlePresent.
    - `Upscaler/DLSSG` → `fg=none`, pas de swapchain.
  - Tests 10–11 (propres, seul `[FrameGen]` modifié, `upscale=3440x1440` correct) :
    - `Upscaler/XeFG` → contexte XeFG créé + swapchain 3440×1440@157Hz, XeLL markers envoyés
      (frame 0), puis NoteIdlePresent : « the output never activated ».
    - Idem avec `IgnoreInitChecks=true`, `AllowOnThisGame=true`, `AllowDilatedMV=true`.
  - SR_INPUTS confirme MV bas-résolution (2029×849), `depthInverted=1`, `jitteredMV=0` — les
    settings `[XeFG]` correspondent (`HighResMV=false`, `DepthInverted=true`, `JitteredMV=false`).
  **Conclusion** : dans cette build AMDNR 0.3.5.8.31, l'entrée `Upscaler` crée le contexte FG
  et le swapchain XeFG, mais l'output ne s'active pas. Le warning NoteIdlePresent indique :
  « the game's own frame-generation option is off, or its motion vectors were refused ».
  La cause exacte n'est pas identifiée dans les logs ; le menu overlay (onglet Frame Gen) la
  nommerait, mais il est désactivé dans cette config (`OverlayMenu=false`) ; non consulté. L'ini a été restauré à l'état stable
  (`FrameGen.Enabled=auto`, `FGInput/FGOutput=auto`, `EnableFsr2Inputs=false`).
- Cyberpunk 2077 et CS2 restent sur les installations de ce fork.
