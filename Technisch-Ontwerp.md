# Health System
### Purpose

The health system provides a framework for managing the health of players and enemies in a game. It allows for tracking health values, applying damage, triggering events on health changes.

### Components


1.	PlayerHealth

•	Responsibilities:

•	Tracks the current health value of the player.

•	Provides methods to take damage and update the health value.

•	Triggers events on health changes and zero health.



•	Interfaces:

•	GetCurrentHealth(): Returns the current health value of the player.



•	Events:

•	onHealthChanged(health): Event triggered when the player's health changes. Provides the updated health value.

•	onDeath(): Event triggered when the player's health reaches zero.



2.	EnemyHealth

•	Responsibilities:

•	Tracks the current health value of an enemy.

•	Provides methods to take damage, handle enemy death, and update the health value.

•	Triggers events on health changes and enemy death.

 


•	Interfaces:

•	GetCurrentHealth(): Returns the current health value of the enemy.



•	Events:

•	onHealthChanged(health): Event triggered when the enemy's health changes. Provides the updated health value.

•	onDeath(): Event triggered when the enemy dies.



3.	IDamage

•	Interface

•	TakeDamage(Damage): this is an interface that gives the damage to both player and enemy 

 


### Usage

1.	Attach the PlayerHealth script to the player object in the game.

2.	Attach the EnemyHealth script to enemy objects.

3.	IDamage doesn’t need to be attached to anything



### Example Workflow

1.	The player or enemy takes damage by calling the TakeDamage(amount) method of their respective health scripts.

2.	The health script updates the current health value and triggers the onHealthChanged(health) event.

3.	Any scripts listening to the onHealthChanged event, such as a healthslider, receive the updated health value and update the UI accordingly.

4.	If the health value reaches zero, the health script triggers the OnDeath() event.

5.	Any scripts listening to the OnDeath event can perform actions such as game over for the player or enemy death.



### Conclusion

The health system provides a flexible and modular solution for managing health in a game. It separates the logic for tracking health, applying damage.





# Waypoint System

Waypoints worden verzameld in de Waypoint Manager Singleton, en worden vervolgens een Bezier path erdoor aangewezen. Deze gebruikt een Quadratic Bezier calculatie waar de curve strength de deviatie van de twee onzichtbare punten voorstelt. Hieronder heb ik een voorbeeld van mijn workflow in Unity, waar ik gebruik maak van editor buttons om een level lay-out te creëren. 

![Een gif van hoe het waypoint systeem werkt](https://cdn.discordapp.com/attachments/1090535677290086440/1106490616780685322/Animation.gif)

Hier is een visueel voorbeeld hoe een Bezier Curve werkt in een wiskundige manier.

![Bezier path wiskunde](https://upload.wikimedia.org/wikipedia/commons/d/db/B%C3%A9zier_3_big.gif)

Lijnen worden getrokken, allemaal met dezelfde positite tussen A en B gerepresenteerd door t die tussen 0.0 en 1.0 staat. Het bezier punt is waar al deze lijnen gezamelijk bij elkaar komen. De formule daarvoor is: 

![9079c197914f4bb93341b43c37018543920684fd](https://github.com/Bjorn-O/Project_Kaiju/assets/54799110/ffd25032-e7f4-47a5-b1ca-974f00a041a5)


