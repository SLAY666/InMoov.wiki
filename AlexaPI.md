# Étapes d'installation: **Attention, doit être installé sur la plus récente version de Raspbian**

### 1. Création ou connexion au compte d'Amazon : https://developer.amazon.com 

   1.1 Une fois sur le site, dans la section "amazon alexa", cliquez sur "Alexa".

   1.2 Au haut de la fenêtre à gauche, cliquez sur les trois ligne pour voir le menu secondaire et 
       Appuyez sur "Products", puis sur "Alexa Voice Service".

   1.3 Cliquez sur le boutons "AVS Console".

   1.4 Cliquez sur "Products".

   1.5 Une fois sur la page des produits, cliquez sur le bouton "CREATE PRODUCT".

   1.6 Entrez les informations de votre device. ** Notez que le product ID sera réutilisé dans la 
       configuration de votre PI en tant que "Device_id".

   1.7 Configurer le "Security profile" et garder la page ouverte pour plus tard. 

Dans la section "Allow origins", entrez les URLs suivants: 

`https://localhost:5050 `,
`http://localhost:5050 `,
`http://IP_DE_VOTRE_DEVICE:5050`,
`https://IP_DE_VOTRE_DEVICE:5050`

Dans la section "Allowed return URLs

`https://localhost:5050/code `,
`http://localhost:5050/code `,
`http://IP_DE_VOTRE_DEVICE:5050/code`,
`https://IP_DE_VOTRE_DEVICE:5050/code`

Une fois la création du produit terminé, vous pouvez suivre les étapes du guide ci-dessous en commencant par l'étape 2 "Install AlexaPi".

https://github.com/alexa-pi/AlexaPi/wiki/Installation

Une fois le repository clôné, configuré votre device en allant dans le fichier de configuration: 
`opt/AlexaPi/src/config.yaml`

Voici le contenu du fichier config.yaml

`# See https://github.com/alexa-pi/AlexaPi/wiki/Audio-setup-&-debugging`
`# to get a better idea of how to set things in here`

`# Level of log output`
`# default: INFO`
`# set to DEBUG for verbose logging`
`logging: DEBUG`

`sound:`
  `# Name of your microphone device in PortAudio`
  `# leave empty for default`
  `input_device: ""`

  `playback_handler: "vlc"`

  `# you can go here with alsa, pulse or others`
  `# keep blank for the best audio output selected by the underlying code`
  `output: ""`
  `# output device for the audio output specified above,`
  `# currently supports ALSA only`
  `output_device: "default"`

  `# if left empty, won't be passed to the underlying library / command if it supports it`
  `# if it doesn't 100% will be used`
  `default_volume: 200`

  `# Means the same as above, but is used for media (playing music for example)`
  `# Leave blank to use the same setting as for speech content`
  `media_output:`
  `media_output_device:`
  `media_default_volume:`

  `# Some devices clip off the beginning/end of audio files being played back. The`
  `# value is the number of seconds of silence to pad the beginning and end of the audio. Only`
  `# the sox handler supports this configuration option.`
  `playback_padding: 0`

`# Amazon Alexa settings`
`alexa:`
  `Client_ID: amzn1.application-oa2-client.c899d317b5a84c69b49026951a2c3f1c`
  `Client_Secret: 7b88e00ec081b82aefce2efa1234ac04488464ab1417c8e3a30b2e566f43c43d`
  `Device_Type_ID: InMoovAlexa`
  `Security_Profile_Description:`
  `Security_Profile_ID: amzn1.application.2e602c3dded54e0e8958aba230dfb0ad`
  `refresh_token: "Atzr|IwEBII3tqdX7NI6VHKfDpc6TPksuvgb6UmGk6H5mLVq36bkmyPda1_ocZgjJt5Wcf_a9w2hS-7qWubrml9SmZgoeP9h8A3CBYM9bL931pm6BuYGieBVy1cdjlQmbNzCIgNRzfZDSlbMJ8uKWzsYCXHDAYDKm9zyT1m6-KIBXFPLRc7bwQwLBf-H0KBQ2HpKaYAHLR_FVzRCJF2g2sMwGDVb-QWGZ0BGaqj9y6fs8yJNlpHoAGI93GOfR1APj6KtWe-GLk8GPEFxAxMXBX_rYTJSN1aVLnW1AcjejoUftsXaSalCCcdG07Ize3_GipME_VTSwrWMPVY6nr_Uro9bcB9P-MzPFKQF9dn9YbMOeYa4E1blcrlGIY4COwQdkZbc7yXPHPYcJ5Dlp9pUCUYY1Lp-m-yqxNM-dd59kscZ3E6urMB6Lgxvoc6KDgo5HxtiS_DapNj0"`

`# See https://github.com/alexa-pi/AlexaPi/wiki/Triggers for the description of these options`
`triggers:`
  `platform:`
    `enabled: true`
    `voice_confirm: false`

    `# one of: oneshot-vad, continuous, continuous-vad`
    `event_type: "oneshot-vad"`

    `# only for "continuous" event_types`
    `long_press:`
      `# system command to run after pressing the button for _duration_ number of seconds`
      `# empty to disable`
      `command: ""`

      `# duration in seconds`
      `duration: 10`

      `# CURRENTLY DISABLED`
      `# optional audio file to play before executing the command`
      `# you might wanna use full path to make sure AlexaPi finds it`
      `# you can use {resources_path} for the path to the AlexaPi "resources" directory`
      `audio_file: "opt/AlexaPi/ressources/hello.mp3"`


  `pocketsphinx:`
    `enabled: true`
    `voice_confirm: true`

    `phrase: "in move"`
    `threshold: 1e-10`

  `snowboy:`
    `enabled: false`
    `voice_confirm: true`

    `# Use your own model or a file from the default snowboy distribution:`
    `#`
    `# {distribution}/alexa.umdl`
    `# {distribution}/snowboy.umdl`
    `# {distribution}/alexa/alexa_02092017.umdl`
    `# {distribution}/alexa/alexa-avs-sample-app/alexa.umdl`

    `model: "{distribution}/alexa/alexa_02092017.umdl"`
    `sensitivity: 0.5`


`# Commands to run before and after an interaction begins. Leave empty to disable.`
`event_commands:`

  `# Example used to lower shairport-sync volume during interaction with alexa`
  `#     startup: "amixer set shairportvolume 100%"`
  `#     pre_interaction: "amixer set shairportvolume 10%-""`
  `#     post_interaction: "amixer set shairportvolume 10%+""`
  `# Note this assumes you have redirected shairport-syncs audio to a seperate softdevice`
  `# with control "shairportvolume". Example asound.conf avalible in the scripts folder`

  `# Command to run at the start of AlexaPi`
  `startup: ""`

  `# Command to run after a trigger is detected but before an interaction begins`
  `pre_interaction: ""`

  `# Command to run after the interaction has completed`
  `post_interaction: ""`

  `# Command to run during a clean shutdown of AlexaPi`
  `shutdown: ""`

`platform:`
  `# Name of your platform, e.g. raspberrypi, orangepi, desktop`
  `device: "dummy"`

`platforms:`
  `# common config for all platforms (if they support the options)`
  `# can be overriden in the the respective platform sections`
  `common:`

  `chip:`
    `# GPIO Pin with button connected`
    `button: XIO-P1`
    `# GPIO Pin for the playback/activity light`
    `plb_light: XIO-P3`
    `# GPIO Pin for the recording light`
    `rec_light: XIO-P5`

  `raspberrypi:`
    `# GPIO Pin with button connected`
    `button: 18`
    `# GPIO Pin for the playback/activity light`
    `plb_light: 24`
    `# GPIO Pin for the recording light`
    `rec_light: 25`

  `orangepi:`
    `# GPIO Pin with button connected`
    `button: 20`
    `# GPIO Pin for the playback/activity light`
    `plb_light: 9`
    `# GPIO Pin for the recording light`
    `rec_light: 8`

  `desktop:`
    `min_seconds_to_record: 3`

  `dummy:`

  `magicmirror:`
    `# Magic Mirror - github.com/MichMich/MagicMirror`
    `# Integrates with MMM-AlexaPi module (github.com/dgonano/MMM-AlexaPi) to display listening, playback, etc status`
    `# Hostname of the AlexaPi HTTP server, leave empty for any name`
    `hostname: ""`
    `# Port the ALexaPi HTTTP server binds to`
    `port: 5055`
    `# Hostname of the Magic Mirror`
    `mm_hostname: "localhost"`
    `# Port of the Magic Mirror`
    `mm_port: "8080"`
    `# How ofter the Hearbeat fires in seconds`
    `hb_timer: 5`

  `hyperion:`
    `# Hostname of the Hyperion node's JSON server`
    `hyperion_json_host: "127.0.0.1"`
    `# Port of the Hyperion node's JSON server`
    `hyperion_json_port: 19444`
    `# Visual status as static 'color' or 'effect'`
    `# Overridden by 'hyperion_flash_state_xxx'`
    `hyperion_mode: "effect"`
    `# Running speed when visualizing as 'effect'`
    `hyperion_effect_speed: 1`
    `hyperion_priority: 1`
    `color_playback: [80, 213, 35]`
    `color_processing: [35,169,213]`
    `color_recording: [168, 35, 213]`
    `flash_duration: 500`
    `flash_frequency: 8`
    `# Use Strobe effect instead of default effect or static color`
    `flash_state_playback: true`
    `flash_state_processing: false`
    `flash_state_recording: false`
    `# Visualize playback state`
    `indicate_playback: true`
    `#Also print json request/response when in debug mode`
    `verbose: false`

  `serial:`
    `port: "/dev/ttyACM0"`
    `baudrate: 9600`
    `messages:`
      `trigger: ""`
      `playback_start: "g"`
      `playback_end: "x"`
      `recording_start: ""`
      `recording_end: ""`
      `processing_start: ""`
      `processing_end: ""`
      `failure: ""`
      `success: ""`