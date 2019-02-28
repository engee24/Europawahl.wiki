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
* **wahldaten2**:
    * Allgemein: wahldaten2.csv beinhaltet alle wichtigen Zahlen zur Europawahl 2014, aufgeschlüsselt nach den  Verwaltungsebenen, also nach Kreisfreien Städten und Gemeinden.
    * Variablen:
        * Schluessel: RS, noch unangepasst
        * Name: Namen der Gemeinden und Städte
        * Wahlberechtigte..Anzahl.: Anzahl der Wahlberechtigten
        * Wahlbeteiligung..Prozent.: Wahlbeteiligung in Prozent
        * Gueltige.Stimmen..Anzahl.: Absolute Zahl der gültigen Stimmen
        * Gueltige.Stimmen..CDU.CSU.: Absolute Anzahl der gültigen Stimmen für CDU/CSU
        * Gueltige.Stimmen..SPD.: Absolute Anzahl der gültigen Stimmen für SPD
        * Gueltige.Stimmen..Gruene.: Absolute Anzahl der gültigen Stimmen für Grüne
        * Gueltige.Stimmen..FDP.: Absolute Anzahl der gültigen Stimmen für FDP
        * Gueltige.Stimmen..Die.Linke.: Absolute Anzahl der gültigen Stimmen für Die Linke
        * Gueltige.Stimmen..AfD.: Absolute Anzahl der gültigen Stimmen für AfD
        * Gueltige.Stimmen..Sonstige.: Absolute Anzahl der gültigen Stimmen für sonstige Parteien
* **wahl.btw**
    * Allgemein: wahl.btw.csv beinhaltet alle wichtigen Zahlen zur Bundestagswahl 2013, aufgeschlüsselt nach den Verwaltungsebenen, also nach Kreisfreien Städten und Gemeinden.
    *Variablen:
        * Schluessel: RS, noch unangepasst
        * Name.y: Namen der Gemeinden und Städte
        * Wahlberechtigte.btw: Anzahl der Wahlberechtigten
        * Wahlbeteiligung.btw: Wahlbeteiligung in Prozent
        * Gueltige.Zweitstimmen.btw: Absolute Zahl der gültigen Stimmen
        * CDU.CSU.btw: Absolute Anzahl der gültigen Stimmen für CDU/CSU
        * SPD.btw: Absolute Anzahl der gültigen Stimmen für SPD
        * GRUENE.btw: Absolute Anzahl der gültigen Stimmen für Grüne
        * FDP.btw: Absolute Anzahl der gültigen Stimmen für FDP
        * LINKE.btw: Absolute Anzahl der gültigen Stimmen für Die Linke
        * AfD.btw: Absolute Anzahl der gültigen Stimmen für AfD
        * Sonstige.Parteien.btw: Absolute Anzahl der gültigen Stimmen für sonstige Parteien
* **alter**
    * Allgemein: alter.csv beinhaltet die Zahlen der Einwohner in Altersgruppen unterteilt, aufgeschlüsselt nach allen Verwaltungsebenen, also Bundesländer, Regierungsbezirke, Landkreise, Kreisfreie Städte und Gemeinden.
    * Variablen:
        * _???_: RS, noch nicht angepasst
        * _???_: Namen der jeweiligen Verwaltungsebene
        * Insgesamt. unter 3 Jahre: absolute Zahl der unter 3 Jahre alten Bevölkerung der Einheit
        * Insgesamt. 3 bis unter 6 Jahre: -"- 3 bis unter 6 -"-
        * Insgesamt. 6 bis unter 10 Jahre: -"- 6 bis unter 10 -"-
        * Insgesamt. 10 bis unter 15 Jahre: -"- 10 bis unter 15 -"-
        * Insegsamt. 15 bis unter 18 Jahre: -"- 15 bis unter 18 -"-
        * Insgesamt. 18 bis unter 20 Jahre: -"- 18 bis unter 20 -"-
        * Insgesamt.20 bis unter 25 Jahre: -"- 20 bis unter 25 -"-
        * Insgesamt. 25 bis unter 30 Jahre: -"- 25 bis unter 30 -"-
        * Insgesamt. 30 bis unter 35 Jahre: -"- 30 bis unter 35 -"-
        * Insgesamt.35 bis unter 40 Jahre: -"- 35 bis unter 40 -"-
        * Insgesamt. 40 bis unter 45 Jahre: -"- 40 bis unter 45 -"-
        * Insgesamt. 45 bis unter 50 Jahre: -"- 45 bis unter 50 -"-
        * Insgesamt. 50 bis unter 55 Jahre: -"- 50 bis unter 55 -"-
        * Insgesamt. 55 bis unter 60 Jahre: -"- 55 bis unter 60 -"-
        * Insgesamt. 60 bis unter 65 Jahre: -"- 60 bis unter 65 -"-
        * Insgesamt. 65 bis unter 75 Jahre: -"- 65 bis unter 75 -"-
        * Insgesamt. 75 Jahre und mehr: -"- 75 Jahre und mehr -"-
        * Insgesamt: Gesamte Bevölkerung der Einheit