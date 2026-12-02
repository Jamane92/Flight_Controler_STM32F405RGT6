# PCB — Conception matérielle du contrôleur de vol

Ce dossier contient le projet **KiCad 10** complet (schéma, routage, bibliothèques d'empreintes maison) ainsi que les fichiers de production envoyés chez **JLCPCB** (Gerbers, BOM, fichier de placement CPL).

## Sommaire

- [Cahier des charges](#cahier-des-charges)
- [Architecture matérielle](#architecture-matérielle)
- [Chaîne d'alimentation](#chaîne-dalimentation)
- [Microcontrôleur STM32F405RGT6](#microcontrôleur-stm32f405rgt6)
- [Centrale inertielle BMI270](#centrale-inertielle-bmi270)
- [Mémoire flash « blackbox »](#mémoire-flash--blackbox-)
- [USB-C](#usb-c)
- [Interfaces et brochage](#interfaces-et-brochage)
- [Stack-up et règles de routage](#stack-up-et-règles-de-routage)
- [Paire différentielle USB : impédance et routage](#paire-différentielle-usb--impédance-et-routage)
- [Placement et routage](#placement-et-routage)
- [Intégrité du signal et CEM](#intégrité-du-signal-et-cem)
- [Schématique](#schématique)
- [Vues du PCB](#vues-du-pcb)
- [Vue 3D](#vue-3d)
- [Fabrication](#fabrication)
- [Vérifications KiCad](#vérifications-kicad)
- [Contenu du dossier](#contenu-du-dossier)

## Cahier des charges

Le contrôleur de vol (FC, *Flight Controller*) est le « cerveau » du drone : il lit les capteurs inertiels, reçoit les ordres de la radiocommande, exécute la boucle de stabilisation et envoie les consignes aux 4 moteurs via l'ESC (*Electronic Speed Controller*). Mes contraintes de départ :

- **Format standard 30,5 × 30,5 mm** (trous M3) pour se monter sur n'importe quelle frame et s'empiler au-dessus d'un ESC 4-en-1 du commerce.
- **Compatibilité Betaflight** : le choix du MCU et des capteurs est dicté par ce qui est supporté par le firmware.
- **Alimentation directe sur batterie LiPo 4S** (12,8 à 16,8 V), et alimentation par **USB-C** sur l'établi pour configurer la carte sans batterie.
- Alimenter les périphériques du drone : **récepteur ELRS** et **VTX** (émetteur vidéo) en 5 V.
- **Mémoire flash** pour enregistrer les logs de vol (blackbox) et régler les PID.
- Un PCB **4 couches**, assemblé en partie chez JLCPCB pour réduire le coût.

| Caractéristique | Valeur |
| :--- | :--- |
| Dimensions | 36 × 40,3 mm, trous de fixation M3 à entraxe **30,5 × 30,5 mm** |
| Épaisseur | 1,6 mm, 4 couches |
| MCU | STM32F405RGT6 (ARM Cortex-M4F, 168 MHz, 1 Mo flash) |
| IMU | Bosch BMI270 (gyroscope + accéléromètre 6 axes) en SPI |
| Flash | Winbond W25Q128JVSIQ, 128 Mbit (16 Mo) en SPI |
| Alimentation | Batterie 4S → buck LMR33620 5 V / 2 A → 2 LDO 3,3 V séparés |
| Connectique | USB-C, pads ESC (4 moteurs + VBAT + courant), 2 UART, 2 sorties 5 V, SWD |
| Composants | 87 empreintes, 151 vias, 573 segments de piste |

## Architecture matérielle

```mermaid
flowchart LR
    BAT["Batterie LiPo 4S<br/>12,8 – 16,8 V"] --> TVS["TVS SMF18A"]
    TVS --> BUCK["Buck LMR33620<br/>5 V / 2 A / 2,1 MHz"]
    BUCK --> D2["Schottky<br/>PMEG4030ER"]
    USB["USB-C<br/>VBUS 5 V"] --> D1["Schottky<br/>PMEG4030ER"]
    D1 --> VOUT(("VOUT"))
    D2 --> VOUT
    VOUT --> P5V["Pads 5 V<br/>ELRS + VTX"]
    VOUT --> LDO1["LDO AP2112K<br/>+3.3V_STM32"]
    VOUT --> LDO2["LDO AP2112K<br/>+3.3V_BMI270"]
    LDO1 --> MCU["STM32F405RGT6"]
    LDO1 --> FLASH["Flash W25Q128"]
    LDO2 --> IMU["IMU BMI270"]
    IMU -- "SPI1 + INT" --> MCU
    FLASH -- "SPI2" --> MCU
    MCU -- "DShot ×4 (TIM4)" --> ESC["ESC 4-en-1"]
    MCU -- "UART4" --> ELRS["Récepteur ELRS"]
    MCU -- "UART5" --> VTX["VTX"]
    USB -- "USB FS" --> MCU
```

## Chaîne d'alimentation

### Entrée batterie et protection

La batterie arrive sur les pads **VBAT / GND** (J3). Juste derrière, une diode TVS **SMF18A** (U10) absorbe les pics de tension produits par les moteurs et les ESC lors des freinages. Sa tension de veille de 18 V est au-dessus du maximum d'une 4S chargée (16,8 V) : la diode reste bloquée en fonctionnement normal et ne conduit que sur les transitoires.

> Conséquence de ce choix : la carte est dimensionnée pour du **4S uniquement**. En 6S (25,2 V), la TVS conduirait en permanence. Le buck, lui, accepte jusqu'à 36 V.

Le découplage d'entrée du régulateur reprend la recommandation du datasheet TI : **10 µF + 220 nF** au plus près des broches VIN (C20, C21).

### Régulateur abaisseur 5 V : LMR33620CDDA

J'ai choisi un convertisseur à découpage plutôt qu'un régulateur linéaire, car passer de 16,8 V à 5 V sous 1 A en linéaire dissiperait près de 12 W, ce qui est impossible sur une carte de cette taille.

Le **LMR33620** de Texas Instruments est un buck synchrone 3,8 – 36 V / 2 A. La version **C** commute à **2,1 MHz**, ce qui permet une inductance et des condensateurs plus petits. La fréquence est aussi bien au-dessus de la bande audio et des fréquences de rotation des moteurs.

- **Tension de sortie** : la référence de la broche FB vaut 1,0 V. Avec le pont R5 = 100 kΩ / R6 = 24,9 kΩ :
  `Vout = 1,0 × (1 + 100 / 24,9) ≈ 5,02 V`
- **Inductance** : L1 = 1,5 µH (Bourns SRP3212, empreinte créée pour le projet).
- **Condensateurs de sortie** : 4 × 22 µF en 0805 (C23 à C26).
- **Bootstrap** : C22 = 100 nF entre BOOT et SW. **VCC** interne : C4 = 1 µF.

Ces valeurs suivent le tableau des composants typiques du datasheet. Un calcul rapide de l'ondulation de courant dans l'inductance, au pire cas (16,8 V en entrée) :
`ΔI = (Vin − Vout) × D / (L × f) = (16,8 − 5) × 0,30 / (1,5 µH × 2,1 MHz) ≈ 1,1 A crête-à-crête`.
C'est élevé par rapport aux 2 A nominaux (la règle usuelle vise 20 à 40 %). Avec la consommation réelle de la carte (MCU, ELRS et VTX, bien en dessous de 1 A), ce n'est pas bloquant, mais c'est un point que je reprendrai en révision 2 (voir [future_upgrade](../future_upgrade/README.md)).

Le nœud de commutation (SW) et l'entrée VBAT sont réalisés en **zones de cuivre** courtes et larges sur la couche bottom, pour limiter la surface de la boucle de courant à découpage, principale source de rayonnement d'un buck.

### OR'ing USB / batterie

Deux diodes Schottky **PMEG4030ER** (40 V, 3 A, faible chute) font un « OU » entre le 5 V du buck et le VBUS de l'USB-C. Le rail résultant s'appelle **VOUT**. Ça permet :
- de brancher la carte en USB sur l'établi pour la configurer dans Betaflight, **sans batterie** ;
- de brancher USB et batterie en même temps sans que l'une ne réalimente l'autre (pas de retour de courant vers le PC).

La contrepartie est la chute de tension des Schottky (quelques centaines de mV) : VOUT est un peu en dessous de 5 V, ce qui reste largement dans la plage d'entrée des LDO et des modules ELRS/VTX.

### Deux LDO 3,3 V séparés

VOUT alimente deux régulateurs linéaires **AP2112K-3.3** (600 mA) :

| Rail | Régulateur | Charges |
| :--- | :--- | :--- |
| `+3.3V_STM32` | U7 | STM32, flash, LED de statut |
| `+3.3V_BMI270` | U6 | Centrale inertielle uniquement |

Séparer l'alimentation de l'IMU est un choix délibéré : le gyroscope est le capteur le plus sensible au bruit d'alimentation, et le bruit qu'il mesure part directement dans la boucle PID. Avec son propre LDO, il est isolé des appels de courant du MCU et de la flash. La chute de 5 V à 3,3 V se fait en linéaire, donc sans bruit de découpage, et le buck en amont a déjà fait le gros de la conversion.

### Indicateurs

Quatre LED d'alimentation permettent de diagnostiquer chaque rail d'un coup d'œil : VBUS (LED3), +5V_BUCK (LED4), +3.3V_STM32 (LED1) et +3.3V_BMI270 (LED2). Une cinquième LED (LED5, sur PB0) sert de LED de statut pilotée par Betaflight.

## Microcontrôleur STM32F405RGT6

Le **STM32F405RGT6** (LQFP-64) est le MCU de référence des contrôleurs de vol « F4 » : Cortex-M4 avec FPU à 168 MHz, 1 Mo de flash, et largement supporté par Betaflight.

- **Horloge** : quartz externe **8 MHz** (YXC X50328MSB2GI, ±10 ppm, CL = 20 pF) sur PH0/PH1, avec C3 = C40 = **30 pF**. Les condensateurs se calculent avec `C = 2 × (CL − Cparasite) ≈ 2 × (20 − 5) = 30 pF`. Le quartz est placé sur la face opposée, en bordure du MCU, pour des pistes d'oscillateur courtes (6,5 et 7,5 mm).
- **Régulateur interne** : les broches VCAP_1 et VCAP_2 reçoivent chacune **2,2 µF** (C1, C2), comme l'impose le datasheet ST.
- **Alimentation analogique** : VDDA est filtrée par une **ferrite BLM18PG121** (L2) suivie de **1 µF + 10 nF** (C6, C7). L'ADC qui mesure la tension batterie gagne ainsi en précision.
- **Découplage** : 100 nF sur les broches VDD (C10 à C13) plus un 10 µF de réservoir (C9), en complément du 1 µF de sortie du LDO (C19).
- **BOOT0** : tiré à la masse par R25 = 10 kΩ. Le bouton SW2 le relie au 3,3 V à travers R8 = 100 Ω pour forcer le bootloader DFU (flash du firmware par USB). C8 = 1 µF filtre les rebonds.
- **Reset** : NRST découplé par C5 = 100 nF et sorti sur un pad pour le débogueur.
- **Débogage** : SWDIO, SWCLK et NRST sont sortis sur des pads (J7, J9, J8) pour un ST-Link.

## Centrale inertielle BMI270

Le **Bosch BMI270** (LGA-14, 3 × 2,5 mm) est un IMU 6 axes moderne, supporté par Betaflight, que j'ai retenu face à l'ICM-42688-P et à l'ICM-42605. Le MPU-6000 historique a été écarté.

- Liaison **SPI1** dédiée (PA4 = CS, PA5 = SCK, PA6 = MISO, PA7 = MOSI) : le gyroscope est lu à plusieurs kHz, il ne partage pas son bus.
- Sortie d'interruption **INT1 → PA3** : le MCU lit le capteur dès qu'une donnée est prête, sans scruter en boucle.
- Pull-up de 10 kΩ sur le CS (R22) pour que le capteur reste désélectionné pendant le démarrage du MCU.
- Alimentation sur son **LDO dédié**, avec 1 µF + 1 µF + 100 nF au pied du composant (C17, C27, C28).
- Placé **centré horizontalement, dans la moitié haute** de la carte, à l'opposé du régulateur à découpage.

## Mémoire flash « blackbox »

Une **W25Q128JVSIQ** (16 Mo, SOIC-8) sur **SPI2** (PB12 = CS, PB13 = SCK, PB14 = MISO, PB15 = MOSI) enregistre les données de vol (gyroscope, consignes, sorties PID). Ce sont ces logs qui permettent d'analyser les vibrations et de régler les filtres et les PID dans Blackbox Explorer.

Les broches CS, /WP et /HOLD sont tirées au 3,3 V par 10 kΩ (R21, R24, R23) : la flash reste inactive et non protégée en écriture au démarrage. Découplage par C29 = 100 nF.

## USB-C

- Connecteur **USB-C 16 broches** en USB 2.0, câblé sur l'USB Full-Speed du STM32 (PA11 = D−, PA12 = D+).
- **CC1 / CC2** tirées à la masse par **5,1 kΩ** (R1, R2) : la carte s'annonce comme un appareil (*sink*), et un chargeur ou un câble C-vers-C lui fournit bien le 5 V.
- **Protection ESD** : un **USBLC6-2P6** (U3) sur D+ / D− et une diode **ESD5341N** (D1) sur VBUS. Le connecteur est la seule partie de la carte manipulée en permanence.
- Résistances série de **22 Ω** (R14, R15) sur D+ / D− pour amortir les réflexions et limiter les fronts.
- Découplage de VBUS : 4,7 µF + 100 nF (C14, C15).

## Interfaces et brochage

Toutes les connexions extérieures sont des **pads de cuivre** à souder au fil, comme sur les contrôleurs de vol du commerce. C'est plus léger et plus compact qu'un connecteur, et plus robuste aux vibrations.

| Pad | Signaux | Usage |
| :--- | :--- | :--- |
| J3 | VBAT_4S, GND | Entrée batterie |
| J2 | GND, MOT1 à MOT4 | Faisceau de l'ESC 4-en-1 (signaux DShot) |
| J11 | VBAT_ESC, CURRENT | Mesure de tension batterie et capteur de courant de l'ESC |
| J4 | UART4 TX / RX | Récepteur **ELRS** |
| J6 | VOUT, GND | Alimentation 5 V du récepteur ELRS |
| J5 | UART5 TX / RX | Contrôle du **VTX** |
| J10 | VOUT, GND | Alimentation 5 V du VTX |
| J7, J9, J8 | SWDIO, SWCLK, NRST | Programmation / débogage ST-Link |

**Correspondance des broches du STM32F405RGT6 :**

| Fonction | Broche | Périphérique |
| :--- | :--- | :--- |
| MOT1 / MOT2 / MOT3 / MOT4 | PB6 / PB7 / PB8 / PB9 | TIM4 CH1 à CH4 (DShot) |
| IMU CS / SCK / MISO / MOSI | PA4 / PA5 / PA6 / PA7 | SPI1 |
| IMU INT | PA3 | EXTI |
| Flash CS / SCK / MISO / MOSI | PB12 / PB13 / PB14 / PB15 | SPI2 |
| ELRS TX / RX | PC10 / PC11 | UART4 |
| VTX TX / RX | PC12 / PD2 | UART5 |
| Mesure courant | PA0 | ADC |
| Mesure tension batterie | PA1 | ADC (pont 10 kΩ / 1 kΩ) |
| LED de statut | PB0 | GPIO |
| USB D− / D+ | PA11 / PA12 | USB OTG FS |
| SWDIO / SWCLK | PA13 / PA14 | SWD |
| Quartz | PH0 / PH1 | HSE 8 MHz |

**Mesure de la tension batterie** : le pont R11 = 10 kΩ / R12 = 1 kΩ divise la tension par 11. 36 V en entrée donnent 3,3 V sur l'ADC, ce qui laisse une large marge en 4S. Un 100 nF (C30) filtre la mesure. Dans Betaflight, ce rapport correspond à `vbat_scale = 110`, que j'ai ensuite ajusté au multimètre.

## Stack-up et règles de routage

PCB 4 couches de 1,6 mm (stack-up JLCPCB) :

| Couche | Rôle | Épaisseur |
| :--- | :--- | :--- |
| **L1 — F.Cu** | Signaux + MCU, IMU, flash, pads + remplissage GND | 35 µm |
| *Prepreg* | FR4, εr = 4,5 | 0,1 mm |
| **L2 — In1.Cu** | **Plan de masse continu** | 35 µm |
| *Core* | FR4 | 1,24 mm |
| **L3 — In2.Cu** | **Plan de masse continu** | 35 µm |
| *Prepreg* | FR4, εr = 4,5 | 0,1 mm |
| **L4 — B.Cu** | Alimentation (zones VBAT, SW, +5V_BUCK, VOUT, +3.3V) + passifs | 35 µm |

**Pourquoi deux plans de masse internes ?** Chaque couche externe est à seulement **0,1 mm** de son plan de masse. Tout signal routé en L1 ou en L4 a donc une référence de retour directement en dessous, avec une boucle de courant minimale. C'est le stack-up le plus robuste en CEM pour une carte où cohabitent un buck à 2,1 MHz, des signaux DShot rapides et un gyroscope sensible. Les alimentations sont distribuées en zones de cuivre sur L4 plutôt qu'en plan dédié, ce qui est suffisant vu les courants en jeu.

Règles de conception (classe *Default*) :

| Règle | Valeur |
| :--- | :--- |
| Largeur de piste mini | 0,3 mm (signaux) |
| Pistes d'alimentation | 0,5 à 0,8 mm |
| Isolement (clearance) | 0,2 mm |
| Vias | Ø 0,6 mm, perçage 0,3 mm (vias traversants uniquement) |
| Isolement au bord de carte | 0,3 mm |
| Paire différentielle USB | 0,3 mm / écart 0,25 mm (aucune classe de net dédiée) |

## Paire différentielle USB : impédance et routage

### Ce que demande la norme

Le STM32F405 intègre un contrôleur et un PHY **USB 2.0 OTG Full-Speed** (12 Mbit/s). La note d'application ST AN4879 renvoie à la norme USB 2.0, qui impose sur le circuit imprimé :
- une **impédance différentielle de 90 Ω ± 15 %**, soit entre **76,5 et 103,5 Ω** ;
- **45 Ω ± 15 %** pour chaque ligne prise seule.

### Ce qui a été fait réellement

**Je n'ai pas calculé l'impédance de la paire en concevant la carte.** D+ et D− ont été routées en 0,3 mm, comme les autres signaux, avec un écart de 0,25 mm, sans classe de net dédiée ni impédance contrôlée commandée.

J'ai recalculé après coup l'impédance réelle sur le stack-up de la carte (prepreg 0,1 mm, εr = 4,5, cuivre 35 µm), avec un solveur 2D par différences finies sur la section de la ligne. Les valeurs sont cohérentes avec le calculateur de lignes de KiCad, en mode *Coupled Microstrip Line* :

| Grandeur | Requis | FC (W = 0,3 mm, S = 0,25 mm) |
| :--- | :--- | :--- |
| Impédance différentielle Z<sub>diff</sub> | 90 Ω ± 15 % | **≈ 67 Ω** (−25 %, **hors tolérance**) |
| Impédance d'une ligne seule Z<sub>0</sub> | 45 Ω ± 15 % | ≈ 36 Ω (hors tolérance) |

La raison est simple : avec seulement **0,1 mm** de diélectrique entre la piste et le plan de masse, une piste de 0,3 mm est bien trop large pour 45 Ω. La même géométrie sur un prepreg plus épais aurait pu tomber juste. Le choix du stack-up et la largeur de piste doivent donc se décider ensemble.

| Règle | Sur la carte | Verdict |
| :--- | :--- | :--- |
| Impédance 90 Ω différentiel | ≈ 67 Ω | ❌ non respectée |
| Écart constant | 0,25 mm sur ≈ 15 mm en F.Cu ; s'élargit à 0,5 – 0,8 mm sur les courts tronçons en B.Cu | ⚠️ partiel |
| Plan de référence | F.Cu au-dessus du plan de masse L2, B.Cu au-dessus du plan de masse L3 | ✅ masse continue des deux côtés |
| Vias de masse aux changements de couche | 3 changements de couche par ligne, chacun avec un via de masse à **moins de 1 mm** | ✅ |
| Appariement des longueurs | D+ ≈ 30,3 mm, D− ≈ 29,0 mm (1,3 mm d'écart) | ⚠️ acceptable en Full-Speed |

### Pourquoi ça fonctionne quand même

J'ai eu de la chance, mais une chance qui s'explique. En **Full-Speed**, les fronts USB durent **4 à 20 ns**, alors que la paire mesure environ 30 mm, soit environ **0,17 ns** de propagation. La ligne est **électriquement courte** : la longueur critique, vers 1/6 du temps de montée, dépasse 10 cm. Les réflexions causées par la désadaptation s'éteignent pendant le front, sans déformer le signal. Les **résistances série de 22 Ω** (R14, R15) côté MCU amortissent en plus les fronts.

**En USB High-Speed (480 Mbit/s, fronts d'environ 0,5 ns), ce routage serait rédhibitoire** : la longueur critique tomberait à environ 1,5 cm.

### Comment je le corrigerais (révision 2)

| Géométrie sur ce stack-up (H = 0,1 mm, εr = 4,5) | Z<sub>diff</sub> calculée |
| :--- | :--- |
| W = 0,30 mm, S = 0,25 mm (actuel) | ≈ 67 Ω |
| W = 0,20 mm, S = 0,25 mm | ≈ 86 Ω |
| **W = 0,16 mm, S = 0,15 mm** | **≈ 91 Ω** |

1. Créer une **classe de net `USB_90R`** avec la géométrie calculée, et router avec le **routeur de paires différentielles** de KiCad.
2. Confirmer la géométrie avec le **calculateur d'impédance de JLCPCB** sur le stack-up exact, et commander l'**impédance contrôlée**.
3. Garder l'écart constant jusqu'aux pastilles, limiter les changements de couche (en gardant les vias de masse associés, déjà bien faits ici) et apparier les longueurs.

## Placement et routage

**Stratégie d'assemblage : machine pour les passifs, main pour les composants clés.**
- Les **composants courants disponibles dans le stock JLCPCB** (résistances, condensateurs…) sont posés par la machine. Je les ai regroupés au maximum sur la **face bottom**, car faire assembler une seule face coûte beaucoup moins cher qu'un assemblage double face.
- Les **circuits intégrés et composants de puissance** ont été **achetés chez Mouser et soudés à la main**, sur les deux faces (liste dans [Fabrication](#fabrication)).

**Placements critiques :**
- **Buck regroupé dans un coin** (bas-gauche), avec C20/C21 en entrée, L1 et les 4 × 22 µF en sortie, le tout du même côté que le régulateur pour des boucles de puissance courtes.
- **IMU éloignée du buck** : centrée horizontalement, dans la moitié haute de la carte, à l'opposé du régulateur.
- **Quartz** sur l'autre face, en bordure du MCU, à côté de PH0/PH1.
- **Condensateurs de découplage** en face arrière, reliés aux broches d'alimentation du STM32 par vias.
- **USB-C** sur le bord droit, accessible une fois la carte montée dans le drone.

Le routage utilise **573 segments** et **151 vias**, dont **70 vias de masse** qui relient les remplissages GND des faces externes aux plans internes (*stitching*).

## Intégrité du signal et CEM

- **Plans de référence continus** sous toutes les couches de signaux (voir le stack-up).
- **Stitching de masse** : les vias de masse répartis sur la carte donnent aux courants de retour un chemin court d'une couche à l'autre, notamment au voisinage des changements de couche des signaux.
- **Séparation des domaines** : la zone de puissance (buck) est regroupée dans un coin, loin de l'IMU et du quartz.
- **Liaisons rapides courtes** : SPI1 vers l'IMU (9 à 13 mm), lignes du quartz (6,5 et 7,5 mm), sorties moteurs (11 à 15 mm).
- **USB** : l'impédance de la paire **n'est pas conforme** à la norme. Le détail, et pourquoi ça fonctionne quand même, est dans la section [Paire différentielle USB](#paire-différentielle-usb--impédance-et-routage).
- **Filtrages locaux** : ferrite sur VDDA, LDO dédié à l'IMU, RC sur la mesure VBAT.

## Schématique

Le schéma est réparti sur deux feuilles de premier niveau (fonctionnalité de KiCad 10) : **« Logique »** (USB-C, OR'ing, flash, mesure VBAT, LDO, BMI270, LED, buck 5 V, connectique) et **« STM32F405RGT6 »** (MCU, quartz, BOOT0, découplage). Chaque bloc fonctionnel est encadré et titré pour faciliter la relecture.

<p align="center">
<img width="1000" src="../media/kicad/schema_principal.png" alt="Schéma principal" />
</p>

<p align="center">
<img width="1000" src="../media/kicad/schema_stm32.png" alt="Schéma STM32F405RGT6" />
</p>

Le PDF complet est disponible ici : [Flight_Controler_F405RGT6_schematic.pdf](../media/kicad/Flight_Controler_F405RGT6_schematic.pdf).

## Vues du PCB

**Face top** (MCU, IMU, flash, pads) et **face bottom** (passifs, alimentation, USB-C) :

<p align="center">
<img width="440" src="../media/kicad/pcb_top.png" alt="PCB face top" />
<img width="440" src="../media/kicad/pcb_bottom.png" alt="PCB face bottom" />
</p>

**Les 4 couches de cuivre**, vues de dessus par transparence : L1 (signaux), L2 et L3 (plans de masse percés uniquement par les vias), L4 (zones d'alimentation) :

<p align="center">
<img width="215" src="../media/kicad/couche_L1_F.Cu.png" alt="L1 F.Cu" />
<img width="215" src="../media/kicad/couche_L2_In1.Cu.png" alt="L2 In1.Cu" />
<img width="215" src="../media/kicad/couche_L3_In2.Cu.png" alt="L3 In2.Cu" />
<img width="215" src="../media/kicad/couche_L4_B.Cu.png" alt="L4 B.Cu" />
</p>

## Vue 3D

<p align="center">
<img width="900" src="../media/kicad/rendu_3d_iso.png" alt="Rendu 3D" />
</p>

<p align="center">
<img width="440" src="../media/kicad/rendu_3d_top.png" alt="Rendu 3D top" />
<img width="440" src="../media/kicad/rendu_3d_bottom.png" alt="Rendu 3D bottom" />
</p>

## Fabrication

- **Fabricant** : JLCPCB, PCB 4 couches 1,6 mm, assemblage partiel (PCBA) complété à la main.
- **Fichiers de production** dans [`production/`](production/) :
  - [`GERBER-Flight_Controler_F405RGT6.zip`](production/GERBER-Flight_Controler_F405RGT6.zip) : Gerbers et perçages ;
  - [`BOM-Flight_Controler_F405RGT6.csv`](production/BOM-Flight_Controler_F405RGT6.csv) : nomenclature avec références LCSC ;
  - [`CPL-Flight_Controler_F405RGT6.csv`](production/CPL-Flight_Controler_F405RGT6.csv) : positions des composants pour l'assemblage.

Toutes les lignes de la BOM sans référence LCSC ont été **montées à la main**. Les composants principaux ont été achetés chez Mouser :

| Fonction | Référence fabricant | Réf. Mouser | Qté |
| :--- | :--- | :--- | :---: |
| Microcontrôleur | STM32F405RGT6 | — | 1 |
| Buck batterie → 5 V | LMR33620CDDAR | 595-LMR33620CDDAR | 1 |
| Inductance du buck | SRP3212-1R5M | 652-SRP3212-1R5M | 1 |
| LDO 5 V → 3,3 V | AP2112K-3.3TRG1 | 621-AP2112K-3.3TRG1 | **2** |
| Diode Schottky (OR'ing) | PMEG4030ER,115 | 771-PMEG4030ER115 | **2** |
| Diode TVS d'entrée | SMF18A-E3-08 | 78-SMF18A-E3-08 | 1 |
| Flash blackbox 128 Mbit | W25Q128JVSIQ TR | 454-W25Q128JVSIQTR | 1 |

> ⚠️ Pour les LDO, il faut bien la version **AP2112K-3.3** (et non la 2.6), en **deux exemplaires** : un pour le MCU, un pour l'IMU. Les Schottky sont aussi au nombre de **deux**, une par source (USB et batterie).

## Vérifications KiCad

- **DRC** (*Design Rule Check*) : **0 pastille non connectée**. Les 68 remarques restantes sont d'ordre cosmétique ou documentaire : hauteur de texte de sérigraphie sous le minimum configuré, sérigraphie qui chevauche le vernis, 6 îlots de cuivre isolés dans les remplissages, et empreintes modifiées par rapport à leur bibliothèque d'origine.
- **ERC** (*Electrical Rules Check*, lancé sur la feuille « Logique ») : les remarques portent principalement sur les types de broches « non spécifiés » des symboles importés depuis LCSC avec easyeda2kicad, et sur des étiquettes globales dont l'autre extrémité se trouve sur la feuille du STM32. À nettoyer en révision 2 pour garder un ERC lisible.

## Contenu du dossier

```
PCB/
├── kicad/
│   ├── Flight_Controler_F405RGT6.kicad_pro   # projet KiCad 10
│   ├── Flight_Controler_F405RGT6.kicad_sch   # feuille principale
│   ├── stm32f405rgt6.kicad_sch               # feuille du MCU
│   ├── Flight_Controler_F405RGT6.kicad_pcb   # routage 4 couches
│   ├── Custom_Footprints.pretty/             # empreintes maison (inductance SRP3212…)
│   └── Pads.pretty/                          # pads de connexion au fil
└── production/                               # fichiers envoyés à JLCPCB
```
