### Overview
One of the core mechanics of Skyblock is to get more blocks using cobblestone generators. This is a mechanic present in vanilla minecraft. To get an ore like iron, players usually make mob farms as zombies have a small chance of dropping ingots. 

A Simple Implementation of a Generator:
![Image was not found, please contact ProSavage#7131 !](https://i.imgur.com/BBmp2sn.png)

You might have noticed that this generator has _Iron Ore_ instead of _Cobblestone_.<br/>
SkyblockX allows you to enhance the vanilla minecraft cobblestone generators into ore generators. 

These generators can be configured to show any physical block with random probabilities. <br/>
Inside `config.json` you can find the `generatorProbability` option. The option is basically a map of generator levels to their respective probability. You can add as many levels as you would like and as many items into each generator as you want. 

The default level is the first one. <br/>
Lets take a look:
```json
"1": [
      {
        "value": "COBBLESTONE",
        "weight": 5
      },
      {
        "value": "GOLD_ORE",
        "weight": 1
      },
      {
        "value": "IRON_ORE",
        "weight": 1
      },
      {
        "value": "COAL_ORE",
        "weight": 3
      }
    ]
```
Each value we find inside the square brackets is considered a _weighted item_. <br/>
Lets narrow down to one of these items.
```json
{
 "value": "COBBLESTONE",
 "weight": 5
}
```
Each item's _value_ field is the material name for the block that it is supposed to form. <br/>
The _weight_ field controls how likely the probability of it is to spawn. The value will be relative dependent on the other weighted items' weight as well. You can add as many weighted item's as you want to each level. Just dont forget the `,` between each item!
