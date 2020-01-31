### Préambule
Il est possible de controller les servos moteurs directement à partir d'un RaspberryPI. Cependant, cette méthode peu s'avérer être moins efficace dans certaines situations. Le texte qui suit explique les différentes étapes nécessaires à la communication entre le RaspberryPI, servant de cerveau, et un ou plusieurs Arduinos servant de controlleurs aux servos.

### Code nécessaire sur les Arduinos
Tout d'abord, il est nécessaire de programmer les Arduinos afin de pouvoir recevoir les instructions depuis le RaspberryPI via USB.

Voici un exemple de code simple en C pour le Arduino :

`  #include <Servo.h> `

  `String message = ""; // pour la réception du data depuis le usb`

  `Servo servos[2]; // incrémenter pour chaque servo connecté`
  
  `void setup() `
  `{ `
    `for (int i = 0; i < 2; i++) {`
     `servos[i].attach((9 + i)); `
    `}`
    `Serial.begin(9600); `
  `} `
 
  `void loop() `
  `{ `
    `if (Serial.available() > 0) {`
      `message = Serial.readString();`
    
      `String servo = message.substring(0,2);`
      `String vitesse = message.substring(3);`
      `Serial.println("Servo : " + servo);`
      `Serial.println("Vitesse : " + vitesse);`
    
      `int servoId = servo.toInt();`
      `int vitesseChoisie = vitesse.toInt();`
    
      `servos[servoId].write(vitesseChoisie);`
    `}`
  
  `}` 


Pour un cas spécifique ou la réception de données depuis certains censeurs, le code pourrait être facilement adapté. Dans l'exemple expliqué précédemment, le arduino reçoit un instruction sous cette forme : 00;180 où 00 est l'index du moteur et 180 la position désirée. 
 