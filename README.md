# LoRaWAN End Node – STM32WL55 (NUCLEO-WL55JC1)


Projet de base pour un capteur LoRaWAN, dérivé de l'exemple ST `LoRaWAN_End_Node` :
- LoRaWAN 1.0.3, classe A, activation OTAA, région EU868 ;
- une trame de mesures envoyée toutes les 10 s (`APP_TX_DUTYCYCLE` dans `LoRaWAN/App/lora_app.h`) ;
- exemple de lecture d'une entrée analogique sur PB14 (A4)


## Carte Nucleo

![nucleo pinout](docs/connecteurs_morpho_wl55jc1.png)

Manuel d'utilisation : https://www.st.com/resource/en/user_manual/um2592-stm32wl-nucleo64-board-mb1389-stmicroelectronics.pdf



## Importation du projet dans STM32CubeIDE

Testé avec STM32CubeIDE 1.19.

1. Cloner (ou copier) le dépôt directement à l'intérieur du dossier de workspace dans lequel vous allez travailler.
2. Dans STM32CubeIDE : `File > Import... > General > Existing Projects into Workspace`.
3. `Select root directory`: choisir le dossier `LoRaWAN_End_Node` du repository
4. Décocher `Copy projects into workspace`
5. `Finish`, puis lancer une première compilation.

À la question "New STM32Cube firmware version available....", lorsque vous ouvrirez le fichier `.ioc`, répondre : "Continue" (ne PAS faire la migration).

## Configuration TTN

Lors de la phase *Register end device*:
- Hardware version 1.0
- Firmware version v1.2.0
- Frequency plan : Europe 863-870 MHz
- DevEUI : celui indiqué sur l'étiquette de la carte Nucleo et dans les logs du moniteur série
- App/JoinEUI et Application Key : reporter les valeurs de CubeMX (que vous devez  modifier dans `Middleware -> LORAWAN -> LoRaWAN commissioning`) dans TTN
  - dans CubeMX, mettre la même clé dans `Application key` et `Network key`

Laisser la version lorawan à 1.0.4 même si le node est en 1.0.3.

Le node STM32 refait un join à chaque redémarrage (`LORAWAN_FORCE_REJOIN_AT_BOOT` dans `LoRaWAN/App/lora_app.h`).

Après avoir compilé une nouvelle version du code et relancé le STM32, il faut faire un "Reset used DevNonces" dans les paramètres du node sur TTN (`Settings -> Join Settings -> Reset used DevNonces`).

## Logs sur le port série

Les logs sortent sur USART2, relié au port COM virtuel du ST-Link
("STMicroelectronics STLink Virtual COM Port" sous Windows) 115200 bauds, 8N1.
Vous pouvez utiliser n'importe quelle application de terminal série, ou bien vous pouvez ouvrir une "Command Shell Console" directement dans STM32CubeIDE (et pas dans une application externe). Le bouton est en bas à droite de l'IDE :

![](docs/ide_console_serial.png)

## Entrée analogique (exemple)

Broche PB14 (ADC_IN1) : tension d'entrée de 0 à 3,3 V.

Fichiers à explorer :
- `Core/Src/adc_if.c` : `SYS_GetIn1Level()`, exemple de lecture de l'ADC (à copier pour lire d'autres entrées)
- `Core/Src/main.c` : lectures de test au démarrage
- `Core/Src/sys_sensors.c` : `EnvSensors_Read()`, mesures lues avant chaque envoi
- `LoRaWAN/App/lora_app.c` : `SendTxData()`, construction de la trame LoRaWAN (la valeur de l'ADC n'y est pas encore : à vous de l'ajouter)
