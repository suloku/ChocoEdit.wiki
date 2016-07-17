I used the latest Xebra and Pk201 (download by click the images at the bottom)

pk201: http://drhell.web.fc2.com/pocket/index.html
Xebra: http://drhell.web.fc2.com/ps1/

MemcardRex 1.8 or higher: http://shendosoft.blogspot.com.es/2014/01/memcardrex-18-released.html

Pre-requisites:
* You should move your FF8 savegames to memory card in slot 2 (BU10) and never use slot 1 (BU00) when using chocobo world.
* Have already setup chocobo world and running.

Hot wo associate to another FF8 savegame
1. 1.- Get the chocoworld.mcs file with the new FF8 ID (this is the easy part, just use ChocoEdit to change the ID)
1. 2.- Put your edited chocobo world mcs file into a mcr file with memcard rex
1. 3.- Rename the mcr file to "FROM" (no extension)
1. 4.- In pk201, delete any STAT file that might be present.
1. 5.- Run pk201
1. 6.- File->Misc->Load FROM
1. 7.- Run->Run
1. 8.- File-> Save STAT
1. 9.- Now, get the STAT fileand put it in Xebra's folder
1. 10.- Run the game in xebra
1. 11.- After loading your save, select "Run->Outer card" in xebra
1. This step is important, basically it loads the STAT file to the emulator and it acts as if the pocket station was inserted to the memory card slot 1. This means whatever you had in slot 1 (BU00 file) is "swapped" with the STAT file. Clicking "Run->Outer card" again swaps the STAT file with the BU00 file again. The best is to just have your FF8 save in BU10 and not use slot 1 when dealing with pocket station emulation.

### For infinite item trick:
1. 1.- Bring Boko home, items are received
1. 2.- Send it away, save game.
1. 3.- Exit xebra
1. 4.- Replace STAT file with the one backed up (i.e. the one in the zip I sent you)
1. 5.- Run xebra again
1. 6.- Repeat from step 1.