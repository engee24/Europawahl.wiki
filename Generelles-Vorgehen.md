# 1. Datensammeln

Als erstes haben wir versucht Daten zu sammeln, die möglichst alle sozio-ökonomische und demographische Faktoren auf Gemeindeebene abdecken. Nähere Informationen zu den Datensätzen sind unter dem Link Datensätze zu finden. Dort werden auch die Themen und abgehandelten Inhalte der verschiedenen Datensätze genauer beschrieben.

# 2. Daten in einen Datensatz zusammenfügen

Da alle Daten in getrennten Datensätzen zur Verfügung stehen, müssen diese erst zusammengefügt werden. Das Zusammenfügen der Daten wurde anhand des Regionalschlüssels (RS) durchgeführt. Der RS weist jeder Gemeinde, aber auch höher liegenden Verwaltungsebenen einen einzigartigen Schlüssel zu. Dieser war allerdings nicht für alle Datensätze einheitlich gestaltet. Für den menschlichen Betrachter war der Schlüssel leicht zu lesen, für das maschinelle einlesen war er nicht geeignet. Er musste dementsprechend einzeln mithilfe von custom functions angepasst werden. Hauptproblem hierbei stellten zwei Tatsachen dar:
1. ...
2. ...
3. ...

[Hier bitte die Umwandlung nochmal genauer formulieren]

# 3. Bereinigen der Daten

Nach dem Zusammenfügen der Daten müssen diese nun bereinigt werden. Aufgrund der niedrigen Verwaltungsebene und der Unterschiede, die durch den Föderalismus bedingt sind, ist die Qualität der Daten teilweise eher schlecht.

Zuerst wurden allerdings Probleme, die sich beim Einlesen und Zusammenfügen der Daten ergeben haben, gelöst.

* Doppelgänger, die durch den Mergebefehl entstanden sind, müssen entfernt werden
* NAs, die durch das Einlesen der Daten und das anschliessende Umwandeln von character-Variablen in numeric-Variablen entstanden sind, müssen sinnvoll durch 0 ersetzt werden. Hier ist aber besonders zu unterscheiden zwischen Einträgen, für die tatsächlich kein Wert erhoben wurde und diesen, die eigentlich 0 sein sollen. (sh. Kommentierung im Code)

Nach diesen Schritten geht es darum, Messfehler in den Daten zu finden. Hiervon gibt es einige, die anhand von Tests in den Daten dargestellt werden können. (sh. Kommentierung im Code) 

[wie mit Messfehlern umgegangen wird, hier einfügen]

# 4. Analyse

Der erste Schritt, um die Analyse durchführen zu können ist, absolute Zahlen in Prozentzahlen umzuwandeln. Hierfür wurden custom functions erstellt

[Isabella, bitte mehr hier dazu schreiben]