# Firmware — Betaflight, cible personnalisée `NICOF405`

La carte tourne sous **Betaflight 2026.6.2**, le firmware de référence en FPV freestyle et course. Comme mon contrôleur de vol n'existe dans aucune cible officielle, j'ai compilé Betaflight pour une **cible personnalisée nommée `NICOF405`** (`board_name NICOF405`, `manufacturer_id NICO`), qui décrit le brochage de ma carte.

Fichiers de ce dossier :
- [`betaflight_2026.6.2_STM32F405_NICOF405.hex`](betaflight_2026.6.2_STM32F405_NICOF405.hex) : le firmware compilé, prêt à flasher ;
- [`BTFL_cli_20261103_154808_NICOF405.txt`](BTFL_cli_20261103_154808_NICOF405.txt) : la sauvegarde de configuration (`diff all`) exportée de Betaflight. On y retrouve les fonctions activées (`TELEMETRY`, `LED_STRIP`, `OSD`) et la calibration de l'accéléromètre.

## Correspondance matérielle

La cible reprend directement le brochage du schéma (voir [PCB](../PCB/README.md#interfaces-et-brochage)) :

| Fonction Betaflight | Broche | Remarque |
| :--- | :--- | :--- |
| `MOTOR 1` à `MOTOR 4` | PB6, PB7, PB8, PB9 | TIM4 CH1 à CH4, protocole DShot |
| Gyroscope / accéléromètre | SPI1 : PA5 (SCK), PA6 (MISO), PA7 (MOSI), PA4 (CS) | BMI270, interruption sur PA3 |
| Flash blackbox | SPI2 : PB13 (SCK), PB14 (MISO), PB15 (MOSI), PB12 (CS) | W25Q128 |
| `SERIAL` UART4 | PC10 (TX), PC11 (RX) | Récepteur ELRS (protocole CRSF) |
| `SERIAL` UART5 | PC12 (TX), PD2 (RX) | VTX |
| `ADC_BATT` | PA1 | Pont diviseur 10 kΩ / 1 kΩ |
| `ADC_CURR` | PA0 | Capteur de courant de l'ESC (non utilisé, voir plus bas) |
| `LED` | PB0 | LED de statut |
| USB | PA11, PA12 | Configuration et mode DFU |

## Réglages propres à la carte

- **Mesure de la tension batterie** : `vbat_scale = 110`, qui correspond au rapport du pont diviseur (÷ 11). J'ai vérifié la valeur affichée dans Betaflight face à un multimètre.
- **Capteur de courant** : la broche courant de l'ESC n'est **pas branchée**, par prudence. Je vole uniquement avec la tension batterie comme indicateur.
- **DShot bidirectionnel** : il ne fonctionne pas pour l'instant, je vole donc en **DShot classique**. Sans télémétrie RPM, le filtre RPM de Betaflight n'est pas utilisable. Mon ESC (4-en-1 60 A, 30,5 × 30,5 mm) tourne sous **BLHeli_S**, dont la version d'origine ne gère pas le DShot bidirectionnel : c'est la première piste à traiter. Le détail est dans [future_upgrade](../future_upgrade/README.md).

## Flasher la carte

1. Maintenir le bouton **BOOT** (SW2) appuyé et brancher l'USB-C : le STM32 démarre sur son bootloader interne en mode **DFU**.
2. Dans Betaflight Configurator, onglet *Firmware Flasher*, charger le fichier local [`betaflight_2026.6.2_STM32F405_NICOF405.hex`](betaflight_2026.6.2_STM32F405_NICOF405.hex) et le flasher.
3. Débrancher, rebrancher : la carte apparaît en port série et se configure normalement. Pour retrouver ma configuration, coller le contenu du fichier CLI dans l'onglet *CLI*, puis `save`.
