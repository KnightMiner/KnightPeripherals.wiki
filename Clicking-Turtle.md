The clicking turtle is a turtle upgrade added by KnightPeripherals. It can be used to automatically right click blocks.

## Recipe

To create a clicking turtle, simply craft a turtle with a turtle claw. A turtle claw can be crafted as follows: 

![Crafting recipe](http://imgur.com/OrkUZC4.png)

## Usage

In order to use the clicking function, the turtle must first be wrapped using [`peripheral.wrap( String side )`](http://www.computercraft.info/wiki/Peripheral.wrap). The wrapped peripheral exposes the following functions:

* `click( [ Boolean sneak ] )`: Right clicks the block in front of the turtle
* `clickUp( [ Boolean sneak ] )`: Right clicks the block above the turtle
* `clickDown( [ Boolean sneak ] )`: Right clicks the block below the turtle

The parameter `sneak` determines whether the turtle should be sneaking. It defaults to `false`.

### Fuel

A fuel cost can be set in the config to make the turtle require fuel to right click. By default, it requires no fuel.

### Result

The turtle will return `true` after one tick if it clicked on the block. Note that this in unrelated to if the block can actually be clicked, as some modded blocks don't properly return `true` when right clicked.

If the function cannot right click, it will return `false` plus one of the following reasons:

* `No block at target`: The target block is air, the clicking turtle can only right click blocks.
* `Not enough fuel`: A fuel cost was enabled in the config, and the turtle does not have enough fuel to right click.