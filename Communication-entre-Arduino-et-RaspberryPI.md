### Préambule
Il est possible de contrôler les servos moteurs directement à partir d'un RaspberryPI. Cependant, cette méthode peu s'avérer être moins efficace dans certaines situations. Le texte qui suit explique les différentes étapes nécessaires à la communication entre le RaspberryPI, servant de cerveau, et un ou plusieurs Arduinos servant de controlleurs aux servos.

### Code nécessaire sur les Arduinos
Tout d'abord, il est nécessaire de programmer les Arduinos afin de pouvoir recevoir les instructions depuis le RaspberryPI via USB.

Voici un exemple de code simple en C pour le Arduino :

```c
#include <Servo.h> 

String message = ""; 
Servo servos[2];
 
 
void setup() 
{ 
  for (int i = 0; i < 2; i++) {
   servos[i].attach((9 + i)); 
  }
  Serial.begin(9600); 
} 
 
 
void loop() 
{ 
  if (Serial.available() > 0) {
    message = Serial.readString();
    
    String servo = message.substring(0,2);
    String vitesse = message.substring(3);
    Serial.println("Servo : " + servo);
    Serial.println("Vitesse : " + vitesse);
    
    int servoId = servo.toInt();
    int vitesseChoisie = vitesse.toInt();
    
    servos[servoId].write(vitesseChoisie);
  }
} 
```
Pour un cas spécifique ou la réception de données depuis certains censeurs, le code pourrait être facilement adapté. Dans l'exemple expliqué précédemment, le arduino reçoit un instruction sous cette forme : 00;180 où 00 est l'index du moteur et 180 la position désirée. 

### Code nécessaire sur le RaspberryPi
Voici ce qui a été fait lors des premières cours afin de tester les connexions et de vérifier s’il était possible de donner des instructions au moteur grâce à un GUI  

Voici le code afin d’obtenir une telle interface : 

```python
import serial
import sys
from tkinter import *
class MyWindow:
    def __init__(self, win):
        self.arduino = serial.Serial('COM6')
        self.x = int(sys.argv[2])
        self.lbl1 = Label(win, text='Moteur 1')
        self.t1 = Label(win, text=self.x)
        self.lbl1.place(x=5, y=50)
        self.t1.place(x=160, y=50)
        # BOUTON 2
        self.y = 0.00
        self.lbl2 = Label(win, text='Moteur 2')
        self.t2 = Label(win, text=self.y)
        self.lbl2.place(x=5, y=100)
        self.t2.place(x=160, y=100)

        # Les plus
        btnp = Button(window, text="+", fg='black', command=lambda: self.modifier(1, 1))
        btnp.place(x=300, y=50)
        btnp1 = Button(window, text="++", fg='black', command=lambda: self.modifier(1, 10))
        btnp1.place(x=325, y=50)
        btnp2 = Button(window, text="+++", fg='black', command=lambda: self.modifier(1, 100))
        btnp2.place(x=350, y=50)

        # Les moins
        btnm = Button(window, text="-", fg='black', command=lambda: self.modifier(1, -1))
        btnm.place(x=125, y=50)
        btnm1 = Button(window, text="--", fg='black', command=lambda: self.modifier(1, -10))
        btnm1.place(x=100, y=50)
        btnm2 = Button(window, text="---", fg='black', command=lambda: self.modifier(1, -100))
        btnm2.place(x=75, y=50)

        # Les plus
        btnp2 = Button(window, text="+", fg='black', command=lambda: self.modifier(2, 1))
        btnp2.place(x=300, y=100)
        btnp21 = Button(window, text="++", fg='black', command=lambda: self.modifier(2, 10))
        btnp21.place(x=325, y=100)
        btnp22 = Button(window, text="+++", fg='black', command=lambda: self.modifier(2, 100))
        btnp22.place(x=350, y=100)

        # Les moins
        btnm2 = Button(window, text="-", fg='black', command=lambda: self.modifier(2, -1))
        btnm2.place(x=125, y=100)
        btnm21 = Button(window, text="--", fg='black', command=lambda: self.modifier(2, -10))
        btnm21.place(x=100, y=100)
        btnm22 = Button(window, text="---", fg='black', command=lambda: self.modifier(2, -100))
        btnm22.place(x=75, y=100)

    def modifier(self, moteur, valeur):
        print(moteur)
        print(valeur)
        if moteur == 1:
            print('Rentrer dans le 1', self.x)
            self.x += valeur
            self.t1.config(text=self.x)
            self.arduino.write(bytes('00;'+str(self.x), encoding="ascii"))
            self.arduino.close()
        if moteur == 2:
            print('Rentrer dans le 2' , self.x)
            self.y += valeur
            self.t2.config(text=self.y)
            self.arduino.write(bytes('01;'+str(self.y), encoding="ascii"))
            self.arduino.close()
window = Tk()
mywin = MyWindow(window)
window.title('Hello Python')
window.geometry("500x300+10+10")
window.mainloop()
```
De plus, il est important de remplacer le « COM6 » par le port qui correspond à votre Arduino. Afin de déterminer le port attribué à votre Arduino il faut installer l’application Arduino sur votre poste puis aller dans l’onglet « outils » puis appuyer sur port.




 \-Étienne Bouchard, Lisa Caissy, Jimmy Pellerin