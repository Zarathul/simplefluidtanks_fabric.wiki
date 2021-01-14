![](https://github.com/Zarathul/mcmodwikis/blob/master/simplefluidtanks/logo.jpg)

Simple Fluid Tanks is a mod that allows you to store fluids in an expandable multiblock structure. It is best used in conjunction with other, usually tech related mods.
 
# Features

* No fixed layout. Build in almost any size and shape you want.
* Comparator support.
* In-game mod configuration (/sft config).

# Recipes

Default recipes can be changed using data packs.

Fluid Tank (glass, iron ingots)

![](https://github.com/Zarathul/mcmodwikis/blob/master/simplefluidtanks/tank_recipe.png)

Valve (slimeballs, iron ingots, fluid tank)

![](https://github.com/Zarathul/mcmodwikis/blob/master/simplefluidtanks/valve_recipe.png)

Wrench (iron ingots)

![](https://github.com/Zarathul/mcmodwikis/blob/master/simplefluidtanks/wrench.png)

Portable tank (slimeball, iron ingots, gold ingots, fluid tank)

![](https://github.com/Zarathul/mcmodwikis/blob/master/simplefluidtanks/portable_tank_recipe.png)

# Mechanics
 
## The multiblock structure

To build a functional tank you start by placing as many tank blocks as you want. The only important thing to note here, is that placing them diagonally won't work. They have to be directly adjacent to at least one other tank block. When you try it yourself, you'll probably notice that they're not rendered with connected textures. That's to indicate that they're not yet part of a multiblock tank. To complete the multiblock structure you simply place a valve block directly adjacent to one of the fluid tanks. You'll notice that the fluid tanks are now all connected.

![](https://github.com/Zarathul/mcmodwikis/blob/master/simplefluidtanks/unlinked_tanks.jpg)
![](https://github.com/Zarathul/mcmodwikis/blob/master/simplefluidtanks/tank_with_fluid.jpg)

## Capacity

Every tank block by default has a capacity of 32 buckets. The valve also counts as a tank adding to the total capacity. To increase the capacity of an existing multiblock tank, place more tank blocks then rightclick the valve with the wrench. To remove tank blocks from the structure, sneak rightclick them with a wrench. If there's not enough capacity left to store all the fluid after removing a tank, the excess fluid will be lost.
The valve

There can be only one valve per multiblock structure. Putting fluid into a tank or getting it out can only be done via the valve. To do so, either use buckets or transportation methods added by other mods that use Forge's Fluid API (e.g. some sort of pipes). To get an indication how full the tank is, or for automation purposes, you can place a comparator next to a valve. It works exactly like it does with chests. The fuller the tank, the stronger the emitted signal.

![](https://github.com/Zarathul/mcmodwikis/blob/master/simplefluidtanks/comparator.jpg)

## Ingame Config UI

Use the slash command "/sft config" to show the ingame configuration UI.

![](https://github.com/Zarathul/mcmodwikis/blob/master/simplefluidtanks/ingame_config_ui.png)