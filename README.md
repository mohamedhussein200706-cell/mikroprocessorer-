# Embedded Systems – Grunder

Mina personliga anteckningar om inbyggda system och elektronik.

Ett inbyggt system är en liten dator som sitter inuti en sak, till exempel en mikrovågsugn eller en tvättmaskin.

![Inbyggt system](bilder/inbyggt-system.svg)

## Mikroprocessor
- Datorns hjärna.
- Bearbetar data och utför instruktioner.
- Styr olika operationer i ett system.

![Arduino Mega](bilder/arduino-mega.jpg)

Det svarta chippet i mitten av kortet är hjärnan som kör koden.

Den läser koden man skriver och gör det som står i den.

## Sensor
- Upptäcker och mäter förändringar i omgivningen.
- Kan mäta temperatur, ljus, rörelse och avstånd.
- Skickar information till ett elektroniskt system.

Exempel: en ljussensor kan känna av när det blir mörkt så att en lampa tänds.

## Arduino
- En plattform för elektronik och programmering.
- Man skriver koden i C++.
- Bibliotek är färdig kod som man kan använda.
- Kompilering är när datorn gör om koden så att Arduinon förstår den.

### Exempelkod

Den här koden får en lampa att blinka:

```cpp
void setup() {
  pinMode(13, OUTPUT);
}

void loop() {
  digitalWrite(13, HIGH); // lampan tänds
  delay(1000);            // vänta 1 sekund
  digitalWrite(13, LOW);  // lampan släcks
  delay(1000);            // vänta 1 sekund
}
```

`setup()` körs en gång när Arduinon startar och `loop()` körs om och om igen.
