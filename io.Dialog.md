# Klasse io.Dialog

## Beispiel
```java
Dialog dialog = new Dialog();
String titel = "Ein Titel des Fensters";
String inhalt = "Ein durchaus längerer Text, der autom. umgebrochen wird.";
		
// Ja und Nein Buttons zufügen 
Button ja = new JaButton();
Button nein = new NeinButton();
dialog.addButton(ja);
dialog.addButton(nein);
		
dialog.setTitel(titel);
dialog.setInhalt(inhalt);

Button clicked = dialog.run();
```