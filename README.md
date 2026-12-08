<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="dpf-banner-dark.png">
    <img src="dpf-banner-light.png" alt="DofusPouletFlemmards" width="420">
  </picture>
</p>

<h1 align="center">DofusPouletFlemmards (DPF)</h1>

<p align="center">
  <em>Le tool des flemmards, pour les flemmards.</em><br>
  Assistant de multibox pour <strong>Dofus Retro</strong> : overlay, switch de combat automatique,
  Auto Click, Farm Arène, AutoTrade par image, macros, presets, raccourcis & messages.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-5.3.0-7C6CF6">
  <img src="https://img.shields.io/badge/100%25-Rust-B7410E">
  <img src="https://img.shields.io/badge/OS-Windows%2010%20%2F%2011-0078D6">
  <img src="https://img.shields.io/badge/langues-FR%20%C2%B7%20EN%20%C2%B7%20ES%20%C2%B7%20DE%20%C2%B7%20PT-30D158">
</p>

<p align="center">
  <img src="docs/images/accueil.png" alt="Accueil de DPF" width="900">
</p>

---

## 📑 Sommaire

- [Nouveau : DPF passe en Rust](#-nouveau--dpf-passe-en-rust)
- [Fonctionnalités en un coup d'œil](#-fonctionnalités-en-un-coup-dœil)
- [L'overlay](#-loverlay)
- [Fenêtres, navigation et presets](#-fenêtres-navigation-et-presets)
- [Combat : AutoSwitch, AutoSkip, buffs](#%EF%B8%8F-combat--autoswitch-autoskip-buffs)
- [Clics de groupe : Auto Click, ALT + clic, déplacements](#%EF%B8%8F-clics-de-groupe--auto-click-alt--clic-déplacements)
- [Farm Arène](#-farm-arène)
- [Groupe, échanges et A-Trade](#-groupe-échanges-et-a-trade)
- [Macros, messages et vente au PNJ](#-macros-messages-et-vente-au-pnj)
- [Raccourcis, recherche rapide et confort](#%EF%B8%8F-raccourcis-recherche-rapide-et-confort)
- [Captures d'écran](#-captures-décran)
- [Installation](#-installation)
- [Problèmes de notifications (AutoSwitch)](#-problèmes-de-notifications-autoswitch)
- [Mises à jour](#-mises-à-jour)
- [Vérifier le fichier (SHA-256 et VirusTotal)](#-vérifier-le-fichier-sha-256-et-virustotal)
- [Utilisation](#-utilisation)
- [Contact & support](#-contact--support)

---

## 🦀 Nouveau : DPF passe en Rust

Depuis la **v5.3.0**, DPF est entièrement réécrit en **Rust**. L'ancienne version en Python (PySide6)
n'existe plus : DPF est maintenant **un seul programme natif**, `DPF.exe`.

- **Plus rien à installer** : ni Python, ni modules, ni dépendances. Tu dézippes et tu lances.
- **Léger** : quasiment 0 % de processeur au repos (de 0 à 1 % pendant les actions) et une centaine
  de Mo de mémoire avec l'interface ouverte.
- **Réactif** : les raccourcis, l'Auto Click, les ALT + clic et les changements de fenêtre partent
  **à l'instant où tu appuies**, même quand l'interface de DPF est occupée.
- **Overlay natif** : il est dessiné par le moteur et suit le perso au premier plan **instantanément**,
  même quand tu fais défiler tes fenêtres en restant appuyé sur « Fenêtre suivante ».
- **Même interface qu'avant** : mêmes onglets, mêmes réglages, ta configuration est reprise telle quelle.

---

## ✨ Fonctionnalités en un coup d'œil

| | Ce que DPF fait pour toi |
|---|---|
| 🪟 **Overlay** | Ta team par-dessus Dofus, 6 styles, perso actif surligné, « À TOI », chrono, interrupteurs |
| ⚔️ **AutoSwitch** | Bascule sur le perso dont c'est le tour, grâce aux notifications de Dofus |
| ⏭️ **AutoSkip** | Passe le tour tout seul des persos que tu choisis |
| 🖱️ **Auto Click** | Un clic = toute la team clique au même endroit (déplacement, PNJ, donjon, combat) |
| 🎯 **ALT + clic** | Toute la team clique au même endroit : en faisant défiler les fenêtres (clic gauche) ou sans quitter la tienne (clic droit) |
| 🏟️ **Farm Arène** | Placement du meneur, Rejoindre, placement de chaque perso, Prêt partout, d'une seule touche |
| ✨ **Auto-buffs** | Cupidité, Chance et Coffre lancés en début de tour, cible trouvée à la couleur |
| 🤝 **A-Trade** | Accepte les échanges entre tes persos tout seul (lecture du pseudo à l'image) |
| 👥 **Invitations** | Invite toute ta team d'une touche, le popup Oui / Non est accepté tout seul |
| 🎬 **Macros** | Suites de clics enregistrées, sur une touche, en boucle si tu veux |
| 💬 **Messages** | Messages tout prêts envoyés d'une touche, ou automatiquement à intervalle |
| 💰 **Vente PNJ** | Vend tout seul les objets de ta liste au PNJ |
| ⌨️ **Raccourcis** | Clavier, molette ou boutons latéraux de la souris |
| 🔎 **Recherche rapide** | Une barre par-dessus le jeu pour tout lancer au clavier |

---

## 🪟 L'overlay

<p align="center">
  <img src="docs/images/overlay.png" alt="Les styles de l'overlay" width="900">
</p>

Un petit panneau posé **au-dessus de Dofus uniquement** (jamais au-dessus des autres applications),
déplaçable, avec ta team dans l'ordre de passage.

- **Le perso au premier plan est surligné en direct.** L'overlay suit chaque changement de fenêtre au
  moment où il arrive : bascule au clavier, Auto Click, clic dans la barre des tâches.
- **« À TOI »** s'affiche sur la ligne du perso dont c'est le tour, et disparaît à la fin du combat.
- **Interrupteurs** : AutoSwitch, AutoSkip et A-Trade, directement dans l'overlay.
- **Par perso** : AutoSkip et AutoSwitch de combat se règlent ligne par ligne. Clic droit sur une ligne
  pour activer / désactiver le perso.
- **Clic sur un pseudo** = focus direct sur sa fenêtre. **Clic sur DPF** = afficher / masquer la
  fenêtre principale.
- **Chrono de session** intégré, et indicateurs **AUTO** (macros en boucle) et **ARBRE N** (mode Dradidas).
- **6 styles** : Néon, Classique, Verre, Widget, Salon et Dock (horizontal).
- **Réglages** : taille, couleur et opacité du fond, couleur du texte, position verrouillée, **mode
  compact** (seulement le perso actif), affichable / masquable d'une touche.
- **Mode overlay seul** : la fenêtre principale se cache, seul l'overlay reste (depuis l'icône près de
  l'horloge, ou dès le démarrage).

---

## 🪟 Fenêtres, navigation et presets

<p align="center">
  <img src="docs/images/fenetres.png" alt="Onglet Fenêtres" width="900">
</p>

- **Détection automatique** de toutes tes fenêtres Dofus Retro, même après une mise à jour du client.
- **Ordre de passage par glisser-déposer** : attrape un perso, il suit la souris, lâche-le à sa place.
- **Presets d'ordre** (l'initiative d'une team, un split…) : enregistre l'ordre actuel, recharge-le d'un
  clic ou d'un raccourci. Le perso sur lequel tu étais reste devant.
- **Réordonner la barre des tâches** de Windows dans l'ordre de ta team.
- **Par perso** : Favori ⭐ (un seul), activer / désactiver, épingler au-dessus, renommer, **avatar**
  (portraits de classe, couleur, ou ta propre image, repris aussi sur l'icône de la fenêtre Dofus).
- **Tout réduire / tout restaurer** en un clic.
- **Navigation** : fenêtre suivante / précédente (fluide même en restant appuyé), **retour direct** sur
  la dernière fenêtre (comme un Alt + Tab entre tes deux derniers persos), **perso principal** (favori).
- **Bouton d'épingle** sur la barre de titre de chaque fenêtre Dofus (façon 4Tray), et **agrandissement
  automatique** des fenêtres au lancement.

<p align="center">
  <img src="docs/images/comptes.png" alt="Onglet Comptes" width="900">
</p>

L'onglet **Comptes** règle tout par perso d'un coup d'œil : activé, focus combat, focus échange,
AutoSkip, A-Trade, focus MP, Cupidité, Chance, Coffre.

---

## ⚔️ Combat : AutoSwitch, AutoSkip, buffs

<p align="center">
  <img src="docs/images/automatisations.png" alt="Onglet Automatisations" width="900">
</p>

- **AutoSwitch** : DPF bascule sur le bon perso **dès que c'est son tour**, en lisant les notifications
  Windows de Dofus. Aucune lecture de pixels : léger et fiable. Désactivable par perso.
- **AutoSkip** : passe le tour tout seul des persos cochés (touche « passer le tour » et délai réglables).
- **Focus échange / focus MP** : DPF peut aussi passer sur le perso qui reçoit une demande d'échange ou
  un message privé.
- **Auto-buffs de début de tour** : **Cupidité**, **Chance** et **Coffre** lancés tout seuls quand DPF
  bascule sur le perso en combat.
  - La cible est trouvée **par la couleur des cases ciblables** (mode tactique non coloré + « Mettre en
    valeur les cases ciblables » dans les options du jeu), dans la zone de jeu que tu définis.
  - Le **Coffre** se pose de préférence en bas à gauche, loin des monstres, et évite les **cases que tu
    as interdites** (jusqu'à 10).
  - Une **icône capturée** par sort permet de ne même pas essayer quand le sort est grisé.
  - Option : **passer le tour du poseur de coffre** dès que le coffre est posé.
  - Pré-touche optionnelle (Pelle, Sac Animé) avant le Coffre.
- **Mode Dradidas** (Sadida) : après Puissance Sylvestre, l'AutoSwitch ignore ce perso pendant le
  nombre de tours indiqué. L'overlay affiche « ARBRE N ».
- **Touche PANIQUE** : ferme DPF immédiatement et coupe tout.

---

## 🖱️ Clics de groupe : Auto Click, ALT + clic, déplacements

Tout ce qu'il faut pour jouer **toute ta team d'une seule main** :

- **Auto Click** : un raccourci et **tous tes persos cliquent au même endroit**, l'un après l'autre.
  - **Se déplacer** ensemble sur la map.
  - **Rejoindre un combat** (le clic est fait avec Shift, comme pour rejoindre en un clic).
  - **Parler à un PNJ**, **entrer dans un donjon**, passer une porte, valider un dialogue.
  - Le délai entre deux persos est réglable, et DPF attend que chaque fenêtre soit bien devant avant
    de cliquer : **aucun clic perdu**.
- **ALT + clic** : maintiens ALT et clique, **toute la team clique au même endroit**. Les deux boutons
  font la même chose, seule la façon change :
  - **ALT + clic gauche** : DPF **fait défiler tes fenêtres** et clique sur chacune, la tienne en
    dernier. Tu vois chaque perso passer devant.
  - **ALT + clic droit** : le clic part **en arrière-plan** sur toutes les fenêtres à la fois, **sans
    les faire défiler**. Tu restes sur ton perso, l'overlay aussi.
- **Mode déplacement** : chaque clic gauche passe au perso suivant, toute la team se déplace d'une seule
  main. Un bandeau prévient quand le mode est actif.
- **Déplacement aux flèches** : les flèches du clavier changent de map pour toute la team (Ctrl + flèche
  ou un raccourci pour retrouver les flèches normales, par exemple pour écrire dans le chat).
- **Shift + double-clic** en une touche, et **Ctrl + Shift maintenu** (ON / OFF) pour la sélection
  rapide à une main.

---

## 🏟️ Farm Arène

Une seule touche pour enchaîner un combat d'arène :

1. **Placement du meneur** sur sa case de départ.
2. **Rejoindre** : chaque perso rejoint le combat.
3. **Placement de la team** (optionnel) : chaque perso se place sur **sa** case.
4. **Prêt** sur tous les persos (clic sur le bouton, ou ta touche « Prêt » du jeu).

Les cases de chaque perso se capturent dans **Placement team**, avec des **presets de placement** pour
changer d'arène en un clic. Si tu changes de place dans l'arène, il suffit de recapturer « Rejoindre ».

---

## 🤝 Groupe, échanges et A-Trade

<p align="center">
  <img src="docs/images/echange.png" alt="Onglet Échange" width="900">
</p>

- **Invite de groupe** : une touche invite **tous tes persos** (`/invite pseudo`), et le popup Oui / Non
  est **accepté tout seul** sur chaque perso. Délais d'étape, de frappe et d'acceptation réglables.
- **Validation de l'échange** : quand tu valides l'échange sur un perso, l'autre valide aussi (position
  « Accepter » capturée une fois, fenêtres empilées).
- **A-Trade (AutoTrade par image)** : accepte les demandes d'échange **tout seul**, sans dépendre des
  notifications (qui sont bugguées sur les demandes répétées au même perso). DPF lit une petite zone de
  l'écran : dès qu'il voit le popup *« En attente de la réponse de &lt;pseudo&gt; »*, il **bascule sur
  la fenêtre du receveur, accepte, puis revient sur le lanceur**. Conçu pour consommer quasiment rien
  (le scan ne tourne que lorsque le popup est présent).
- **Valider l'échange** au clavier, sur la fenêtre au premier plan.

---

## 🎬 Macros, messages et vente au PNJ

<p align="center">
  <img src="docs/images/actions.png" alt="Onglet Actions (macros)" width="900">
</p>

- **Macros (onglet Actions)** : une ou plusieurs positions cliquées dans l'ordre, déclenchées par une
  touche.
  - **Rec** : enregistre les positions en cliquant directement dans le jeu.
  - Délai par position, **nombre de clics** (simple, double…), **cible** (fenêtre active ou toute la team).
  - **Clic en arrière-plan** (sans changer de fenêtre, instantané) ou avec bascule sur chaque perso.
  - **Répétition automatique** toutes les N secondes.
  - **Export / import** des macros pour les partager.

<p align="center">
  <img src="docs/images/messages.png" alt="Onglet Messages" width="900">
</p>

- **Messages** : des messages tout prêts (recrutement, groupe, commerce…), envoyés d'une touche dans la
  fenêtre choisie. DPF bascule sur la cible, envoie, puis revient sur ta fenêtre. Mode **auto** :
  le message part tout seul à intervalle.

<p align="center">
  <img src="docs/images/vente.png" alt="Onglet Vente PNJ" width="900">
</p>

- **Vente au PNJ** :
  - **Vente auto** : DPF clique lui-même chaque objet autorisé de la liste puis valide, jusqu'à ce qu'il
    n'en reste plus.
  - **Mode manuel** : tu cliques un objet, DPF valide la vente à ta place.
  - Liste **« Nom = prix »** des objets autorisés, vérification du nom de l'objet cliqué, et **suivi des
    ventes** (objets vendus et kamas reçus).

---

## ⌨️ Raccourcis, recherche rapide et confort

<p align="center">
  <img src="docs/images/raccourcis.png" alt="Onglet Raccourcis" width="900">
</p>

- **Raccourcis personnalisés (clavier + souris)** : fenêtre suivante / précédente, retour direct, perso
  favori, valider échange, chrono, overlay, A-Trade, presets… Tu peux aussi assigner la **molette** ou
  un **bouton latéral** de la souris (jamais le clic gauche / droit).
- **Recherche rapide** : une barre par-dessus le jeu. Tape quelques lettres (un perso, un preset,
  « autoskip », « farm », une macro, un onglet…), ↑ ↓ pour choisir, Entrée pour lancer.
- **Presets** : un raccourci par preset d'ordre, chargeable aussi depuis l'Accueil.
- **Accueil** : chrono de session, interrupteurs, ta team, ce qui tourne en ce moment et tes presets.
- **Actualités** : les dernières news de Dofus Retro, lisibles directement dans DPF.
- **Paramètres** : thème **sombre / clair**, couleur d'accent, densité, **5 langues** (français,
  anglais, espagnol, allemand, portugais), DPF au-dessus de Dofus, réduction dans la zone de
  notification, lancement au démarrage de Windows, **export / import** de la configuration,
  **réinitialisation** (avec sauvegarde automatique avant), vérification des mises à jour.
- **Debug** : journal de ce que fait DPF, mesures de temps de chaque action, et un bouton
  **Diagnostic** à copier pour le support.
- **Guide de démarrage** au premier lancement : notifications Windows à autoriser, réglages conseillés.

---

## 📸 Captures d'écran

<table>
  <tr>
    <td><img src="docs/images/accueil.png" alt="Accueil"></td>
    <td><img src="docs/images/accueil-clair.png" alt="Accueil, thème clair"></td>
  </tr>
  <tr>
    <td align="center"><sub>Accueil (thème sombre)</sub></td>
    <td align="center"><sub>Accueil (thème clair)</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/presets.png" alt="Presets"></td>
    <td><img src="docs/images/parametres.png" alt="Paramètres"></td>
  </tr>
  <tr>
    <td align="center"><sub>Presets</sub></td>
    <td align="center"><sub>Paramètres</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/guide.png" alt="Guide de démarrage"></td>
    <td><img src="docs/images/debug.png" alt="Debug"></td>
  </tr>
  <tr>
    <td align="center"><sub>Guide de démarrage</sub></td>
    <td align="center"><sub>Debug</sub></td>
  </tr>
</table>

---

## 🚀 Installation

DPF est un seul programme natif (`DPF.exe`) : rien à installer à côté, ni Python ni dépendances.

1. Sur la page **Releases** de GitHub, télécharge **`DofusPouletFlemmards-vX.Y.Z.zip`**.
2. Dézippe-le où tu veux.
3. Double-clique sur **`DPF.exe`**. 🎉

Ta configuration (`dpf_config.json`) est créée à côté de `DPF.exe`. Une config d'une ancienne version
de DPF posée au même endroit est reprise telle quelle.

### Dépannage
- **Windows SmartScreen bloque le lancement** → *Informations complémentaires* puis *Exécuter quand même*.
- **DPF démarre en « Aperçu »** → un autre DPF est déjà ouvert (regarde aussi près de l'horloge, dans la
  zone de notification). Ferme-le, puis relance celui-ci : un seul DPF à la fois pose les raccourcis.
- **L'AutoSwitch ne bascule plus** → voir [Problèmes de notifications](#-problèmes-de-notifications-autoswitch).
- **Un souci ?** Onglet **Debug** → **Diagnostic**, puis **Copier** : tout ce qu'il faut pour le support.

---

## 🔔 Problèmes de notifications (AutoSwitch)

L'AutoSwitch et l'AutoSkip se déclenchent sur les **notifications Windows de Dofus** (« C'est à ton
tour », MP). DPF ne les crée pas, il les lit : si Dofus n'en envoie pas, DPF ne peut pas basculer.
Suis les étapes dans l'ordre, en t'arrêtant dès que ça remarche.

### 1. Savoir d'où vient le problème
Ferme DPF, mets une fenêtre Dofus en arrière-plan et fais-toi envoyer un MP (ou attends ton tour en
combat). Dofus n'envoie de notification que si sa fenêtre **n'est pas** au premier plan.
- **La bannière s'affiche** → Dofus va bien, relance DPF et regarde l'onglet **Debug** (étape 6).
- **Rien ne s'affiche** → le blocage est côté Windows ou Dofus : étapes 2 à 5.

> Avec DPF ouvert, il est normal de ne voir **aucune** bannière : avec « Supprimer la bannière »,
> DPF la lit puis l'efface aussitôt.

### 2. Les réglages en jeu
Dans les options de Dofus Retro, vérifie que les notifications sont activées (sur chaque compte).

### 3. Les réglages de Windows
**Paramètres → Système → Notifications** :
- **Notifications** activé, **Ne pas déranger** désactivé.
- **Activer automatiquement Ne pas déranger** : décoche **« Lors de l'utilisation d'un jeu »** et
  **« Lors de l'utilisation d'une application en mode plein écran »** (Windows 11 les coche souvent
  tout seul).
- Dans la liste des applis, **Dofus Retro** (ou **Ankama Launcher**) doit être activé, avec
  **« Afficher les notifications dans le centre de notifications »** coché.

### 4. Pas de mode administrateur
Les applis lancées en administrateur n'affichent souvent pas leurs notifications. Clic droit sur le
raccourci de l'**Ankama Launcher** (puis sur l'exe de **Dofus Retro**) → **Propriétés** →
**Compatibilité** : décoche **« Exécuter ce programme en tant qu'administrateur »** (et dans
« Modifier les paramètres pour tous les utilisateurs »). Lance le launcher et DPF **normalement**.

### 5. Remettre à zéro la base des notifications de Windows
C'est la solution quand les notifications des autres applis (Discord, mails…) marchent mais **plus
aucune** de Dofus, même après une réparation du jeu : la base où Windows range les notifications
de chaque appli est abîmée.

> ⚠️ Tous tes réglages de notifications (toutes applis) reviennent par défaut.

1. Ferme Dofus et DPF.
2. Clic droit sur **Démarrer** → **Terminal (administrateur)** (ou **Windows PowerShell (admin)**).
3. Colle la première ligne (clic droit ou **Ctrl + V**) puis **Entrée** :
   ```powershell
   Get-Service WpnUserService* | Stop-Service -Force
   ```
4. Colle la deuxième ligne puis **Entrée** :
   ```powershell
   Rename-Item "$env:LOCALAPPDATA\Microsoft\Windows\Notifications\wpndatabase.db" "wpndatabase.old"
   ```
   Pas de texte rouge = c'est bon. En cas d'erreur « fichier utilisé par un autre processus »,
   recolle la première ligne puis tout de suite la deuxième.
5. **Redémarre le PC** : Windows recrée une base propre. Relance Dofus et teste un MP.

Pour revenir en arrière : supprime le nouveau `wpndatabase.db` et renomme `wpndatabase.old` en
`wpndatabase.db` (service arrêté, comme à l'étape 3). Quand tout remarche, `wpndatabase.old` peut
être supprimé.

### 6. Lire le Debug de DPF
Au lancement, le **Debug** doit afficher **« Accès aux notifications accordé »**. Ensuite, à chaque
tour :
- `NOTIF [COMBAT] <perso> - …` puis `✓ Combat : focus <perso>` → tout marche.
- `NOTIF …` puis une ligne `✗` → la raison est écrite (perso désactivé, AutoSwitch coupé, pseudo
  non reconnu…).
- **Aucune ligne `NOTIF`** → aucune notification n'est arrivée jusqu'à DPF : reprends à l'étape 1.

Pour aller plus loin, **`dpf_notif_log.txt`** (à côté de `dpf_config.json`) liste **chaque**
notification vue par DPF, de toutes les applis (lignes `SEEN`). Si celles de Discord y sont mais
jamais celles de Dofus, c'est que Dofus n'envoie rien (étapes 2 à 5).

---

## 🔄 Mises à jour

Au lancement, DPF regarde s'il existe une version plus récente sur GitHub. Si oui, une fenêtre te le
dit, avec les notes de version. Tu peux aussi vérifier à la main : **Paramètres → Version installée →
Vérifier**.

**Mise à jour en un clic** : clique **« Mettre à jour maintenant »** (ou **« Mettre à jour vers … »**
dans les Paramètres). DPF :
1. télécharge la nouvelle version depuis GitHub ;
2. **vérifie son empreinte SHA-256** avec le fichier `shasums.txt` de la release : si elle ne
   correspond pas (fichier corrompu ou modifié), **rien n'est installé** ;
3. remplace `DPF.exe` et les fichiers livrés avec, **sans jamais toucher à tes réglages**
   (`dpf_config.json`, sauvegardé en plus dans `dpf_config.avant-maj.json`), ni à tes images
   d'avatars (`dpf_avatars`, `dpf_portraits`) ;
4. redémarre tout seul sur la nouvelle version.

Le téléchargement peut être annulé à tout moment ; en cas d'échec, ta version actuelle reste
intacte.

**À la main** (si tu préfères) : bouton **« Ouvrir GitHub »**, télécharge le nouveau zip et remplace
ton `DPF.exe` par le nouveau (DPF fermé). Garde ton `dpf_config.json` à côté : tous tes réglages sont
repris.

---

## 🔐 Vérifier le fichier (SHA-256 et VirusTotal)

Ne télécharge DPF **que depuis la page Releases de ce dépôt**. Pour vérifier que ton fichier est bien
l'original, compare son empreinte SHA-256 avec celle du tableau ci-dessous. Dans PowerShell :

```powershell
Get-FileHash .\DofusPouletFlemmards-v5.3.0.zip -Algorithm SHA256
```

Le lien VirusTotal montre l'analyse du même fichier par les antivirus.

<!-- HASHES:START -->
<!-- Rempli tout seul par 2-Preparer-release.bat à chaque nouvelle version. -->
<!-- HASHES:END -->

---

## 🎮 Utilisation

1. Lance tes fenêtres **Dofus Retro**, puis DPF.
2. Onglet **Fenêtres** : tes persos sont détectés tout seuls. Renomme, réorganise (glisser-déposer),
   mets-en un en favori ⭐, ou enregistre un **preset d'ordre**.
3. Onglet **Échange** : capture la **Position « Oui »** et **« Accepter »** (survole le bouton dans le
   jeu et clique). Les fenêtres doivent être **empilées au même endroit**.
4. Active **A-Switch / A-Skip / A-Trade** depuis l'overlay (ou les onglets).
5. Crée tes **macros**, **raccourcis** et **messages** dans les onglets dédiés.

### Régler l'A-Trade (par image)
1. Onglet **Échange → AutoTrade par image** → coche **Activer A-Trade**.
2. Mets un fichier **`<pseudo>.png`** par perso dans le dossier `SCREENSHOT-ECHANGE`
   (bouton *Ouvrir le dossier*). Ce sont des captures du **nom du perso** tel qu'il apparaît dans le popup.
3. Clique **« Sélectionner la zone (glisser) »** et entoure le **nom** dans le popup
   *« En attente de la réponse de … »* (prends large : le texte est centré, sa position bouge selon la
   longueur du pseudo).
4. Vérifie que **Position « Oui »** (en haut) tombe bien sur le bouton « Oui » de la demande.
5. Bouton **« Diagnostic A-Trade »** (pendant un échange) = écrit dans l'onglet **Debug** ce que DPF voit,
   pratique pour régler.

---

## 💬 Contact & support

Créé par **scaryztw**, Discord : **scaryztw**
GitHub : https://github.com/scaryztw/DofusPouletFlemmards

---

<p align="center"><sub>Projet communautaire, non affilié à Ankama. Utilise-le à tes risques selon les CGU du jeu.</sub></p>

<p align="center">
  <a href="https://slint.dev"><img src="https://slint.dev/logo/slint-logo-small-light.svg" alt="Made with Slint" height="28"></a><br>
  <sub>Interface faite avec <a href="https://slint.dev">Slint</a> (licence Royalty-free : ce badge sur la page de téléchargement remplace la mention dans l'app).</sub>
</p>
