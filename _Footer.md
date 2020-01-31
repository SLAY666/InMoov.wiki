# Voici le schéma pour le fonctionnement du GUI pour Inmoov : 

![schema](https://user-images.githubusercontent.com/31974203/73569713-f0617e80-4438-11ea-900c-2decbbf61388.png)

En bref, 
* Le UI consiste en une application React communiquant avec un serveur nodejs, ces services sont hébergés sur un cluster kubernetes fournis par Google Cloud. 
* Le serveur node écoute pour une ou des connexions venant des RaspberryPi utilisés pour opérer les servos d'InMoov, ceux-ci doivent lancer le serveur python permettant d'envoyer des commandes au servos via le hat qui est connecté au Pi.
* Pour qu'une connexion s'éffectue, le serveur python doit se connecter en client au serveur nodejs via un système de Sockets.
* Lors d'une connexion, le client se voit attribué un ID et le ui affiche le client connecté, il devient possible d'ajouter des channels au client pour contrôler les servos connectés.
* L'utilisateur peut donc alors transmettre des angles précis auxquels le servo sélectionné va se diriger, permettant de bouger une partie d'InMoov.