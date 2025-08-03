# Basic Tile

## Move Tile
<img width="64" height="64" alt="MoveForward" src="https://github.com/user-attachments/assets/6e97c0c9-8c64-41e6-b3d4-844499746354" />

Action:  Move player 1 game tile forward in the direction of facing


## Rotate Tile
<img width="64" height="64" alt="RotateLeft" src="https://github.com/user-attachments/assets/d620bb59-9cfb-431f-9cc0-4c9fe05a51d8" /> Rotate Left
<img width="64" height="64" alt="RotateRight" src="https://github.com/user-attachments/assets/24003ee4-cb70-4f16-8acf-2699821b75f9" /> Rotate Right

Action:  Rotate the player 90 Degree. Rotate Left rotate clockwise, Rotate Right rotate CounterClockwise.

## Bit-shift Tile
<img width="64" height="64" alt="BitShift" src="https://github.com/user-attachments/assets/74283466-f907-44b7-bf79-cdad41b6336d" />

Description: The first attack tile player will use.
Action: Attack the enemy 1 tile forward. Currently, enemy will recieve -1 hit point.

# Variable Manipulation Tile

These are tile that manipulate variable in game tile. Every tile in the map can store a value in it.

## Initialize Variable Tile
<img width="64" height="64" alt="Variable" src="https://github.com/user-attachments/assets/0cf3c911-d2b3-484e-a89a-074905ec6ebb" />

Action: When executed, the tile that the player is standing on / selected (WIP) will initialize the variable, and can be manipulate. By default, the variable value are 0.

## Increment, Decrement Tile
<img width="64" height="64" alt="Increment" src="https://github.com/user-attachments/assets/edaf8126-6933-4100-b15a-2078dd548b08" /> Increment
<img width="64" height="64" alt="Decrement" src="https://github.com/user-attachments/assets/d710fd57-5257-446c-a0f9-69f3f404d791" /> Decrement

Action: When executed, the variable value at the tile standing / selected be increment/decrement.

## Select Standing tile
<img width="64" height="64" alt="SelectStandingTile" src="https://github.com/user-attachments/assets/707c7c27-e249-47b6-9ca6-43771c074603" />

Action: When executed, select the tile that you are standing on. The tile selected will be highlighted.

## Move to Next tile
<img width="64" height="64" alt="SelectNextTile" src="https://github.com/user-attachments/assets/cba9ab59-0e46-44bc-ad43-e53a554fb3ad" />

Action: When executed, if any tile isnt selected, do nothing. Otherwise, move the selection to the next tile, based on the direction that player are facing 

# Variable Using Tile

These are tile that consume the tile variable and do action according to the variable value. When execute, the variable will be cleared, unless the action said otherwise.

## Uproot Variable
<img width="64" height="64" alt="UprootVariable" src="https://github.com/user-attachments/assets/98aaf84a-64ec-43b7-a573-0fa3e27aa3dd" />

Action: On selected tile, if enemy is standing on that tile, enemy will recieve -x hit point (TODO: is this too OP?)

## Variable Heal
<img width="64" height="64" alt="HealFromVariable" src="https://github.com/user-attachments/assets/79b5828d-dd1b-4e07-8420-fe025ff8a590" />

Action: On selected tile, if you are standing on it, you will heal +x hp. (TODO: is this OP too?)

## Raise Tile
<img width="64" height="64" alt="RaiseTile" src="https://github.com/user-attachments/assets/3014764b-0d78-447c-b9ce-e8ef9e02c354" />

Action: On selected tile, raise the height the tile by x amount. Normally, treat this raised tile as a 1x1 wall. You cannot move to that tile unless you can jump above x height with Jump Tile Action.

## Jump From Tile
<img width="64" height="64" alt="JumpFromTile" src="https://github.com/user-attachments/assets/7f99c2dc-cc7c-4313-b437-57314ef47cec" />

Action: On selected tile, jump from the tile by x amount of height. You can use this tile to pass through the raised tile if the x amount of height is greater than raised tile height.






 
