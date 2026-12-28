# Wappen-Werkstatt

**[Im Browser öffnen](https://physikalis.github.io/wappen-werkstatt/)** · [Open in the browser](https://physikalis.github.io/wappen-werkstatt/) · [Abrir en el navegador](https://physikalis.github.io/wappen-werkstatt/)

## Deutsch

Erzeugt einfarbige Staatswappen aus den Dateien auf Wikimedia Commons und legt die ausgewählten Länder in einer
SVG-Datei ab, je Land eine Ebene. Diese Datei lässt sich in [Cardfold](https://github.com/physikalis/cardfold)
importieren (Einstellungen → Wappen; Windows und Android).

1. Länder anhaken („Alle abwählen“ hilft, nur die nötigen zu wählen).
2. Wappen einsammeln.
3. Als eine SVG speichern und in Cardfold importieren.

Die Oberfläche gibt es in 20 Sprachen. Die Seite läuft vollständig im Browser. Sie lädt die Vorlagen von Wikimedia Commons und Wikidata; dieses Projekt
enthält und verteilt keine Wappen.

Cardfold laden: [Releases](https://github.com/physikalis/cardfold/releases) · im Browser ansehen: [Cardfold-Leser](https://physikalis.github.io/cardfold-reader/)

## Hinweis für Änderungen

Die Seite liegt unter derselben Adresse (physikalis.github.io) wie der Cardfold-Leser und teilt sich mit ihm den
Speicher im Browser. Deshalb erlaubt eine Content-Security-Policy im Kopf von `index.html` nur genau dieses eine
Skript. Nach jeder Änderung am Skript muss die Prüfsumme `sha256-…` dort neu berechnet werden, sonst läuft die
Seite nicht. Die Regel darf nicht gelockert oder entfernt werden.

## English

Creates single-colour national coats of arms from files on Wikimedia Commons and saves the selected countries as
one SVG with a layer per country. Import that file in [Cardfold](https://github.com/physikalis/cardfold)
(Settings → Coats of arms; Windows and Android).

## Español

Crea escudos nacionales de un solo color a partir de archivos de Wikimedia Commons y guarda los países elegidos en
un SVG con una capa por país. Importa ese archivo en [Cardfold](https://github.com/physikalis/cardfold) (llamado
**Tarjetero** en español).

## Rechtliches / Legal

Staatswappen sind als Hoheitszeichen geschützt. Nutze sie nur im erlaubten Rahmen, zum Beispiel um die eigenen
Dokumente in deiner Wallet darzustellen. Die erzeugten Fassungen sind Näherungen und nicht amtlich. Lizenz und
Urheber jeder Vorlage stehen in der Seite und in der Quellenliste (CSV).

National coats of arms are protected state symbols. The generated versions are unofficial approximations. Check the
licence of each source file.

Quelltext: GPL-3.0-or-later.
