# Kodierrichtlinie
>Version 1.0
## Regeln zur Benennung und Bezeichnern
1. Als Sprache ist bevorzugt Deutsch zu verwenden. Falls englisch besser geeignet oder aussagekräftiger ist, dann auch englisch (z.B. get- und set- Funktionen). Bei allen Bezeichnern und Texten (insbesondere in Strings und Kommentaren) muss auf eine ordentliche Rechtschreibung und Grammatik geachtet werden. Nutzt dazu ggf. Plugins oder andere Hilfsmittel.
2. Allgemeines zu Bezeichnern:
	- Für alle diese Bezeichner gilt ein Zeichenlimit von 30 Zeichen für die Benennung
	- Mehrere Wörter innerhalb eines Bezeichners sind mit Unterstrichen zu trennen
	- Bezeichner sind stets mit Kleinbuchstaben zu schreiben (z.B. Variablenname: v_my_variable)
	- Bezeichner müssen möglichst aussagekräftig gewählt werden
3. Spezifisches zu den jeweiligen Bezeichnern:
	- **Packages**-Bezeichner müssen immer passend zu den vorhandenen Funktionen gewählt werden (z.B. bestellungen) zusätzlich muss das Projektkürzel als Präfix (z.B. pa_ = Projektarbeit) und als Suffix _pkg verwendet werden
	- **Variablen**-Bezeichner müssen mit dem Präfix v_ beginnen
	- **Parameter**-Bezeichner müssen mit dem Präfix p_ beginnen
	- **Subquery**-Bezeichner, egal ob als With-Statement oder innerhalb einer Query müssen den Präfix local_ haben und es ist immer das Schlüsselwort "as" zu verwenden

## Festgelegte Regeln zum Code
5. In SQL-Skripten müssen die relevanten Spalten jeweils in einer eigenen Zeile, beginnend mit dem Komma, stehen. Bei einer einzigen Spalte darf darauf verzichtet werden.
7. Bei Insert-Statements sind stets die Spalten in die eingefügt wird explizit anzugeben.
	*Beispiel:*
	``` sql
	insert into schema.tabelle(
	    spalte1 -- Diese Angaben der Spalten ist Pflicht!
	    ,spalte2
	    ,spalte3
	    ,[...]
	)values(
	    wert1
	    ,wert2
	    ,wert3
	    ,[...]
	);
	```
8. Definition von Funktionen nie außerhalb eines Packages, sondern immer einem passenden Package zugeordnet.
11. Einrückung
	- Es muss stets eine Einrückung per Tab erfolgen, nicht durch Leerzeichen.
	- Jeder Block (begin-end, select-from, if-elsif-else, usw.) muss eine Ebene weiter eingerückt werden. Dies verbessert die Lesbarkeit des Codes enorm und macht die Blöcke im Editor "klappbar". (siehe nächstes Beispiel)
	- Kommentarzeilen am Anfang und Ende von bestimmten Codebereichen können genutzt werden, um diesen im Editor "klappbar" zu machen.
		*Beispiel:*
		``` sql
		-- best_has_aenderung ("klappbar")      -- Ebene 1
		    function best_has_aenderung(        -- Ebene 2
		        p_bestell_id_ref number         -- Ebene 3
		    ) return number                     -- Ebene 2
		    is                                  -- Ebene 2
		        v_return_value number := 0      -- Ebene 3
		    begin                               -- Ebene 2
		        select                          -- Ebene 3
		            case                        -- Ebene 4
		                [...]                   -- Ebene 5
		    end;                                -- Ebene 2
		-- best_wurde_angesehen ("klappbar")    -- Ebene 1
		```
13. Unnötige Leerzeilen (Faustregel: normalerweise nur eine Leerzeile) und doppelte Leerzeichen müssen vermieden werden.
## Regeln zu Kommentaren
1. Allgemeine Kommentare
	- Jede Prozedur und Funktion erhält einen Kommentarblock zur Beschreibung, dieser nennt sich DOC-String. (siehe nächstes Beispiel)
	- Im Code fest hinterlegte Zahlen (Magic Numbers) müssen kommentiert werden.
	- Komplexe Logiken müssen kommentiert werden, damit sich der Sinn auch noch nach längerer Zeit schnell erschließen lässt.
	- Verzweigungsabfragen sollen (wo nötig) kommentiert werden, um schnell die richtige Verzweigung zu finden.
2. Arbeiten mit Todo-Tree-Kommentaren, um einfacher Überblick zu bekommen und zu behalten:
	- "TODO:" Markiert wo der Code noch überarbeitet bzw. ergänzt werden muss.
	- "INFO:" - Markiert Codebeispiele, die zum Abschauen von Techniken/Aufrufen/Logik dienen sollen und wichtige Hinweise.
	- "CONFIG:" - Markiert Stellen und Parameter, welche dort geändert werden können und damit die Arbeitsweise der Funktion umkonfigurieren.
	- "DOC:" - Markiert die DOC-Strings, welche eine Beschreibung, Meta-Daten und Parametern der Prozedur/Funktion enthalten. (siehe nächstes Beispiel)
3. DOC-Strings: Prozeduren und Funktionen sind immer mit DOC-Strings zu versehen!
	- Die DOC-Strings dürfen nicht selbst erstellt werden, sondern müssen über das bereitstehende Plugin und das entsprechende Template "__docstring" eingefügt werden. Auch kopieren anderer DOC-Strings ist deshalb nicht erlaubt, um sicherzustellen, dass stets das Ganze und aktuelle Template verwendet wird.
	- Hinweise zum DOC-String Template:
		- Description der Prozedur/Funktion: Was macht die Prozedur/Funktion, wann ist sie aufzurufen und was muss man bei der Verwendung beachten
		- Zeitstempel der Erstellung und aller Änderungen sind stets vom aktuellen Autor zu befüllen
		- Die zugehörige Action muss beschreiben, was geändert wurde
		- Parameter-Beschreibung: Was kann bzw. muss übergeben und dabei eingehalten werden. Für was wird der Parameter im Kontext der Funktionslogik verwendet
		- Angabe aller verwendeter Settings und deren Zweck
		- Angabe aller Exception und deren Fehlerbehandlung
		- Sollte ein Abschnitt nicht relevant sein, dann darf dieser nicht gelöscht werden. Stattdessen muss angegeben werden, dass es zu diesem Abschnitt nichts gibt. So ist es einfacher zu erkennen, dass nichts vergessen wurde.

* * *