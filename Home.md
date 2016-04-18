# Unit testen mit JUnit!

Mit den folgenden Schritten erkläre ich Ihnen wie Sie ganz einfach und schnell mit Eclipse einen JUnit Test schreiben und ausführen können.

## 1. Einrichten

Als erstes müssen Sie in ihr bestehendes Java-Projekt eine `junit.jar` in den Java Build Path einfügen. Für dieses Tutorial benutzen wir die Version 3.8 (download [hier](http://sourceforge.net/projects/junit/)).

## 2. Test-Klasse erstellen

Danach muss eine Test-Klasse erstellt werden:

`
import junit.framework.*;

public class EuroTest extends TestCase {

	public EuroTest(String name) {
		super(name);
	}

	public void testAmount() {
		Euro two = new Euro(2.00);
		assertTrue(2.00 == two.getAmount());
	}

	public static void main(String[] args) {
		junit.swingui.TestRunner.run(EuroTest.class);
	}
}
`

Für eine Test-Klasse muss `junit.framework.*` importiert werden, auch muss die Klasse von `Testcase` erben.
