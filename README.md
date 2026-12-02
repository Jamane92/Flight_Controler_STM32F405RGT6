# Flight_Controler_STM32F405RGT6

Ce projet a été réalisé individuellement, en parallèle de mes études. C'est un **contrôleur de vol (FC) de drone FPV conçu de A à Z** : du choix des composants au premier vol, en passant par le schéma, le routage d'un PCB 4 couches, l'assemblage et la configuration du firmware **Betaflight**.

Il s'inscrit dans un projet plus large : construire mon propre drone. La première étape était de concevoir moi-même les deux cartes électroniques principales, le **module de transmission vidéo (VTX)** et le **contrôleur de vol**. Le projet VTX est disponible ici : https://github.com/Jamane92/ESP32_C5_DRONE_VTX.

**Qu'est-ce qu'un contrôleur de vol ?** C'est le cerveau du drone. Plusieurs milliers de fois par seconde, il lit le gyroscope et l'accéléromètre, compare l'attitude du drone aux ordres reçus de la radiocommande, calcule la correction à appliquer (boucle PID), puis envoie une consigne de vitesse à chacun des 4 moteurs via l'ESC. Sans lui, un quadricoptère est impossible à piloter.

Le but de ce projet, d'un point de vue technique : maîtriser l'intégration d'un **microcontrôleur ARM en boîtier LQFP-64** avec tout son environnement (horloge, découplage, boot, débogage), concevoir une **chaîne d'alimentation** à partir d'une batterie LiPo 4S, router un **capteur inertiel sensible** à côté d'un régulateur à découpage, et aller jusqu'à la validation en vol. C'est un pas de plus après mon [robot équilibriste](https://github.com/Jamane92/Self_Balancing_Robot) et mon [VTX](https://github.com/Jamane92/ESP32_C5_DRONE_VTX).

Voici à quoi ressemble la carte, face top (MCU, IMU, flash) et face bottom (alimentation, passifs, USB-C) :

<p align="center">
<img width="420" src="media/photos/fc_top.jpg" alt="FC face top" />
<img width="420" src="media/photos/fc_bottom.jpg" alt="FC face bottom" />
</p>

À la mise sous tension en USB-C, les LED d'alimentation de chaque rail (VBUS, 5 V, 3,3 V du MCU, 3,3 V de l'IMU) s'allument :

<p align="center">
<img width="300" src="media/videos/fc_usb_c_mise_sous_tension.webp" alt="Mise sous tension en USB-C" />
</p>

Et surtout, **le drone vole** avec ma carte. Voici le premier vol (vidéo complète : [premier_vol.mp4](media/videos/premier_vol.mp4)) :

<p align="center">
<img width="300" src="media/videos/premier_vol.webp" alt="Premier vol" />
</p>

## Caractéristiques

| | |
| :--- | :--- |
| **MCU** | STM32F405RGT6 — ARM Cortex-M4F, 168 MHz, 1 Mo de flash |
| **IMU** | Bosch BMI270 (6 axes) en SPI, sur un LDO 3,3 V dédié |
| **Blackbox** | Flash Winbond W25Q128 (16 Mo) en SPI |
| **Alimentation** | LiPo 4S → buck TI LMR33620 (5 V / 2 A, 2,1 MHz) → 2 LDO 3,3 V séparés |
| **USB** | USB-C (configuration Betaflight, flash du firmware en DFU), OR'ing avec la batterie |
| **Sorties** | 4 moteurs en DShot, 2 UART (ELRS, VTX), 2 sorties 5 V, mesure VBAT et courant |
| **PCB** | 4 couches (SIG / GND / GND / POWER), 36 × 40,3 mm, fixation 30,5 × 30,5 mm |
| **Firmware** | Betaflight 2026.6.2, cible personnalisée `NICOF405` |

## Architecture

```mermaid
flowchart LR
    BAT["LiPo 4S"] --> BUCK["Buck 5 V<br/>LMR33620"]
    USB["USB-C"] --> OR(("OR'ing<br/>Schottky"))
    BUCK --> OR
    OR --> LDO1["LDO 3,3 V<br/>MCU + flash"]
    OR --> LDO2["LDO 3,3 V<br/>IMU"]
    OR --> P5["5 V<br/>ELRS + VTX"]
    LDO1 --> MCU["STM32F405"]
    LDO2 --> IMU["BMI270"] -- SPI1 --> MCU
    FLASH["Flash 16 Mo"] -- SPI2 --> MCU
    MCU -- DShot --> ESC["ESC 4-en-1"]
    MCU -- UART4 --> RX["ELRS"]
    MCU -- UART5 --> VTX["VTX"]
```

## Le projet en détail

Chaque partie est documentée dans son dossier :

| Dossier | Contenu |
| :--- | :--- |
| [**PCB**](PCB/README.md) | Rapport de conception : cahier des charges, alimentation, MCU, IMU, USB, brochage, stack-up, routage, intégrité du signal, schématiques, vues PCB et 3D, fichiers de fabrication |
| [**firmware**](firmware/README.md) | Firmware Betaflight compilé (`.hex`), cible `NICOF405`, sauvegarde de configuration |
| [**validation**](validation/README.md) | Mise en route de la carte, calibration, intégration dans le drone et premier vol |
| [**future_upgrade**](future_upgrade/README.md) | Ce que je corrige et améliore en révision 2 |

Quelques photos de l'intégration :

<p align="center">
<img width="290" src="media/photos/drone_assemblage.jpg" alt="Assemblage du drone" />
<img width="290" src="media/photos/fc_monte_sur_drone.jpg" alt="FC monté sur le drone" />
<img width="290" src="media/photos/drone_complet.jpg" alt="Drone complet" />
</p>

## Structure du dépôt

```
├── PCB/
│   ├── kicad/          # projet KiCad 10 (schéma, PCB, empreintes maison)
│   └── production/     # Gerbers, BOM et CPL envoyés à JLCPCB
├── firmware/           # firmware Betaflight (.hex) et configuration CLI
├── validation/         # mise en route et essais
├── future_upgrade/     # révision 2
└── media/
    ├── photos/         # photos de la carte et du drone
    ├── videos/         # mise sous tension et premier vol
    └── kicad/          # exports du schéma, des couches et rendus 3D
```

## Outils

KiCad 10 · JLCPCB (fabrication et assemblage) · Betaflight · fer à souder · multimètre
