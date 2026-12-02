# Révision 2 — Corrections et améliorations

La révision 1 vole, mais l'avoir fabriquée, assemblée et testée m'a appris plusieurs choses. Voici ce que je prévois de corriger, par ordre de priorité.

## 1. DShot bidirectionnel

Le DShot bidirectionnel permet à l'ESC de renvoyer la vitesse de rotation de chaque moteur, ce qui active le **filtre RPM** de Betaflight, l'un des filtres les plus efficaces contre les vibrations. Il ne fonctionne pas sur la révision 1.

**Piste n°1, côté ESC (sans modifier la carte)** : mon ESC 4-en-1 tourne sous **BLHeli_S**. Le BLHeli_S d'origine ne sait pas renvoyer la télémétrie RPM. Il faut le reflasher avec un firmware qui gère le DShot bidirectionnel, comme **Bluejay**. C'est la première chose à essayer, car elle ne demande aucune modification du PCB.

**Piste n°2, côté carte** : les 4 sorties moteurs sont sur **TIM4 CH1 à CH4** (PB6 à PB9). Sur le STM32F405, le DShot s'appuie sur le DMA, et chaque canal timer n'a pas forcément de flux DMA associé. Le canal TIM4_CH4 (MOT4, PB9) en est un exemple à contrôler dans le manuel de référence. Le mode bidirectionnel ajoute aussi une phase de réception sur la même broche, plus exigeante en ressources timer/DMA que le DShot classique.

Si la piste n°1 ne suffit pas, pour la révision 2 :
- vérifier dans le manuel de référence et dans les cibles Betaflight existantes quelles combinaisons de broches, timers et flux DMA supportent le DShot bidirectionnel sur F405 ;
- reprendre le brochage des moteurs en conséquence, en s'inspirant des cartes F405 du commerce qui le supportent.

## 1 bis. Impédance de la paire USB

La paire D+ / D− fait environ 67 Ω différentiels au lieu des 90 Ω ± 15 % de la norme USB 2.0 (voir [PCB](../PCB/README.md#paire-différentielle-usb--impédance-et-routage)). En révision 2 : classe de net à 90 Ω (environ W = 0,16 mm / S = 0,15 mm sur ce stack-up, à confirmer avec le calculateur JLCPCB) et impédance contrôlée à la commande.

## 2. Thermique du régulateur 5 V

Le pad exposé (*exposed pad*) du **LMR33620** n'a pas de vias thermiques en dessous. Ce pad sert à la fois de masse et de principale voie d'évacuation de la chaleur. En révision 2 :
- ajouter une matrice de vias thermiques sous le pad, reliée aux plans de masse internes L2 et L3 ;
- élargir la zone de cuivre de masse autour du régulateur.

## 3. Inductance du buck

L'ondulation de courant calculée avec 1,5 µH à 2,1 MHz atteint environ **1,1 A crête-à-crête** au pire cas (batterie pleine). C'est élevé pour un convertisseur de 2 A. Je réévaluerai la valeur de l'inductance (en vérifiant aussi son courant de saturation) pour revenir dans la plage de 20 à 40 % du courant nominal.

## 4. Mesure de courant

Brancher et calibrer l'entrée **CURRENT** de l'ESC : vérifier l'échelle du capteur et la plage d'entrée de l'ADC, éventuellement ajouter un filtre RC comme sur la mesure de tension.

## 5. Compatibilité 6S (optionnel)

La TVS d'entrée **SMF18A** limite la carte au **4S**. Pour accepter du 6S (25,2 V chargée), il faudra une TVS de tension de veille plus élevée. Le LMR33620 accepte déjà jusqu'à 36 V.

## 6. Détails de finition

- Nettoyer les remarques DRC/ERC : hauteur de texte de sérigraphie, îlots de cuivre isolés, types de broches des symboles importés.
- Corriger la sérigraphie « +5V_LMR**3360**CDDA » en « +5V_LMR**33620**CDDA ».
- Ajouter un repère de version et la date sur la sérigraphie.
