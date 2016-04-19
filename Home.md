# Unit testen mit JUnit!

Mit den folgenden Schritten erkläre ich Ihnen wie Sie ganz einfach und schnell mit Eclipse einen JUnit Test schreiben und ausführen können.

## 1. Einrichten

Als erstes müssen Sie in ihr bestehendes Java-Projekt eine `junit.jar` in den Java Build Path einfügen. Für dieses Tutorial benutzen wir die Version 3.8 (download [hier](http://sourceforge.net/projects/junit/)).

## 2. Test-Klasse erstellen

Bevor Programmcode geschrieben wird, muss erst einmal Test geschrieben werden. Hier beispielhaft `TestEuro`:

![](https://raw.githubusercontent.com/Ratnar/Testing-with-JUnit/master/Bilder/eurotestklasse.PNG)

Für eine Test-Klasse muss `junit.framework.*` importiert werden, auch muss die Klasse von `Testcase` erben. Durch `public void test...` werden Test-Funktionen implementiert. In diesen Funktionen können nun mit Hilfe von `assert...` Test-Funktionen definiert werden.

Wenn Sie eine JUnit-Version einbinden welche höher als 3 ist müssen Test anderes implementiert werden. Ab diesen Versionen muss vor jede Test-Funktion eine `@Test` Annotation und Test-Funktionen der `Assert` Klasse müssen wie folgt aufgerufen werden: `Assert.assert...`.

![](https://raw.githubusercontent.com/Ratnar/Testing-with-JUnit/master/Bilder/junit_with_%40test.PNG)

Eine vollständige Auflistung aller `assert` Befehle finden Sie [hier](http://junit.sourceforge.net/javadoc/org/junit/Assert.html).

## 3. Programmcode schreiben

Nach dem Schreiben des Test folgt das implementieren des eigentlichen Programmcodes. Hier beispielhaft `Euro`

![](https://raw.githubusercontent.com/Ratnar/Testing-with-JUnit/master/Bilder/euro_class.PNG)

Wenn ein Objekt der Klasse `Euro` erzeugt wird, muss immer noch ein Betrag übergeben werden. Dieser lässt sich zwar nicht mehr ändern, jedoch kann er mit einer Funktion abgefragt werden.

## 4. Test ausführen

Nach dem Ausführen des Tests gibt es zwei Mögliche Ergebnisse.

1. Test ist ohne Probleme durchgelaufen
![](https://raw.githubusercontent.com/Ratnar/Testing-with-JUnit/master/Bilder/junit_success.PNG)
In diesem Fall ist nichts zu tun

2. Test ist fehlgeschlagen
![](https://raw.githubusercontent.com/Ratnar/Testing-with-JUnit/master/Bilder/junit_failure.PNG)
Wenn der Test fehlschlägt kann dies zwei Gründe haben:
* Falsches Ergebnis: Das erwartete Ergebnis stimmt nicht mit dem tatsächlichen Ergebnis überein
* Fehler: Der Test konnte aufgrund eines Fehler nicht ausgeführt werden

Wenn der Test fehlschlägt, muss der Programmcode solange angepasst werden bis die Test ohne Probleme durchlaufen!

## 5. Erweiterte Möglichkeiten

Es lassen sich Funktionen definieren welche vor und nach jedem Test ausgeführt werden können, in dem die Funktionen `setUp()` oder `tearDown()` überschrieben werden.

Ab der JUnit-Version 4 gibt es für JUnit mehr Möglichkeiten alles rund um den Test zu steuern. Zu der Möglichkeit vor und nach einem Test, Funktionen auszuführen, kann nun auch vor und nach dem ausführen einer Test-Klasse eine Funktion ausgeführt werden. Alle Features dazu sehen Sie im Bild darunter:

![](https://raw.githubusercontent.com/Ratnar/Testing-with-JUnit/master/Bilder/junit_3_vs_4.PNG)
