One of the fast panels at GDC helped me decide on it. It is good practice to make the game "modular enough" so that a few things can easely be changed and fixed later on the game. Things that are important like player messages, texts, dialogs, settings, all those should be accessible in the same place, so in case you have to redo something of the story, change someone's name or simply fix a typo you can do it in practically 0 time.

The dialogs, the tracery rules, tags, game labels, itens, are all in a CSV file that can be easely changed manually by people that want to help with translation and localization of the game, or maybe suggest changes to the dialogs, it is easy to access, easy to change, just an ID has to be changed ingame, makes for smaller objects if they are transformed into jsons.

## CSV
Or "comma separated values" can be opened in excel or libreOffice or even google docs spreadsheet (my favorite tool), so it can be directly accessed by the game, without even needing a secondary program to convert it into something else.

A CSV file can represent the data of a table by separating columns of values with commas, and rows with a simple line break.

    id,annotation,pt-br,en-us
    0,GameTitle,Antigos Horrores,Old Horrors
    1,DeveloperContact,@Developerscoppio,@Developerscoppio
    2,TestMessage,"Teste, isso e um","Test, this is one"

represents this:

| id | annotation       | pt-br             | en-us             |
|----|------------------|-------------------|-------------------|
| 0  | GameTitle        | Antigos Horrores  | Old Horrors       |
| 1  | DeveloperContact | @Developerscoppio | @Developerscoppio |
| 2  | TestMessage      | Teste, isso e um  | Test, this is one |

## Lemma and the Excel file

Etodd (https://github.com/etodd/Lemma) has a bunch of scripts that read xlsx or xls, which could prove to be a good substitute in place of csv since it is easier for the common user to access it and modify it.