## How to roll tables from macros
Available from Better RollTables 1.1

How to roll loot in Chat:
```js
const table = game.tables.getName("Loot Table");
game.betterTables.generateChatLoot(table);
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

the above code works when your table is in the world. If you want to get a table from a compendium you need to have the code for that