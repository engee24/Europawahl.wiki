# Quellen der Datensätze

Die Datensätze wurden vom [Gemeinsamen Statistikportal der statistischen Ämter der Länder](https://www.statistikportal.de) heruntergeladen. Datensätze können dort mit Anmeldung personalisiert werden.
Die Datensätze werden hier in der Reihenfolge aufgelistet, wie sie im Code bearbeitet werden. Zu mehr Details über die Manipulation der Daten, sh. Vorgehensweise

Datensätze, die als Basis der Analyse verwendet wurden:

* **gemeinde**:
    * Allgemein: gemeinde.csv enthält allgemeine Kennzahlen über die Gemeinden Deutschlands. Da auch höhere Verwaltungsebenen enthalten sind, werden diese im Laufe der Bearbeitung der Daten gelöscht. Kreisfreie Städte bleiben, da sie die niedrigste Verwaltungsebene darstellen, mit der Großstädte repräsentiert werden können.
    * Variablen:
        * Land, RB, RS:Kreis, VB, Gem: Diese vier Variablen stellen die Bestandteile des Regionalschlüssels dar. Sie wurden kombiniert und in einen einheitlichen Schlüssel umgewandelt, anhand dessen die Daten gemerged werden konnten.
        * name: Name der Gemeinde/Stadt.
        * flaeche: Die Fläche der Gemeinde in km^2
        * insgesamt, maennlich, weiblich: Die gesamte, männliche und weibliche Bevölkerung der Gemeinde/Stadt
        * Laengengrad, Breitengrad: Längen- und Breitengrad der Gemeinde
        * bevoelkerungsdichte: Ordinale Variable, die gesamte Bevölkerung in Relation zur Fläche stellt. 
* **arbeitslosigkeit**:
    * Allgemein: arbeitslosigkeit.csv enthält Zahlen zur Arbeitslosigkeit in den Gemeinden. Auch hier sind höhere Verwaltungsebenen enthalten, die deshalb geläscht werden. Allgemein muss gesagt werden, dass dieser Datensatz mit einigen Ungenauigkeiten und Unsauberkeiten durchsetzt ist. So sind in einem Landkreis beispielsweise viel zu hohe Arbeitslosenzahlen für jede Gemeinde angegeben, die die gesamte Bevölkerung der einzelnen Gemeinden jeweils um ein Vielfaches übersteigt. Zu diesen Besonderheiten der Datensätze, sh. Vorgehensweise.
    * Variablen:
        * schluessel: Regionalschlüssel, der mithilfe einer customfunction zu unserem einheitlichen Schlüssel umgewandelt wird.
        * laender: Namen der Gemeinden und Städte.
        * arbeitlos.gesamt: Die gesamte Zahl der Arbeitslosen.
        * arbeitslos.ausld: Ausländische Arbeitslose
        * arbeitslos.bhdt: ???
        * arbeitslos.15bis20, arbeitslos.15bis25: Variablen, die Jugendarbeitslosigkeit beschreiben. Da beide Variablen sich überschneiden und 15 bis 20 Jährige einen erheblichen Anteil an Nicht-Wahlberechtigten darstellt, wurde die Variable arbeitslos.15bis20 gelöscht.
        * arbeitslos.55bis65: Variable, die Altersabrbeitslosigkeit beschreibt.
        * arbeitslos.langzeit: Anzahl der Langzeitarbeitslosen.
* ...
* ...