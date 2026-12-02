# Validation — De la carte nue au premier vol

Une carte qui sort de fabrication n'est pas une carte qui marche. Cette partie décrit comment j'ai validé le contrôleur de vol, étape par étape, avant de lui confier un drone.

## 1. Alimentations

La première mise sous tension se fait en **USB-C**, sans batterie : c'est la source la plus douce, limitée en courant par le port du PC.

Chaque rail a sa LED témoin, ce qui permet un premier diagnostic visuel immédiat : VBUS, +5V_BUCK, +3.3V_STM32 et +3.3V_BMI270.

<p align="center">
<img width="300" src="../media/videos/fc_usb_c_mise_sous_tension.webp" alt="Mise sous tension en USB-C" />
</p>

## 2. Microcontrôleur et firmware

- Passage en mode **DFU** avec le bouton BOOT, puis flash de Betaflight 2026.6.2 compilé pour ma cible `NICOF405`.
- Connexion à Betaflight Configurator en USB : le MCU démarre et communique.
- Vérification du **BMI270** : le gyroscope et l'accéléromètre répondent, et la calibration de l'accéléromètre est enregistrée dans la configuration (`acc_calibration`).

## 3. Mesure de la tension batterie

La tension lue par l'ADC à travers le pont diviseur 10 kΩ / 1 kΩ a été comparée à la tension réelle mesurée au **multimètre**. Le paramètre `vbat_scale` a été calibré à **110**, ce qui correspond au rapport théorique du pont (÷ 11).

## 4. Intégration dans le drone

| Élément | Choix |
| :--- | :--- |
| Frame | Mark4 5 pouces, 225 mm |
| Batterie | LiPo 4S 1500 mAh 100C |
| Radiocommande | Radiomaster Pocket, liaison ELRS |
| ESC | 4-en-1 BLHeli_S 60 A, 3-6S, format 30,5 × 30,5 mm, sans BEC 5 V intégré |

Le contrôleur de vol se monte en *stack* au-dessus de l'ESC grâce au gabarit de fixation standard 30,5 × 30,5 mm. L'ESC n'ayant pas de régulateur 5 V intégré, c'est le buck de mon contrôleur de vol qui alimente le récepteur ELRS et le VTX.

<p align="center">
<img width="420" src="../media/photos/drone_assemblage.jpg" alt="Assemblage" />
<img width="420" src="../media/photos/fc_monte_sur_drone.jpg" alt="FC monté" />
</p>

## 5. Premier vol

Le premier vol a été réalisé en **novembre 2026**, en extérieur, avec la carte en configuration Betaflight et un protocole DShot classique.

<p align="center">
<img width="300" src="../media/videos/premier_vol.webp" alt="Premier vol" />
</p>

Vidéo complète : [premier_vol.mp4](../media/videos/premier_vol.mp4).

## Ce qui n'a pas fonctionné, et ce que j'en ai retenu

| Constat | Contournement actuel | Suite |
| :--- | :--- | :--- |
| Le **DShot bidirectionnel** ne fonctionne pas | Vol en DShot classique, sans filtre RPM | Reflasher l'ESC BLHeli_S en Bluejay, puis vérifier le câblage timer / DMA des sorties moteurs |
| L'entrée **courant** de l'ESC n'est pas branchée par prudence | Suivi de la batterie par la tension seule | Valider l'échelle et la plage de la mesure avant de la brancher |
| Pas de **vias thermiques** sous le pad exposé du LMR33620 | Consommation actuelle faible (MCU, ELRS, VTX) | Ajoutés en révision 2 |

Le détail des corrections est dans [future_upgrade](../future_upgrade/README.md).
