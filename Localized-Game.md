One of the fast panels at GDC helped me decide on it. It is good practice to make the game "modular enough" so that a few things can easely be changed and fixed later on the game. Things that are important like player messages, texts, dialogs, settings, all those should be accessible in the same place, so in case you have to redo something of the story, change someone's name or simply fix a typo you can do it in practically 0 time.

The dialogs, the tracery rules, tags, game labels, itens, are all in a CSV file that can be easely changed manually by people that want to help with translation and localization of the game, or maybe suggest changes to the dialogs, it is easy to access, easy to change, just an ID has to be changed ingame, makes for smaller objects if they are transformed into jsons.

## CSV
Or "comma separated values" can be opened in excel or libreOffice or even google docs spreadsheet (my favorite tool), so it can be directly accessed by the game, without even needing a secondary program to convert it into something else.

A CSV file can represent the data of a table by separating columns of values with commas, and rows with a simple line break.

    year,brand,car model,misc.,price
    1997,Ford,E350,"ac, abs, moon",30100.00
    1999,Chevy,"Venture", "Extended Edition",49000.00
    1996,Jeep,Grand Cherokee,,MUST SELL!

represents this:

| year | brand | Car model        | misc.              | price       |
|------|-------|------------------|--------------------|-------------|
| 1997 | Ford  | E350             | "ac, abs, moon"    | 30100.00    |
| 1999 | Chevy | Venture          | "Extended Edition" | 49000.00    |
| 1848 | Jeep  | "Grand Cherokee" |                    | "MUST SELL! |

