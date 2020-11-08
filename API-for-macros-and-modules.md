## How to roll tables from macros
Available from Better RollTables 1.1

How to roll loot in Chat:
```js
const table = game.tables.getName("Loot Table");
game.betterTables.generateChatLoot(table);
```

How to roll a table that is inside a compendium
```js
(async () => {
const contents = await game.packs.get("name.of.the.compendium").getContent();
const table = contents.find(i => i.name === `Treasure Hoard: Challenge 11-16`);
game.betterTables.generateLoot(table);
})()
```


How to roll loot and populate an Actor:
```js
const table = game.tables.getName("Loot Table");
game.betterTables.generateLoot(table);
```

How to roll a story table:
```js
const table = game.tables.getName("Random NPC");
game.betterTables.generateChatStory(table);
```

How to roll a table as a Better table:
```js
const table = game.tables.getName("Random NPC");
game.betterTables.betterTableRoll(table);
```

the above code works when your table is in the world. If you want to get a table from a compendium you need to have the code for that

## How to generate tables from compendia
you can make a macro using some API provided by better rolltables for example the most simple one to transform a full compendium into a rollable table

```js
game.betterTables.createTableFromCompendium("001 TABLE", "dnd5e.items");
```
you can copy and paste the above line into a macro. It will take the content of the compendium _"dnd5e.items"_ and create a new rollable table named _"001 TABLE"_

but there is more! you can also filter a compendium or customize the weights of each tableResult providing an optional predicate function when calling _createTableFromCompendium_

```js
game.betterTables.createTableFromCompendium("001 TABLE",
    "dnd5e.items",
    { weightPredicate: predicate }
);
//this function can return the weight to use in the table. (0 will not include the item)
function predicate(entity) {
    if(entity.type != "consumable") return 0;
    if(entity.data.data.consumableType != "potion") return 0;
    return 1;
}
```
With the above function you will only select potions from the dnd5e.items compendium. returning 0 will filter those results out.

another example to change the weights, based on the item rarity is the following
```js
game.betterTables.createTableFromCompendium("001 TABLE",
    "dnd5e.items",
    { weightPredicate: predicate }
);

function predicate(entity) {
    if(entity.type != "loot") return 0;
    switch (entity.data.data.rarity) {
        case "Common":
            return 16;
        case "Uncommon":
            return 8;
        case "Rare":
            return 4;
        case "Very rare":
            return 2;
        case "Legendary":
            return 1;
        default:
            return 0;
    }
}
```