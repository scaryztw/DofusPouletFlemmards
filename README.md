<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="dpf-banner-dark.png">
    <img src="dpf-banner-light.png" alt="DofusPouletFlemmards" width="520">
  </picture>
</p>

<p align="center">
  <strong>L'assistant multicompte des flemmards pour Dofus Retro.</strong><br>
  Toute ta team, sans courir d'une fenêtre à l'autre. Gratuit, léger, rien à configurer pour commencer.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-5.3.3-BF5AF2">
  <img src="https://img.shields.io/badge/100%25-Rust-B7410E">
  <img src="https://img.shields.io/badge/OS-Windows%2010%20%2F%2011-0078D6">
  <img src="https://img.shields.io/badge/langues-FR%20%C2%B7%20EN%20%C2%B7%20ES%20%C2%B7%20DE%20%C2%B7%20PT-30D158">
</p>

<h3 align="center">
  <a href="https://github.com/scaryztw/DofusPouletFlemmards/releases/latest">⬇️ Télécharger DPF</a>
</h3>

## 🎬 DPF en 1 min 41

<p align="center">
  <a href="https://youtu.be/7R1QiYl2ne0"><img src="docs/images/video.png" alt="Voir la vidéo de présentation de DPF" width="900"></a><br>
  <sub>Clique l'image pour lancer la vidéo sur YouTube.</sub>
</p>

---

## 📑 Sommaire

- [En un coup d'œil](#-en-un-coup-dœil)
- [Installation](#-installation)
- [L'overlay](#-loverlay)
- [Combat](#-combat)
- [Un clic pour toute la team](#-un-clic-pour-toute-la-team)
- [Ta team](#-ta-team)
- [Les corvées](#-les-corvées)
- [La carte](#-la-carte)
- [Craft et HDV](#-craft-et-hdv)
- [Chronomètre de donjon](#-chronomètre-de-donjon)
- [Apparence](#-apparence)
- [Raccourcis et confort](#-raccourcis-et-confort)
- [Un souci ?](#-un-souci-)
- [Mises à jour](#-mises-à-jour)
- [Vérifier le fichier](#-vérifier-le-fichier)
- [Contact](#-contact)

---

## ✨ En un coup d'œil

| | Ce que DPF fait pour toi |
|---|---|
| 🪟 **Overlay** | Ta team par-dessus le jeu : un clic sur un nom, et tu es sur ce perso |
| ⚔️ **AutoSwitch** | En combat, le perso dont c'est le tour passe devant tout seul |
| ⏭️ **AutoSkip** | Le tour des persos cochés est passé tout seul |
| 🤝 **Rejoindre le combat** | Un perso attaque, les autres le rejoignent |
| 🖱️ **Auto Click** | Un clic, et toute la team fait pareil : se déplacer, parler au PNJ, entrer en donjon |
| 👥 **Invitations et échanges** | Toute la team invitée d'une touche, échanges entre tes persos acceptés tout seuls |
| 🎬 **Macros, messages, vente au PNJ** | Chaque corvée a sa page |
| 🗺️ **Carte interactive** | Où pousse chaque ressource, les zaaps, tes trajets, tes persos |
| 💰 **Craft et HDV** | Crafter ou acheter ? DPF compare les prix et te répond |
| ⏱️ **Chronomètre** | Chaque salle du donjon comparée à ton record |
| 🎨 **8 thèmes** | Dont un aux couleurs du jeu : le logo, l'icône et l'overlay suivent |

> 🔒 DPF **lit** ce que le serveur envoie à ton jeu et simule des clics et des touches. Il n'envoie rien
> au serveur et ne modifie ni le jeu, ni ses fichiers.

---

## 🚀 Installation

1. Installe **[Npcap](https://npcap.com/#download)** (gratuit) avec les options par défaut. Sans lui,
   DPF ne voit ni les tours, ni les échanges, ni les prix.
2. Sur la page **[Releases](https://github.com/scaryztw/DofusPouletFlemmards/releases/latest)**,
   télécharge **`DofusPouletFlemmards-vX.Y.Z.zip`** et dézippe-le où tu veux.
3. Lance **`DPF.exe`**.
4. **Ensuite seulement**, connecte tes persos.

> ⚠️ **DPF d'abord, tes persos après.** C'est à la connexion que DPF lit leur niveau, leurs pods et leur
> initiative. S'ils étaient déjà en jeu, déconnecte-les et reconnecte-les.

Au premier lancement, un guide te montre comment bien démarrer.

<p align="center">
  <img src="docs/images/accueil.png" alt="L'accueil de DPF, avec la team" width="900">
</p>

---

## 🪟 L'overlay

<p align="center">
  <img src="docs/images/overlay.png" alt="L'overlay sur le jeu : perso actif à gauche, « À TOI » en combat à droite" width="900">
</p>

Un petit panneau posé au-dessus de Dofus, et jamais au-dessus de tes autres applis.

- **Clique un nom** : sa fenêtre passe devant, même avec Chrome ou Discord ouverts par-dessus.
- **« À TOI »** s'allume en vert sur le perso dont c'est le tour (en or avec le thème Émeraude).
- **AutoSwitch** et **AutoSkip** s'allument et s'éteignent depuis l'overlay, pour tous ou perso par perso.
- **Une icône par perso** : portrait de classe, icône ou image de ton choix, la même que dans la page Comptes.
- Taille et opacité réglables, mode compact, position verrouillée.

**Deux styles : la liste ou la barre.** Ils prennent les couleurs de ton thème.

<p align="center">
  <img src="docs/images/overlay-themes.png" alt="L'overlay en liste, dans les 8 thèmes" width="900">
</p>

<p align="center">
  <img src="docs/images/overlay-barre.png" alt="L'overlay en barre, dans 4 thèmes" width="900">
</p>

---

## 🥊 Combat

<p align="center">
  <img src="docs/images/confort.png" alt="La page Confort jeu" width="900">
</p>

- **AutoSwitch** : le début de chaque tour est lu sur le serveur. Le bon perso passe devant tout de suite.
- **AutoSkip** : passe le tour des persos cochés. Mets **la même touche « passer le tour »** dans le jeu et
  dans DPF.
- **Rejoindre le combat** : quand un perso attaque, ceux qui sont sur la même map le rejoignent.
- **Buffs de début de tour** : Cupidité, Chance et Coffre lancés tout seuls.
- **Mode Dradidas** : l'arbre du Sadida ne prend plus le focus pendant ses tours.
- **Farm Arène** : placement, rejoindre et « Prêt » sur toute la team, d'une seule touche.

---

## 👆 Un clic pour toute la team

- **Auto Click** : une touche, et tous tes persos cliquent au même endroit. Pour se déplacer, parler à un
  PNJ, entrer en donjon, ou rejoindre un combat avec la souris posée sur l'épée du lanceur.
- **ALT + clic gauche** : pareil, en faisant défiler les fenêtres. **ALT + clic droit** : sans quitter la
  tienne.
- **Flèches du clavier** : toute la team change de map.
- **Turbo clic droit** : maintiens le clic droit, il se répète tout seul.

---

## 👥 Ta team

<p align="center">
  <img src="docs/images/comptes.png" alt="La page Comptes" width="900">
</p>

- **Comptes** : qui fait quoi, d'un coup d'œil. Clique le titre d'une colonne pour toute la team.
- **Avatars** : portrait de classe, icône, couleur ou ta propre image, repris dans la barre des tâches.
- **Ordre des fenêtres** : glisser-déposer, **tri par initiative**, et des **presets** à charger d'une touche.
- **Inviter le groupe** : toute la team invitée d'un clic, les invitations acceptées toutes seules.
- **Échanges** entre tes persos : demandes acceptées toutes seules, et validation des deux côtés.

<table>
  <tr>
    <td><img src="docs/images/fenetres.png" alt="Ordre des fenêtres"></td>
    <td><img src="docs/images/echange.png" alt="Échange"></td>
  </tr>
  <tr>
    <td align="center"><sub>Ordre des fenêtres</sub></td>
    <td align="center"><sub>Échange</sub></td>
  </tr>
</table>

---

## 🧹 Les corvées

<table>
  <tr>
    <td><img src="docs/images/actions.png" alt="Actions"></td>
    <td><img src="docs/images/messages.png" alt="Messages"></td>
    <td><img src="docs/images/vente.png" alt="Vente au PNJ"></td>
  </tr>
  <tr>
    <td align="center"><sub>Actions</sub></td>
    <td align="center"><sub>Messages</sub></td>
    <td align="center"><sub>Vente au PNJ</sub></td>
  </tr>
</table>

- **Actions** : enregistre une suite de clics, rejoue-la d'une touche, sur un perso ou toute la team.
- **Messages** : recrutement, commerce… envoyés d'une touche, ou tout seuls à intervalle régulier.
- **Vente au PNJ** : DPF vend les objets de ta liste et compte tes kamas.

---

## 🧭 La carte

<p align="center">
  <img src="docs/images/carte.png" alt="La carte interactive" width="900">
</p>

- **Ressources** : choisis un métier, coche ce que tu cherches, la carte te montre où ça pousse.
- **Lieux** : zaaps, zaapis, banques, ateliers, donjons…
- **Trajets** : trace ta tournée, laisse DPF t'en proposer une, ou enregistre-la en jouant.
- **Tes persos** sont affichés là où ils sont, et la carte peut se **détacher** à côté du jeu.

---

## 💰 Craft et HDV

<p align="center">
  <img src="docs/images/craft.png" alt="La page Craft" width="900">
</p>

À l'HDV, clique l'objet et ses ingrédients : DPF retient les prix. Il te dit s'il vaut mieux **crafter ou
acheter**, quels lots prendre (1, 10, 100 ou « Au mieux »), et ce que rapporte la revente, **taxe déduite**.

---

## ⏰ Chronomètre de donjon

<p align="center">
  <img src="docs/images/chronometre.png" alt="Le chronomètre de donjon" width="900">
</p>

Il part quand ton premier perso entre et s'arrête quand le dernier sort. Un temps par salle, comparé à ton
**record** : vert en avance, orange en retard.

Tu peux le **détacher** : une petite fenêtre sans bordure Windows, aux couleurs de ton thème, que tu poses
où tu veux par-dessus le jeu.

<p align="center">
  <img src="docs/images/chronometre-detache.png" alt="Le chronomètre détaché, thèmes DPF et Retro" width="700">
</p>

---

## 🎨 Apparence

<p align="center">
  <img src="docs/images/themes.png" alt="Les 8 thèmes de DPF" width="900">
</p>

- **8 thèmes** : DPF, Retro (les couleurs du jeu), Émeraude, Pourpre, Turquoise, Ocre, Ivoire et Ébène. Le
  logo, l'icône, l'overlay et les fenêtres détachées suivent.
- **Couleur d'accent** : garde celle du thème ou choisis la tienne.
- **Densité** : compact, normal ou confort.
- **Une interface épurée** : un menu court, et les explications rangées dans les « ? ».

➡️ Tout se règle dans **Paramètres**.

---

## 🔧 Raccourcis et confort

<table>
  <tr>
    <td><img src="docs/images/raccourcis.png" alt="Les raccourcis"></td>
    <td><img src="docs/images/parametres.png" alt="Les paramètres"></td>
  </tr>
  <tr>
    <td align="center"><sub>Raccourcis clavier et souris</sub></td>
    <td align="center"><sub>Paramètres</sub></td>
  </tr>
</table>

- **Raccourcis** : clavier, molette ou boutons latéraux de la souris.
- **Recherche rapide** : une barre par-dessus le jeu pour tout lancer au clavier.
- **Touche PANIQUE** : ferme DPF et coupe tout, tout de suite.
- **5 langues** : français, anglais, espagnol, allemand, portugais.

---

## 🩹 Un souci ?

- **DPF ne voit pas les tours, les niveaux ou les pods** → vérifie que **Npcap** est installé, puis lance
  DPF **avant** de connecter tes persos.
- **AutoSkip ne passe pas le tour** → la touche « passer le tour » doit être la même dans le jeu et dans DPF.
- **Windows SmartScreen bloque le lancement** → *Informations complémentaires*, puis *Exécuter quand même*.
- **« DPF est déjà lancé. »** → regarde près de l'horloge, dans la zone de notification.
- **Autre chose** → page **Debug**, bouton **Diagnostic**, puis **Copier** : tout est prêt pour le support.

---

## 🔄 Mises à jour

Au lancement, DPF regarde s'il existe une version plus récente et te montre ce qui change. Tu peux aussi
vérifier à la main dans les **Paramètres**.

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

**À la main** : télécharge le nouveau zip et remplace ton `DPF.exe`, DPF fermé. Garde ton
`dpf_config.json` à côté : tous tes réglages sont repris.

---

## 🔐 Vérifier le fichier

Ne télécharge DPF **que depuis la page Releases de ce dépôt**. Pour vérifier que ton fichier est bien
l'original, compare son empreinte SHA-256 avec celle du tableau :

```powershell
Get-FileHash .\DofusPouletFlemmards-v5.3.3.zip -Algorithm SHA256
```

Le lien VirusTotal montre l'analyse du même fichier par les antivirus.

<!-- HASHES:START -->
<!-- Rempli tout seul par 2-Preparer-release.bat a chaque nouvelle version. -->
### v5.3.3

| Fichier | SHA-256 | VirusTotal |
|---|---|---|
| `DofusPouletFlemmards-v5.3.3.zip` | `0278a69a5b7a5f4b93e6eb0d04bc2a658b97b6897eb0d2a187324a3faf70917f` | [lien](https://www.virustotal.com/gui/file/0278a69a5b7a5f4b93e6eb0d04bc2a658b97b6897eb0d2a187324a3faf70917f) |
| `DPF.exe` | `427d8a0c6ed3491414512d571e809a19802bf54e44d67244fbb5307764ae6160` | [lien](https://www.virustotal.com/gui/file/427d8a0c6ed3491414512d571e809a19802bf54e44d67244fbb5307764ae6160) |

### v5.3.2

| Fichier | SHA-256 | VirusTotal |
|---|---|---|
| `DofusPouletFlemmards-v5.3.2.zip` | `9476560ff3cb9ad05ae80197b0be471966f63b9c7123c4fcf3f2f31c51a77cb2` | [lien](https://www.virustotal.com/gui/file/9476560ff3cb9ad05ae80197b0be471966f63b9c7123c4fcf3f2f31c51a77cb2) |
| `DPF.exe` | `a626671f90446229b0f0686cfa91997879f481c02029c3470496f7ae78636102` | [lien](https://www.virustotal.com/gui/file/a626671f90446229b0f0686cfa91997879f481c02029c3470496f7ae78636102) |
<!-- HASHES:END -->

---

## 💬 Contact

Créé par **scaryztw** · Discord : **scaryztw**

---

<p align="center"><sub>Projet communautaire, non affilié à Ankama. Utilise-le à tes risques selon les CGU du jeu.<br>
Les noms de persos visibles sur les images sont inventés.</sub></p>

<p align="center">
  <a href="https://slint.dev"><img src="https://slint.dev/logo/slint-logo-small-light.svg" alt="Made with Slint" height="28"></a><br>
  <sub>Interface faite avec <a href="https://slint.dev">Slint</a> (licence Royalty-free : ce badge sur la page de téléchargement remplace la mention dans l'app).</sub>
</p>
