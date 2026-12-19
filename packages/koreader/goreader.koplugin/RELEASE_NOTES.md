> **BETA WARNING.** Beta software: tested on a Kobo Elipsa 2E and, by desk tests, the Forma. Back up your saved games before updating. It changes how KOReader opens Go books; if a book misbehaves, turn it off in GOReader > Settings > Open Go books here and tell me.

Beta release. Copy the `goreader.koplugin` folder from the zip into `koreader/plugins/` and restart KOReader.

New since 0.2.5-beta. Most of this is for the Kobo Elipsa 2E; the Forma's screens are as they were.

**Go books**

* **Go books open in GOReader from anywhere:** the file browser, ZenOS and the history. An interactive Go book is prepared the first time (a copy is written; your original is never changed) and opens with its live diagrams. Other books, and anything opened with "Open with", open as before. Settings > Open Go books here turns this off.
* **No Go books folder to fill:** GOReader no longer creates `GOReader/Go books`. Open a book from anywhere and it is found and prepared; prepared copies stay in a hidden folder. A book already in that folder is still found.

**Play it out**

* A game opens as the plain position. Lines you have tried wait behind a thought-bubble button in the bottom row, with the number of lines on it. You no longer need to tap a move first.
* In Try moves, branches you have not stepped into are shown as a letter, not a grey stone.
* A move you have tapped but not confirmed now shows the stones it would capture already off the board (Dragon Go Server and OGS).
* Captures, suicide and ko are checked in Try moves, Play against the computer and Play against a person.

Tested with desk tests and, on a device, only on a Kobo Elipsa 2E.

License: AGPL-3.0.
