> **BETA WARNING.** Beta software: tested on a Kobo Elipsa 2E and, by desk tests, the Forma. Back up your saved games before updating. It changes how KOReader opens Go books; if a book misbehaves, turn it off in GOReader > Settings > Use GOReader for all Go Books and tell me.

Beta release. Copy the `goreader.koplugin` folder from the zip into `koreader/plugins/` and restart KOReader.

New since 0.2.6-beta. Almost all of this is for the Kobo Elipsa 2E; the Forma's screens are as they were (Forma: the setting fix and the Go book changes only).

**Go books**

* **Use GOReader for all Go Books** (Settings; it was "Open Go books here"): the setting now works (it had been missing from the settings list, so the redirect never switched on). Turning it on says that each book is checked once for Go diagrams, and a Go book gets a prepared copy on first open.
* **Go book corner** (Elipsa): a small open book with a Go diagram in a corner of every page of a prepared Go book open in GOReader. A tap opens GOReader's menu over the page. Settings > Go book corner picks the corner (top right to begin with) or turns it off.
* **Exit book:** the menu that the corner opens over a page has a last tile, Exit book: it closes the book and comes back to KOReader's own main page.
* **Board-side moves** (Elipsa): light grey chevrons at the sides of the board of a Go book's replay diagram; a tap steps one move. Settings > Game play > Board-side moves turns them off.
* **Fixed: diagrams with no stones.** In some books (Attacking and Defending Moyos, chapter 2) a diagram that carries marks of its own, such as a triangle, lost all its stones, as did the diagrams after it. They are drawn properly now, and a Go book prepared by an earlier GOReader is prepared again the next time it is opened (from the file browser, ZenOS, the history or the Go books list), when its original is still in the library.
* A progress bar shows while a Go book is being prepared.
* **Full-board diagrams redraw cleanly** on the Elipsa (a better refresh while stepping, with a flash every 10th step; Settings > Game play > Screen refresh).
* The visible `GOReader/Go books` folder is gone; prepared copies stay in a hidden folder.

**KIFU (Saved games, Elipsa)**

* **A new screen** for a saved game, an analysed game and a Dragon Go Server replay: one top bar (players, ranks, stones taken; the player to move in a black box), the board, a panel and one row of buttons.
* **TREE | COMMENT | ANALYSIS** panels. The tree is the Try moves style (numbered stones, pinch to zoom, two fingers to drag). Comment mode has note, label and all-commentary buttons; a tap on the commentary opens the note box, one finger scrolls it, two fingers open all commentary. Analysis shows the lead graph; blunders are marked **X** and mistakes **!** on the board and in the tree; suggested plays are lettered squares, not stones.
* **Play** replays the game from where you are, a move every 1.5 seconds; any tap stops it.
* **Play it out:** a tap on an empty point of the board asks "Log variations and play it out?"; Yes plays that move as the start of a line (also MORE > Play it out). The lines are kept in the game's file.
* Chevrons at the board's sides step one move (Settings > Game play > Board-side moves).
* The tile and titles say **KIFU**, with a close-up of a numbered game as its picture. Running Dragon Go Server games no longer show in KIFU.

**Dragon Go Server (Elipsa)**

* **Works offline:** it opens at once from the kept list ("DGS · offline · N to move") and then offers to connect. The first time ever it explains that the games have to be loaded.
* A **DGS** tag on every Dragon Go Server game kept in KIFU.
* Home and the menu switcher no longer bring back DGS after you have left it.

**Play it out in a game waiting on the opponent:** the thought bubble says "Play out"; the Pass and More buttons sit in the corner with an X to leave.

**Settings (Elipsa):** Game play (Board coordinates, Board-side moves, Keep awake, Quick messages, Screen refresh, Button pause), More (ZenOS widget, Forget sign-ins, Connection test, Use GOReader for all Go Books, Receive games), then Wi-Fi, Optional features and Go book corner. Receive games has left the home header. The menu icon at the top right of every page is a small board; Go Notes has a bowl of stones and the same top bar as the other pages.

Tested with desk tests and, on a device, only on a Kobo Elipsa 2E.

License: AGPL-3.0.
