# P4can-No-Reboot

> Une petite chose réparée : avec le mode « véhicule banni + restauration TLSSC » actif,
> l'écran véhicule n'a plus besoin d'un redémarrage manuel à chaque mise sous tension.

Firmware prêt à flasher pour la carte Tesla CAN **Waveshare ESP32-P4 WiFi6 3×TWAI**
(32 Mo de flash), basé sur
[P4can-universal-unlock](https://github.com/06066060606060/P4can-universal-unlock)
`v3.29.3`. Les fichiers `.bin` compilés sont à la racine ; l'arborescence source est dans
[`source/`](source/).

**L'interface est en chinois par défaut** ; le sélecteur de langue en haut à droite permet de passer en anglais.

> [!TIP]
> **Envie de voir l'interface sans flasher ?** Une **page simulée** est fournie :
> [`source/sim/p4can-sim.html`](source/sim/p4can-sim.html) — téléchargez-la et ouvrez-la dans un navigateur
> (un clic sur GitHub n'affiche que le code source, c'est normal).
> Elle embarque un faux backend, ne nécessite aucune carte, ne se connecte jamais à une vraie voiture et
> affiche une bannière « SIMULATION » bien visible en haut. Vous pouvez cliquer sur tous les réglages :
> c'est une démo d'interface qui **ne peut modifier aucun véhicule réel**. Les vrais fichiers à flasher
> sont les `.bin` de la racine.

> [!WARNING]
> **Carte 32 Mo de flash uniquement** (Waveshare ESP32-P4-WIFI6 / rev3.2). La table de partitions
> `app5M_fat24M_32MB` ne tient pas sur une carte 16 Mo — flasher cette image sur 16 Mo **rend la carte
> inutilisable**, et il faudra passer par USB pour la récupérer.

---

## Nouveautés (v3.29.3-kl22)

**[中文](README.md) · [English](README.en.md)**

La dernière version est sur la [page Releases](https://github.com/baicyber/P4can-No-Reboot/releases/latest) ;
le tag actuel est `v3.29.3-kl22`.

Nouveautés depuis la release précédente `v3.29.3-chiptemp`, entièrement compilées et vérifiées ;
toutes les fonctions existantes — nouvelle interface, page d'éclairage, remappage CAN GPIO,
correctifs anti-redémarrage, température du chipset — sont conservées :

- **Summon à distance illimitée (le point principal)** : la voiture visait jusqu'ici la position transmise par votre téléphone, rafraîchie seulement toutes les dix secondes ou plus — quand elle se figeait, la voiture s'arrêtait au bout d'une trentaine de mètres. Elle utilise désormais sa propre position, renvoyée dix fois par seconde : ce plafond de 30 m disparaît, et l'ancienne limite de distance dans les réglages est elle aussi levée.
- **Changement de rapport automatique, nouveau moteur** : maintenez le frein et tournez le volant à gauche ou à droite — le rapport change tout seul. Les anciennes voitures parlent `0x229`, la Model 3 rafraîchie / le nouveau Model Y parlent `0x678`, détection automatique ; un changement par appui sur le frein, et en P il attend que le feu stop s'allume réellement. L'ancien moteur est supprimé intégralement, sans retour arrière.
- **Sièges avant : réglage / mémorisation** : maintenez les flèches du panneau pour déplacer le siège, enregistrez deux positions, rappelez-les d'un geste ; rien ne bouge si le siège est vide ou la ceinture non bouclée. L'auteur l'a étiqueté « en cours de mise au point » — le retour de position reste à confirmer sur véhicule réel.
- **Traductions complétées** : environ soixante-dix chaînes encore en anglais sont traduites, les motifs de refus et les lignes d'état se lisent maintenant normalement.

Les changements d'éclairage / d'interface ci-dessous datent de `v3.29.3-chiptemp` et sont tous conservés :

- **Température du chipset de la carte dans la barre supérieure** : ajout de `board_temp.h` et de
  `/api/system/chip-temp` ; la barre affiche désormais la température de l'ESP32-P4 de la carte
  P4-CAN au lieu de celle de la batterie.
- **Brouillard arrière : double clic sur la molette gauche** : deux pressions dans une fenêtre de
  1 s ; le bit de volume `d2` n'est plus lu, la musique n'est plus baissée. L'ancien geste reste
  disponible en option.
- **Quatre déclencheurs de strobe pour les feux de route** (Réglages → Éclairage) :
  - *Triple-pull* (par défaut) : tirer 3 fois rapidement le levier, arrêt automatique après la durée choisie (0 = arrêt manuel).
  - *Maintenir le levier* : le strobe démarre sur PULL et s'arrête au relâchement ; la priorité sécurité du PUSH vers l'extérieur est conservée, la durée n'est pas utilisée.
  - *Molette gauche x4* : presser 4 fois la molette gauche (lecture/pause) pour démarrer, 4 fois de nouveau pour arrêter — le seul mode disponible sur les **Highland / Juniper** sans levier.
  - *Triple-pull + maintien* : les deux gestes fonctionnent ensemble (les impulsions courtes comptent pour le triple-pull, un maintien réel de 220 ms ou plus bascule en mode maintien).
- **Les véhicules sans levier ne sont plus grisés** : l'interrupteur de strobe fonctionne dès que la voiture diffuse `0x3C2 MUX1`, et le déclencheur retombe automatiquement sur *Molette gauche x4* quand il n'y a pas de levier.
- **Vitesse de strobe réglable** : un curseur règle 40-250 ms par demi-période (env. 2-12,5 Hz), 70 ms par défaut, à gauche = plus rapide. Corrige aussi les trois causes de scintillement irrégulier : dérive de phase, battement manqué à l'échéance et attente de 20 ms après un échec d'émission.
- **Correction du rebond au défilement lent** : le garde-fou du viewport reste actif pendant le
  défilement continu ; un swipe lent n'est plus ramené en arrière quand la barre d'adresse mobile
  se réduit.

Les fonctions accumulées des versions WiFi6 à WiFi9 sont toutes conservées : durées de strobe 2–15 s
et arrêt manuel, veille automatique du point d'accès Wi-Fi, Wi-Fi rétabli à la mise sous tension,
interrupteur général Wi-Fi, et correction du toggle de réglages qui revenait à off à cause du polling.

> [!IMPORTANT]
> **Les réglages SmartShift reviennent aux valeurs par défaut après le flash** — le moteur et sa clé de stockage ont changé tous les deux, les anciens réglages ne sont pas repris. Ouvrez une fois « Réglages → SmartShift » après le flash ; par défaut : 5 km/h, coupure dure à 10 km/h, refroidissement 1000 ms, un changement par appui sur le frein.

> [!NOTE]
> Cette version contient du code porté depuis la source interne de l'auteur : **seuls les fichiers
> `.bin` compilés sont publiés, cette source n'est pas rendue publique**. Le correctif minimal
> anti-redémarrage TLSSC reste dans le [PR #15 en amont](https://github.com/06066060606060/P4can-universal-unlock/pull/15).

Voir [Téléchargement](#téléchargement) ci-dessous ; après flashage, vérifiez le numéro de version
affiché en haut de la page.

---

## Le bug corrigé

**Symptôme.** Avec « véhicule banni + restauration TLSSC » actif, il fallait redémarrer manuellement
l'écran à chaque mise sous tension pour retrouver TLSSC.

**Cause.** La restauration TLSSC ne faisait qu'un read-modify-rewrite de `0x331` : la voiture envoie
une trame, nous la modifions. Mais l'écran lit et verrouille sa configuration DAS **une seule fois,
au démarrage**. Si aucune trame `0x331` modifiée n'est présente sur le bus à cet instant, il verrouille
l'état « banni » et seul un redémarrage manuel le fait relire. La documentation du projet Flipper
en amont le signale directement comme « Triggers MCU reboot ».

**Correctif** — avancer la patch avant la lecture de l'écran au démarrage :

| Étape | Action |
|---|---|
| Mise en cache | stocker la charge utile `0x331` patchée dans le NVS (au plus une écriture par cycle, pour préserver la flash) |
| Replay | à CAN B prêt, ouvrir une fenêtre de 60 s et rejouer la trame à 10 Hz sans attendre la voiture |
| Céder la place | si la voiture envoie elle-même `0x331` (trame fraîche sous 2 s), s'arrêter immédiatement et revenir au read-modify-rewrite |
| Terminer | s'arrêter définitivement à l'expiration de la fenêtre ou après 600 trames — jamais de replay infini |

Cela n'agit que lorsque **les deux** réglages « véhicule banni » et « restauration TLSSC » sont actifs ;
sans trame en cache, rien n'est envoyé ; et cela passe par les mêmes barrages TX / suspension admin /
USB passif / epoch que toute autre injection.

**Correctif ultérieur** : l'occasionnel « 1 échec » n'était pas une trame perdue, mais une collision de
verrou TX avec l'injection stroboscope/AP renvoyant `ESP_ERR_TIMEOUT`. C'est maintenant compté comme
un « cède la place » (pas un échec) et retenté au cycle suivant ; le code d'erreur est passé de
`int8_t` à `int16_t` pour ne plus être tronqué.

**Activé par défaut depuis v3.29.3-nr2.** Une installation neuve, comme une mise à jour depuis nr1,
démarrent avec l'anti-redémarrage TLSSC actif. Désactivez-le dans « Plus de fonctions → Anti-redémarrage
TLSSC » si vous ne le souhaitez pas ; ce choix est mémorisé.

**nr3 corrige aussi** l'interrupteur « Nag Killer » de la page d'accueil qui refusait de s'activer
(« Settings could not be saved ») en présence d'un ancien snapshot NAG corrompu — auparavant, seul un
reset complet d'usine permettait de s'en sortir. Un snapshot neuf validé peut désormais écraser la
mauvaise donnée, en effaçant le verrou d'erreur de lecture seulement après une écriture réussie —
**plus besoin de reset**. Un NVS réellement non inscriptible signale toujours une erreur.

**Comment vérifier.** La ligne d'état sous « Plus de fonctions → TLSSC » affiche : désactivé /
prérequis manquant / en attente de la première trame / la voiture envoie / N trames rejouées.
L'API `status.eapNr` expose `enabled`, `prereq`, `cacheValid`, `cacheHex`, `stockRx`, `replayOk`,
`replayFail`, `burst`, `lastErr`.

**Ce qui est garanti :** si notre CAN démarre avant que l'écran ne lise sa configuration, celui-ci
voit le `0x331` `SELF_DRIVING` et n'a pas besoin de redémarrage manuel. Même si l'écran lit plus tard,
la trame en cache reste sur le bus pendant la fenêtre.

**Ce qui n'est pas garanti :** si le `0x331` de ce véhicule est émis en continu (nous cédons alors la
place et passons en read-modify-rewrite) et que l'écran a fini de lire sa configuration avant que
notre CAN ne démarre, ce cycle-là nécessite toujours un redémarrage manuel — c'est une question de
timing du bus, que le logiciel ne peut pas corriger. Jugez sur le véhicule réel avec `stockRx` /
`replayOk` / `cacheHex`.

### Fonctions incluses au passage

Page d'éclairage (v3.35.8 de l'auteur), page « Plus de fonctions », mise à jour OTA dans le navigateur,
relais Wi-Fi, page de capture de trames, interface bilingue (pour l'instant chinois/anglais).

> [!NOTE]
> D'anciennes versions expérimentales `shift1` (remappage CAN GPIO + SmartShift) avaient été retirées
> pour des problèmes de compatibilité de connexion. SmartShift et CAN GPIO sont de retour dans la
> dernière version `v3.29.3-kl22` (les enregistrements GPIO NVS corrompus
> retombent sur les broches par défaut, corrigeant le « ne se connecte pas »). Utilisez la dernière
> version de Releases.

---

## Téléchargement

**Dernière version (recommandée)** — à télécharger sur la
[page Releases](https://github.com/baicyber/P4can-No-Reboot/releases/latest) :

| Fichier | Taille | Usage |
|---|---|---|
| `P4can-No-Reboot-v3.29.3-kl22-ota.bin` | 1 611 584 B (1,54 Mo) | **Mises à jour courantes.** Partition app uniquement, rollback en cas d'échec |
| `P4can-No-Reboot-v3.29.3-kl22-full.bin` | 33 554 432 B (32 Mo) | **Premier flash / récupération.** Image complète avec bootloader et table de partitions |

Checksums (dernière version, vérifiés) :

| Fichier | sha256 |
|---|---|
| OTA | `cdf01309cab3203bdea347eec71903785fd25c24b2012c01128ebce6ea8f7743` |
| full | `e738bac355b60a461f51e1239feb6f1779b29426f1a1431d04f32bd7b535be31` |

Vérifiez après téléchargement :

```bash
sha256sum P4can-No-Reboot-v3.29.3-kl22-ota.bin
# doit afficher : cdf01309cab3203bdea347eec71903785fd25c24b2012c01128ebce6ea8f7743
```

---

## Flashage

### Image OTA `*-ota.bin` — mises à jour courantes

1. Connectez téléphone/ordinateur au point d'accès Wi-Fi du P4
2. Ouvrez `http://192.168.4.1` → **Réglages → Mise à jour du firmware**
3. Sélectionnez `P4can-No-Reboot-v3.29.3-kl22-ota.bin`
4. Cliquez une fois, cliquez une deuxième fois pour confirmer, attendez la fin de la barre de
   progression et le redémarrage automatique

L'OTA n'écrit que la partition app : **elle ne peut pas modifier bootloader, table de partitions ni
paramètres flash**.

### Image complète `*-full.bin` — premier flash / récupération

```bash
esptool.py --chip esp32p4 -p <PORT> -b 460800 write_flash 0x0 P4can-No-Reboot-v3.29.3-kl22-full.bin
```

Layout de l'image complète (ESP32-P4, différent du S3, `0x0` est vide `0xFF`) :

| Décalage | Contenu |
|---|---|
| `0x2000` | bootloader (magic `E9`) |
| `0x8000` | table de partitions (magic `AA50`) |
| `0x10000` | image applicative (magic `E9`) |

Après flashage, vérifiez que la version affichée en haut de la page est
`v3.29.3-kl22`.

---

## Matériel et câblage

Carte : Waveshare ESP32-P4-WIFI6, rev3.2, 32 Mo de flash, partition `app5M_fat24M_32MB`.
`ota_0` / `ota_1` font chacune `0x480000` (4,5 Mo), limite d'un paquet 4 718 592 B.

| Bus | TWAI | TX | RX |
|---|---|---|---|
| CAN 1 BODY | 0 | GPIO20 | GPIO21 |
| CAN 2 CHASSIS | 1 | GPIO22 | GPIO23 |
| CAN 3 PARTY | 2 | GPIO26 | GPIO27 |

---

## Limitations connues

- `gauge` renvoie toujours 503 : les charges utiles 0xB0 (compteur) et 0x5D9 (pression des pneus)
  ne sont pas décodées.
- L'anti-redémarrage TLSSC dépend du timing du bus au démarrage, voir « Ce qui n'est pas garanti ».
- Les trames du stroboscope / feux de brouillard proviennent d'une rétro-ingénierie statique
  (niveau de preuve A), **sans capture réelle sur véhicule** ; validez d'abord les modifications des
  feux de frein dynamiques et des domaines puissance/freinage sur un site fermé.
- La table de partitions, le bootloader et les paramètres flash ne peuvent être modifiés qu'en
  flashage filaire, pas en OTA.
- Toutes les écritures n'ont pas été vérifiées une par une sur un véhicule réel.

---

## Sécurité et conformité

Cet outil est destiné au **débogage sur site fermé**. Modifier le comportement du véhicule
(stroboscope, suppression des notifications, inhibition de la surveillance du conducteur, etc.)
peut être illégal sur la voie publique et peut placer le véhicule hors de sa homologation.

- Vous en assumez la pleine responsabilité, l'auteur décline toute responsabilité
- N'utilisez pas sur la voie publique les fonctions affectant l'éclairage, le klaxon ou la
  reconnaissance des limitations de vitesse
- Avant de flasher, assurez-vous d'avoir un moyen de récupération (image complète + câble USB)

Aucun lien avec Tesla. Tesla, Model 3/Y et autres marques appartiennent à leurs propriétaires.
Les droits et conditions du firmware de base sont dans [NOTICE](NOTICE), ceux des ajouts de ce
projet dans [LICENSE](LICENSE).

---

## ☕ Soutenir

> Le firmware est gratuit. S'il vous a fait gagner du temps, vous pouvez offrir un café à l'auteur
> pour soutenir les prochaines mises à jour~

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_alipay.jpg" width="220" alt="QR code Alipay"><br><sub><b>Alipay</b></sub></td>
    <td align="center"><img src="docs/sponsor/wechat_reward_qr.jpg" width="220" alt="QR code WeChat Reward"><br><sub><b>Récompense WeChat</b></sub></td>
  </tr>
</table>

## 📮 Contacter l'auteur

> Rapports de problèmes.

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_douyin.jpg" width="220" alt="QR code Douyin"><br><sub><b>Douyin · @耶基大学懂事长</b><br>ID <code>yejiuni</code></sub></td>
    <td align="center"><img src="docs/sponsor/web_wechatauthor.jpg" width="220" alt="QR code WeChat de l'auteur"><br><sub><b>WeChat · scannez pour ajouter</b></sub></td>
  </tr>
</table>

---

[中文](README.md) · [English](README.en.md)
