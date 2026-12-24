> **BETA WARNING.** Beta software: tested on a Kobo Elipsa 2E and, by desk tests, the Forma. Back up your saved games before updating. It changes how KOReader opens Go books; if a book misbehaves, turn it off in GOReader > Settings > More > Use GOReader for all Go Books and tell me.

Beta release. Copy the `goreader.koplugin` folder from the zip into `koreader/plugins/` and restart KOReader.

**Dragon Go Server**

* Messages: a bar above your games when there is something new; read, reply, accept or decline, mark as read and delete. Board diagrams in messages are drawn.
* Its own corner menu (Kobo Elipsa 2E): Mail, Past games (view, or save to KIFU) and Add game.

**OGS** (Kobo Elipsa 2E)

* The OGS tile opens your running games as boards, with Find a game, Watch, Chat, Past games and Sign in or out in the corner menu.

**Elsewhere**

* A Wi-Fi switch at the top of the Dragon Go Server and OGS pages (Kobo Elipsa 2E). Home on those pages leaves for KOReader's main page.
* Connection test now reports on the network and keeps the report in `.goreader/network-report.txt`.
* The Go book corner is GOReader's menu icon.
* Saved games review on the Elipsa: the board uses the full width.
* Forma: the Elipsa's design can be chosen with `"device.layout": "large"` in `.goreader/settings.json`.

**Not yet confirmed**

* Tested with desk tests. The message actions, past games, the OGS page and the network report have not been confirmed against the live servers or a live network.
* On our Elipsa 2E, name lookups sometimes fail after Wi-Fi comes up; restarting KOReader has helped. If it happens to you, run Settings > More > Connection test.

License: AGPL-3.0.
