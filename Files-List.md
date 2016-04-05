### AIHardPlayer
A type of player. This AI  will know directions of ships. When it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.

### AIMediumPlayer
A type of AIPlayer where it will try and destroy a ship if it has found a ship.

### AIOption
Holds the different AI difficulty levels.

### AIPlayer
A type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles.

### AttackResult
AttackResult gives the result after a shot has been made.

### BattleShipGame
The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.