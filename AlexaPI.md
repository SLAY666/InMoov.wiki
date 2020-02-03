# Étapes d'installation:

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
opt/AlexaPi/src/config.yaml