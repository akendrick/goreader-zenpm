> **BETA WARNING.** Beta software: tested on a Kobo Elipsa 2E and, by desk tests, the Forma. Back up your saved games before updating. It changes how KOReader opens Go books; if a book misbehaves, turn it off in GOReader > Settings > More > Use GOReader for all Go Books and tell me.

Beta release. Copy the `goreader.koplugin` folder from the zip into `koreader/plugins/` and restart KOReader.

A bug fix on 0.2.7-beta.

**Dragon Go Server**

* **Fixed: DGS came back over other pages.** After opening DGS, going on to Go books or another page could bring the DGS page back a few seconds later, more than once, and leaving did not seem to work. Leaving DGS now cancels whatever it was still doing.
* Back, Home and the menu work while your games are being checked (the games are checked one at a time).
* When the network drops, the other games are shown from the saved copies instead of each download failing in turn.

Tested with desk tests, and the DGS fix on a Kobo Elipsa 2E.

License: AGPL-3.0.
