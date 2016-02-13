The explosive turtle is a turtle upgrade added by KnightPeripherals. It can be used to automatically cause explosions, similarly to a minecart with TNT.

## Recipe

To create an explosive turtle, simply craft a turtle with TNT.

## Usage

In order to use any of the functions, the turtle must first be wrapped using [`peripheral.wrap( String side )`](http://www.computercraft.info/wiki/Peripheral.wrap). The wrapped peripheral exposes several functions.

### Bomb

The bomb functions can be used to place TNT from the turtle's inventory. The TNT when it explodes will trigger a player kill.

* `bomb()`: Places TNT in front of the turtle
* `bombUp()`: Places TNT above the turtle
* `bombDown()`: Places TNT below the turtle

#### Result

If successful, the turtle will wait about 1 tick and return `true`.

If the function cannot place TNT, it will return `false` plus one of the following reasons:

* `Block at location`: There is a block at the target, the turtle can only place TNT into air or liquids.
* `No TNT found in slot`: The selected slot does not contain TNT.