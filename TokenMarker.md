Das TokenMarker-Script zeigt die aktuellen Einflussstufen und Puffer LeP als Token Marker an.

Um andere Token Marker zu verwenden genügt es in den ersten Zeilen des Skripts den entsprechenden Namen der Marker zu ändern.
Den Namen einzelner Marker kann man ablesen indem in Roll20 mit der Maus über den gewünschten Marker fährt.
Dem Namen muss dann noch ein "status_" vorangestellt werden.

Möchte man eigene Marker verwenden muss man sich nach Einfügen dieses Skripts im Chat über den Befehl _!markernames_ alle Marker auflisten lassen, und sich ID und Namen des gewünschten Markers notieren.
Dieser muss dann in der Form **ID::Name** im Skript eingetragen werden.

Beispielcode für generische Tokens aus Roll20:

`/* Puffer LeP */	var healthBuffer = "status_green";`

`/* Äußerer Schaden */	var externalDamage = "status_arrowed";`

`/* Innerer Schaden */	var internalDamage = "status_drink-me";`

`/* Malusstufen */	var malus = "status_broken-skull";`

`/* Lähmung */		var paralysis = "status_snail";`
