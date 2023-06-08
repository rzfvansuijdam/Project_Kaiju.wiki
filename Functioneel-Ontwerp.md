
## Origineel concept en inspiraties

Project Kaiju, nu titelt Zeebeest, begon als een 3-speler co-op PVE spel waar je gezamenlijk een boot bemande waar bij alle drie de players een anders deel van het schip bestuurd:de stuurman, gunner en een spotlight gunner om het moster te stunnen. De spelers moeten communiceren om eerst het monster te stunnen en daarna moet de gunner met een machinegeweer het monster damagen dus communiceren tussen spelers om nuttige informatie zoals de locatie van het monster is van belang om zijn attacks te vermijden en om hem aan te vallen om het uiteindelijk te verslaan via teamwork en stratagie

## Pivot concept
Nu is Zeebeest een single-player, on-rail shooter. De speler bemand een turret-stijl geweer aan de voorkant van een kleine boot, klein genoeg om door de kleine havens te varen waar de oktopus aanvalt. In een donkere atmosfeer vecht je met het monster groter dan leven, maak je geen zorgen, de boot houdt zijn koers. De koers volgt een pad naar het monster terwijl je ondertussen meerderen tenktakels van het monster tegenkomt die je moet verslaan voordat ze je aan vallen en als je de tentakels heb verslagen ga je door naar de haven als je niet nog een keer word tegen gehouden

## Gameplay en Doel
Het doel van het spel is om aan het eind van het level te komen door tijdens de game tegen tentakels te vechten die je pad naar het monster versperd. De speler vaart tegen de klok met een kleine levens meter die de speler hoog moet houden met snelle reacties en snellere keuzes.



## Enemy attacks

Het monster heeft verschillende soorten attacks die door onderdelen van het monster word uitgevoerd de tentakel kan een sweep attack die attacks valt jouw schip aan en er komt een grote golf die de boot laat schudden waardoor het lastig word om goed te richten
En de smash attack is de light attack van het monster die een beetje schade aan je boot doet

### Het groote hoofd  heeft 4 verschillende attacks: 
•	de roar attack stunned je character en summoned meerdere tentakels die je in een combo aanvallen,
 
•	de bite attack doet veel directe schade aan je boot,

•	de charge attack doet weinig schade aan je boot maar je word door een wave weg ge blast waardoor je weer tentakels moet verslaan om terug naar het hoofd te gaan de charge attack, 

•	De spike attack is de groote spike op de achterkant van het hoofd daat in een snelle motion naar voren gaat en een medium amount aan damage doet

### De aanvallen kunnen worden gecancelled door het monster te stunnen als het begint met zijn attack

•	De roar attack kan gecanceld worden door een glowing abces te schieten wanneer hij net zijn mond opent het moet snel want als hij begint met schreeuwen kan je er niet meer opschieten

•	De bite attack kan je op de zelfde manier als hierboven annuleren

•	De charge attack kan gecancelled door op zijn nek te schieten net voordat hij je aanvalt

•	De spike attack kan gecancelled worden door op de tip van de spike te schieten voordat hij je raakt



## Player attacks

De player kan 5 verschillende attacks doen waarvan 2 op de boot zelf zijn en drie zijn support attacks vanuit de main ship de je kan helpen met enemy’s stunne of veel damage te doen

De player boot attacks
•	De machine gun doet een medium amount of damage en kan overheaten 

•	Ram attack doet nietzeveel damage als de gun maar stunned de tentakels voor een korte tijd

De support ship attacks

•	Main gun barrage gebruikt het cannon om een redelijk amount damage te leveren in een klein gebied

•	Sonar ping doet geen damage maar stuns alle enemy’s voor een lange tijd maar daarna worden de enemy’s boos en krijgen ze een boost in damage health en speed   

•	Missile attack is een missile die heel veel schade doet en is een insta kill voor meesten enemy’s


## Interacties

Hier onder kan de interacties vinden die de speler heeft met het spel, wat voornamelijk via het geweer is. 

```mermaid
  flowchart TD;
      idStart(( ))-->idMouseEvent(Player moved mouse);
      idMouseEvent-->idRot(Rotate gun towards mouse position);
      idStart-->idA(Player pressed the A key);
      idA-->idPanRight(Pan camera to the right and rotate the gun with it);
      idStart-->idD(Player pressed the D key);
      idD-->idPanLeft(Pan camera to the left and rotate the gun with it);
      idRot-->idStop(( ));
      idPanRight-->idStop;
      idPanLeft-->idStop;
```

hier is de interacties met de ram attack

```mermaid
flowchart TD
    A(player pressed W) --> B(boat rams forward and weapon get locked)
    B --> C(enemy is stunned)
    C --> D(boat moves back)
    D --> E(gun is able to shoot again)
    E --> F(after 5 seconds the tentacles an attack again)
    F --> A[Ram has a 20 second countdown]
```
 
