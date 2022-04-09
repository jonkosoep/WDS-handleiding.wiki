# Aantekeningen

### Je begint elke functie tussen twee haakjes (  )**

### Setup/ serila.begin/serial.print
 **Met serial.begin kun je aangeven welke snelheid de arduino praat nmet de computer dit doe je meestal op (9200)**
 **Dit zet je altijd in elk bestand dat je aanmaakt**
 **In de vorm van: **

Void setup()
{ 
	Serial.begin(9200);
}

**Met Serial.print kun je een stukje tekst weergeven**
**Gaat als volgende:**

void loop()
{
	Serial.print(“Hello World”);
} 


### **Variabelen**
Int ledPin = 13;
Int = Datatype
ledPin = Variabelnaam, dit kan bijvoorbeeld ook “RodeLedPin” zijn. Het maakt niet uit hoe je dit noemt.
13 = Toekenning waarde (optioneel)


### Operatoren
**Operatoren** = Plus, min , keer , delen door. (= , - , * , / )

### Syntax
**Syntax** = De manier waarop je de taal schrijft (dus met of zonder hoofdletters etc)
Bij de toets kijken ze naar de syntax die je gebruikt, blijf hier consistent in.

### Statement
**Statement** = een uitvoerbare regel code, dit sluit je altijd af met ;

### Scope
**Scope** = Geeft aan bij welke statements waarbij horen, dit doe je binnen twee curling bracket:s { }

### Breadboard
**Breadboard** = waar je al je pinnetjes naartoe brengt. Ze zijn op allemaal manieren doorverbonden.
 
### Jumper-wires
**Jumper-wires** = De kabeltjes die je gebruikt

### Weerstand
**Weerstand** = bij de goud of zilveren band is het einde van de weerstand, je kijkt dus vanaf de andere kant naar de gouden band toe.

### LEDS
**LEDS** = + is anode, - is cathode. 

De lange steel van de led is +
De korte steel van de led is –

-	(dus de cathode) die zet je altijd op GRND
+	(dus de anode) Die zet je altijd op 5v vanuit je arduino

### Druk knopjes
**Drukknopjes** (Switch) = die zijn altijd verticaal verbonden.
De eerste paar miliseconden van dat je het knopje indrukt. Dan heb je altijd een dender (bounce) 
Dit houd in dat wanneer je het knopje indrukt dat hij een paar keer gaat stuiteren als het ware.Dit leest je arduino. Stel daarom altijd in dat de arduino pas het knopje gaat lezen na een bepaalde tijd.
Dit doe je met een delay

### Beslissingen
**Beslissingen**=
< kleiner dan
<= kleiner dan of gelijk aan
> groter dan
>= Groter dan of gelijk aan
== gelijk aan
!= Niet gelijk aan 

### Keuzestructuren
**Keuzestructuren** : 
-	If
-	Else if
-	Else

### Herhaling (lussen)
**Herhaling: lussen**
Je voert een stukje code steeds opnieuw uit, dit doe je met “while”.
Bijvoorbeeld 
while(condition)

Je hebt ook een “for” loop
For bestaat uit 3 statements,
Volgorde hiervan
1.	 int i = 0;
2.	i < 10;
3.	i++;
dan krijg je:
for(int i = 0; i < 10; i++)

i++ is kort voor: i = i + 1


# hello world elke 2 sec
![image](https://user-images.githubusercontent.com/35953244/161533958-c5ce9a10-41ed-44b9-a278-6060d135e498.png)

### De code hiervan kun je copy pasten (dubbelcheck of het klopt)

```
// C++ Code
// 
void setup ()
{
    Serial.begin (9200) ;
}

void loop ()

{
    int i = 1;
    while ( i < e 10 )
    {
          Serial.print ("Hello World") ;
          i ++;
                delay (2000) ;
    }

}
 ```
# herhaling van 0tm10
![image](https://user-images.githubusercontent.com/35953244/161534011-d97a21da-1589-4f5c-b541-de8936a8f9ef.png)

# 0 tot 100 in stappen van 2 en herhaald het
![image](https://user-images.githubusercontent.com/35953244/161534033-4e4f2da6-80a4-436d-bf16-41fae7d7c67b.png)

# schema voor de knop
![image](https://user-images.githubusercontent.com/35953244/161534056-fa5e0fc6-c39b-4806-b59b-9dd7c2923afb.png)



```
/*
  Button

  Turns on and off a light emitting diode(LED) connected to digital pin 13,
  when pressing a pushbutton attached to pin 2.

  The circuit:
  - LED attached from pin 13 to ground
  - pushbutton attached to pin 2 from +5V
  - 10K resistor attached to pin 2 from ground

  - Note: on most Arduinos there is already an LED on the board
    attached to pin 13.

  created 2005
  by DojoDave http://www.0j0.org/
  modified 30 Aug 2011
  by Tom Igoe

  This example code is in the public domain.

  http://www.arduino.cc/en/Tutorial/Button
*/

// constants won't change. They're used here to set pin numbers:
const int buttonPin = 6;     // the number of the pushbutton pin
const int ledPin =  2;      // the number of the LED pin

// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);

  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == HIGH) {
    // turn LED on:
    digitalWrite(ledPin, HIGH);
  } else {
    // turn LED off:
    digitalWrite(ledPin, LOW);
  }
}
```