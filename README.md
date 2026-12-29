## Hi everyone,
I have been diving deep into SQLite3 databases lately. During my research, I frequently read that SQLite3 is slower than traditional database systems (like MySQL or PostgreSQL) and should generally only be used for small projects with few users and minimal data.

However, my experience has been completely different. In my tests, I found that SQLite3 – when configured correctly – can actually be up to 10 times faster than MySQL. It handles large amounts of data beautifully and can easily manage multiple concurrent users and requests.

In my opinion, the greatest challenge is exercising self-restraint and not treating SQLite3 exactly like MySQL.

We often catch ourselves writing highly complex SQL queries with countless joins and sub-queries. I have come to view these deeply nested queries critically and no longer consider them a best practice for clean, performant programming. Since shifting away from that approach, I see SQLite3 from a whole new perspective.

To put this philosophy into practice, I developed a PHP class that allows you to interact with the database completely without writing manual SQL queries. It is extremely simple to use and, above all, fast. SQLite3 also brings unique advantages over other SQL databases—for instance, you can easily maintain multiple database files separated by topic within a single project.

## Beschreibung
Die Klasse Cdata wurde entwickelt, um den Umgang mit Daten und deren Speicherung unabhängig von der Datenbank zu ermöglichen. Sie sorgt dafür, dass der Code klar von der Datenbank abgegrenzt ist und vermeidet die Notwendigkeit, datenbankspezifische Befehle im Code zu verwenden.

## Datenbankversion

```php
$version = $CData->get_database_version();
$CData->set_database_version(2);
```

Die Methoden lesen und setzen SQLite `PRAGMA user_version` der jeweiligen
Datenbank. Eine neue Datenbank hat den Wert `0`; CData aendert den Wert nicht
automatisch. Erlaubt sind vorzeichenbehaftete 32-Bit-Ganzzahlen. Ausserhalb
dieses Bereichs wird eine `OutOfRangeException` ausgeloest, bei SQLite-Lese-
oder Schreibfehlern eine `RuntimeException`. Ein bereits anderweitig genutzter
`user_version`-Wert wird beim Setzen ueberschrieben.

## Backup

`$CData->backup()` gibt nach erfolgreicher Erstellung des ZIP-Archivs dessen
absoluten Pfad zurueck. Optional kann ein vollstaendiger ZIP-Zielpfad
uebergeben werden: `$CData->backup('/sicherung/mein-backup.zip')`. Ohne
Parameter gelten weiterhin Zielverzeichnis und Dateiname nach bisherigem
Schema. Mit `$CData->backup('/sicherung/mein-backup.zip', true)` wird
die Datenbankkopie vor dem Verpacken mit SQLite `PRAGMA integrity_check`
geprueft. Fuer das Standardziel wird `backup(null, true)` verwendet. Die
Pruefung ist standardmaessig ausgeschaltet und kann bei grossen
Datenbanken Zeit benoetigen. Sie prueft keine fachliche Kompatibilitaet.
Fehler bei Verzeichnis, SQLite-Backup, Optimierung, Integritaetspruefung,
ZIP-Erstellung oder Pfadermittlung loesen eine `RuntimeException` aus.
Bei Fehlern werden nur die beim aktuellen Versuch neu angelegten Dateien
entfernt. Existiert ein benoetigter Dateiname bereits, wird das Backup mit
einer Exception abgebrochen, ohne vorhandene Dateien zu ueberschreiben.
Wenn die Bereinigung fehlschlaegt, nennt die Exception die betroffenen Pfade.

## Wiederherstellung

`$CData->restore($sqliteDatei)` uebernimmt die CData-Datensaetze aus einer
entpackten SQLite-Sicherung in die bestehende Datenbank. Die Quelle muss eine
andere Datei sein; ZIP-Dateien werden nicht direkt entpackt. Die Funktion
prueft die SQLite-Integritaet, ersetzt `wp_data` und `wp_data_att` innerhalb
einer Transaktion, baut `wp_data_cache` neu auf und uebernimmt `user_version`.
Andere Tabellen und die SQLite-Tabellenstruktur der Zieldatenbank bleiben
unveraendert. Fehler vor dem Abschluss der Transaktion loesen eine Exception
aus und fuehren zum Rollback; ein fehlgeschlagenes Rollback wird gemeldet.

Fuer die Zieldatenbank setzt `restore()` `locking_mode=EXCLUSIVE` und
erwirbt vor den Datenaenderungen eine exklusive Transaktion. Ist der
Sperrmodus oder die Sperre nicht erhaeltlich, wird eine Exception gemeldet
und die Wiederherstellung nicht begonnen. SQLite verwendet dabei den fuer
die Verbindung eingestellten `busy_timeout` (standardmaessig 5000 ms).
Optional setzt beispielsweise `$CData->restore($sqliteDatei, 30000)` den
Timeout fuer diesen Aufruf auf 30000 ms. Der Wert wird auf hoechstens
60000 ms begrenzt; `0` bedeutet kein Warten, negative Werte loesen eine
`InvalidArgumentException` aus. Nach dem Aufruf wird der vorherige
Verbindungswert auch bei Fehlern wiederhergestellt; Fehler dabei werden
gemeldet. Der Timeout gilt fuer die CData-Datenbankverbindung, nicht fuer
die separate Cache-Verbindung. SQLite wartet nur, soweit der jeweilige
Sperrkonflikt es erlaubt; der Timeout ist keine Gesamtzeitbegrenzung des
Restore-Aufrufs. Es werden keine zusaetzlichen Wiederholungen ausgefuehrt.
Die Sperre bleibt bis nach der Cachebereinigung bestehen. War zuvor der
normale Sperrmodus eingestellt, stellt die Methode diesen auch bei Fehlern
wieder her und gibt die Sperre frei; eine fehlgeschlagene Freigabe wird
gemeldet. Ein zuvor eingestellter exklusiver Modus bleibt erhalten.

Nach dem Commit wird der separate CData-L2-Cache mit `CCache::flush()`
geleert. Schlaegt das fehl, wird eine Exception gemeldet, die ausdruecklich
auf die bereits wiederhergestellte Datenbank hinweist. Ein solcher Fehler
setzt die Datenbank nicht zurueck; vor weiteren Zugriffen muss der Cache
zuverlaessig bereinigt werden.

Der Aufrufer muss vor dem Aufruf das Archiv und die fachliche Kompatibilitaet
pruefen sowie bis nach der Cachebereinigung gleichzeitige Zugriffe und
Schreibvorgaenge ausschliessen. Die SQLite-Sperre der Zieldatenbank erfasst
den separaten Cache nicht und verhindert keine laufenden Requests, die nach
der Freigabe mit alten Daten weiterschreiben. Die Methode fuehrt keine Migrationen aus,
prueft keine Modulversionen und erstellt keine vorherige Sicherung. Ein
SQLite-Integritaetstest beweist keine fachliche Kompatibilitaet.

## Pattern Beispiel: 
```
$D['PATTERN']['PLATFORM']['D']['MANUFACTURER'] = [
	'Active'		=> ['Type' => 'checkbox'],
	'ParentId'		=> ['Type' => 'id', 'ForeignKey' => 1], 
	];
```
**ForeignKey:** Beim Pattern kann = 1 übergeben werden. Dadurch kann man ein Feld als Fremdschlüssel kennzeichnen. Bei der Ausgabe wird PARENT->CHILD ausgabe generiert, so dass auch nach Fremdschlüssel selekitert wird.

### Mögliche Attribute:
 - Type : id, string, number, checkbox, bool
 - Min : (optional) bei string, gibt mindest Buchstaben an. bei numbers, bestimmt mindest Wert, bereich z.B: -100 oder -100.0000 dann ergibt ein float mit 4 nachkommastellen. ist Min Angegeben, so wird draus ein Pflichtfeld.
 - Max : (optional) bei string, gibt maximal Buchstaben an. bei numbers, bestimmt maximal Wert, bereich z.B: 1000 oder 100.0000 dann ergibt ein float mit 4 nachkommastellen.

`checkbox` und `bool` sind gleichwertig: `1`, `'1'` und `true` werden als `1`,
alle anderen skalaren Werte als `0` gespeichert. Ausgenommen sind die bestehenden
Löschwerte `null`, `''` und `'__DELETE__'` für Attribute sowie `Active = -2`
für ganze Datensätze. Bei der Abfrage werden die gespeicherten Werte wie
andere numerische Werte als Zeichenketten zurückgegeben. Weitere Typ- und
Grenzwertprüfungen sind noch nicht umgesetzt.

# SET 

Um Daten in die Datenbank zu schreiben, muss die gleiche Array-Struktur verwendet werden. Mit der Set-Funktion können Daten erstellt, aktualisiert oder entfernt werden. Ob Daten neu angelegt oder aktualisiert werden, wird anhand der ID entschieden. Für die Aktualisierung ist es nicht notwendig, den gesamten Array-Baum zu übergeben; es genügt, lediglich die Änderungen zu übermitteln. Zum Löschen eines Datensatzes muss der Wert von "Active" auf -2 gesetzt werden. Dadurch wird der Datensatz zusammen mit seiner Unterstruktur aus der Datenbank entfernt.

Beispiel:
```
$d['WAREHOUSE']['D']['W1'] = [
	'Active'	=> 1, //['Value' => -2 ],
	'Title'		=> 'Warehouse10', //['Value' => 'Warehouse1'],
];

$d['WAREHOUSE']['D']['W1']['STORAGE']['D']['W1S1'] = [
	'Active'	=> 0,
	'Title' => 'StorageA', //Wird '' oder NULL übergeben, so wird das Attribut gelöscht. Nur nicht bei Type=ForeignKey Da werden auch leere Felder übergeben und nur bei NULL gelöscht
];

$d['WAREHOUSE']['D']['W1']['STORAGE']['D']['W1S2'] = [
	'Active'	=> 0,
	'Title' => 'StorageB',
];
$CData->set_object($d);
```


# GET 

Um die gewünschten Daten auszugeben, muss zunächst ein Filter übergeben werden. Dieser ist in einer Struktur ähnlich wie ein Pattern angelegt. Darüber hinaus können zusätzliche Filter zur Datenauswahl übermittelt werden, was im Folgenden erläutert wird.

Beispiel:	
```
$f['WAREHOUSE'] = []; // gib nur WAREHOUSE konnen aus
$f['WAREHOUSE']['STORAGE']['ARTICLE_STOCK'] = []; // Gib bis Ebene 3 die drei Knoten aus.
$CData->get_object($d,$f);
```
- Gibt Bedinungslos alle Daten aus.

### WHERE:

Ein Filter kann sowohl mit AND- als auch mit OR-Anweisungen erstellt werden. Im folgenden Beispiel werden verschiedene Möglichkeiten aufgezeigt, wie ein solcher Filter gestaltet werden kann. Zudem besteht die Möglichkeit, die Oberstruktur (auch als "Vater" bezeichnet) durch die Unterstruktur (oder "Kinder") mithilfe eines Filters zu bestimmen, um festzulegen, ob diese in den Ausgaben enthalten sein sollen.

Beispiel:
```
$f['WAREHOUSE']['W'][0]['ID'] = 'W1'; // Filtere Nach WAREHUSE ID W1
$f['WAREHOUSE']['STORAGE']['W'][0]['Active'] = [1]; // Gib nur Active STORAGE aller Warehouse aus
$f['STORAGE']['W'][0]['Title']['>'] = 'R002'; // Gib alle ab R002 aus. Möglich: [NOTIN|LIKE-%|LIKE%-|LIKE%%|>|>=|<=|<]
$f['STORAGE']['W'][0]['Title'] = ['R001','R002']; // Gib mit Tittle R001,T002 Datensätze aus
$f['WAREHOUSE']['STORAGE']['ARTICLE_STOCK']['A']['Stock'] = ['SUM','COUNT','AVG','MIN','MAX']; #Aggregate COUNT,SUM,AVG,MIN,MAX Ermittelt für das Feld Stock. Ist nur für nummerische Werte möglich
$f['PLATFORM']['SUPPLIER']['W'][0]['ARTICLE']['W'][0]['ID'] = ['A1']; #Kann Filter einer höeren Ebene auf die untere Ebene Anwenden. Z.B: wenn ein Supplier gesucht ist, dieser nur Artiekl von ID A1 beinhalte.
$f['PLATFORM']['SUPPLIER']['W'][0]['ARTICLE']['W'][0]['ATTRIBUTE']['W'][0]['ID'] = ['ATT1','ATT2']; #Gib alle Supplier diese Artikel mit Attribut-ID ATT1 oder ATT2 beinhalten.

$f['ARTICLE']['W'][0]['ATTRIBUTE']['W'][0]['ID'] = 'Title'; #Berücksichtige nur Attribute mit der ID "Title"
$f['ARTICLE']['W'][0]['ATTRIBUTE']['W'][0]['LANGUAGE']['W'][0]['Value']['LIKE%%'] = 'L'; #Gib alle "Artikel" an diese ein Attribute Title haben und den Buchstaben "L" in irgend einer Sprache.
$CData->get_object($d,$f);
```
- OR: [W][0] | [W][1] | ...  Anweisungen
- AND: [W][0] | [W][0] | ... Anweisungen
- Vergleichsoperatoren: ['W'][0]['Title']['>'] Mäglich: NOTIN|LIKE-%|LIKE%-|LIKE%%|>|>=|<=|<


### Limit:

Die Daten können pro Zweig limitiert werden, indem START und STEP festgelegt werden.

Beispiel:
```
$f['STORAGE']['L']['START'] = 1;
$f['STORAGE']['L']['STEP'] = 2;
$CData->get_object($d,$f);
```
- START: (erforderlich) Begine ab 1. Gilt für Storage, kann auch für unteren Knoten angegeben werden
- STEP: (optional) maximal 2 Datensätze ausgeben. Gilt für Storage, kann auch für unteren Knoten angegeben werden

### Sortieren:

Die Sortierung kann für jeden Zweig individuell festgelegt werden.

Beispiel:
```
$f['WHAREGOUSE]['O'][0]['Stock'] = 'DESC';
$CData->get_object($d,$f);
```
Mit `ASC NULLS LAST` oder `DESC NULLS LAST` stehen fehlende Werte zuletzt;
`0` bleibt ein gesetzter Zahlenwert. Diese Option benoetigt SQLite ab 3.30.0.
Ohne den Zusatz bleibt die bisherige SQLite-Sortierung erhalten.
Sortieren Speziall Befehle: ID, UTIMESTAMP, ITIMESTAMP