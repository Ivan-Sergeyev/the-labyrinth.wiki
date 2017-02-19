Tiles:
 * empty
 * hole (teleports the player to the next hole in a cycle)
 * river (+ headspring(s) & mouth, moves the player two tiles with the flow)
 * hospital (heal)
 * armory (ammo refill)
 * exit
There can be walls separating tiles.

The treasure is initially situated on an empty tile.

Player actions:
 * skip turn (no direction)
 * walk (directional)
 * bomb a wall (directional, consumes a bomb)
 * shoot (directional, consumes a bullet)
 * melee (no direction, consumes a dagger)
4 directions: left, right, up, down

Player states:
 * healthy -- can perform any action
 * wounded -- cannot attack and carry the treasure

For modifications see the two Wikipedia articles.