# Quellen der Datensätze

Die meisten Datensätze wurden vom 
[Gemeinsamen Statistikportal der statistischen Ämter der Länder] (https://www.statistikportal.de)
 heruntergeladen. Datensätze können dort mit Anmeldung personalisiert heruntergeladen werden.

Datensätze, die als Basis der Analyse verwendet wurden:

* gemeinde:
    * Allgemein: gemeinde.csv enthält allgemeine Kennzahlen über die Gemeinden Deutschlands. Da auch höhere Verwaltungsebenen enthalten sind, werden diese im Laufe der Bearbeitung der Daten gelöscht. Kreisfreie Städte bleiben, da sie die niedrigste Verwaltungsebene darstellen, mit der Großstädte repräsentiert werden können.
    * Variablen:
        * Land, RB, RS:Kreis, VB, Gem: Diese vier Variablen stellen die Bestandteile des Regionalschlüssels dar. Sie wurden kombiniert und in einen einheitlichen Schlüssel umgewandelt, anhand dessen die Daten gemerged werden konnten.
        * name: Name der Gemeinde/Stadt.
        * flaeche: Die Fläche der Gemeinde in km^2
        * insgesamt, maennlich, weiblich: Die gesamte, männliche und weibliche Bevölkerung der Gemeinde/Stadt
        * Laengengrad, Breitengrad: Längen- und Breitengrad der Gemeinde
        * bevoelkerungsdichte: Ordinale Variable, die gesamte Bevölkerung in Relation zur Fläche stellt. 
* ...
* ...
* ...