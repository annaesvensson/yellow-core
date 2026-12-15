# Core 1.0.10

Kernfunktionalität deiner Webseite. Erweiterung für Yellow. Entwickelt von Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Bildschirmfoto" /></p>

## Wie man eine Erweiterung installiert

[ZIP-Datei herunterladen](https://github.com/annaesvensson/yellow-core/archive/refs/heads/main.zip) und in dein `system/extensions`-Verzeichnis kopieren. [Weitere Informationen zu Erweiterungen](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md).

## Wie man eine Webseite im Texteditor bearbeitet

Du kannst deine Webseite im Texteditor bearbeiten. Das `content`-Verzeichnis enthält die Inhaltsdateien der Webseite. Hier bearbeitet man seine Webseite. Das `media`-Verzeichnis enthält die Mediendateien der Webseite. Hier speichert man seine Bilder und Dateien. Das `system`-Verzeichnis enthält die Systemdateien der Webseite. Hier konfiguriert man die [Systemeinstellungen](#einstellungen-system).

Ganz oben auf einer Seite kannst du `Title` und andere [Seiteneinstellungen](#einstellungen-seite) ändern. Darunter kannst du Text und Bilder ändern. Falls du einen anderen Seitentitel in der Navigation anzeigen willst, benutze `TitleNavigation` mit einem kurzen Titel für die Navigation. Textformatierung mit Markdown wird unterstützt. [Weitere Informationen zu Textformatierung](https://github.com/annaesvensson/yellow-markdown/tree/main/readme-de.md).

## Wie man eine Webseite anpasst

Die erste Möglichkeit besteht darin, deine Webseite mithilfe von [Erweiterungen](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md) anzupassen. Es gibt Erweiterungen mit zusätzlichen Funktionen, Sprachen und Themes die du installieren kannst. Die Idee dahinter ist, dass eine Neuinstallation die wichtigsten Dinge für eine kleine Webseite mitbringt. Du kannst später weitere Erweiterungen installieren und auch deine eigenen Erweiterungen erstellen. Das gibt dir die Möglichkeit nahezu jeden Aspekt einer Webseite anzupassen.

Die zweite Möglichkeit besteht darin, deine Webseite mithilfe von [Einstellungen](#einstellungen) anpassen, beispielsweise den Namen deiner Webseite. Die Systemeinstellungen enthalten die Einstellungen der Webseite und aller installierten Erweiterungen. Bei einer Neuinstallation werden `Sitename`, `Author`, `Email`, `From` und `Language` automatisch festgelegt. Alle Systemeinstellungen werden in der Datei `system/extensions/yellow-system.ini` gespeichert.

Die dritte Möglichkeit besteht darin, deine Webseite mithilfe von [HTML und CSS](#wie-man-html-und-css-anpasst) anzupassen. Alle HTML-Dateien befinden sich im `system/layouts`-Verzeichnis. Alle CSS-Dateien befinden sich im `system/themes`-Verzeichnis. Du kannst diese Dateien beliebig ändern und auch deine eigenen Dateien hinzufügen. Deine Änderungen werden bei der Aktualisierung der Webseite nicht überschrieben.

## Wie man HTML und CSS anpasst

Du kannst das Aussehen deiner Webseite mit HTML und CSS anpassen. Alle HTML-Dateien befinden sich im `system/layouts`-Verzeichnis. Alle CSS-Dateien befinden sich im `system/themes`-Verzeichnis. Du kannst diese Dateien beliebig ändern und auch deine eigenen Dateien hinzufügen. Deine Änderungen werden bei der Aktualisierung der Webseite nicht überschrieben. Es gibt eine [API für Entwickler und Designer](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md).

Das Standard-Theme wird in den [Systemeinstellungen](#einstellungen-system) in der Datei `system/extensions/yellow-system.ini` festgelegt. Ein anderes Theme lässt sich in den [Seiteneinstellungen](#einstellungen-seite) ganz oben auf jeder Seite festlegen, zum Beispiel `Theme: stockholm`.

Eine Webseite kann HTML, CSS, JavaScript und weitere Dateien enthalten, die allgemein als Assets bezeichnet werden. Du kannst diese Dateien beliebig ändern oder löschen falls du sie nicht benötigst. Ein direkter Zugriff auf das `system`-Verzeichnis ist nicht erlaubt. Daher werden Assets über den virtuellen Ort `/assets/` verfügbar gemacht. Die Dateiformate CSS, GIF, ICO, JS, JPEG, JPG, JSON, MAP, PNG, SCSS, SVG, WEBMANIFEST, WOFF und WOFF2 werden unterstützt. Zum Beispiel wäre die CSS-Datei für das Stockholm-Theme die Datei `system/themes/stockholm.css`, vorhanden auf deiner Webseite als `http://website/assets/stockholm.css`.

## Wie man Sprachen anpasst

Du kannst die Sprache deiner Webseite mit Spracheinstellungen anpassen. Alle Spracheinstellungen sind in der Datei `system/extensions/yellow-language.ini` gespeichert. Du kannst diese Datei beliebig ändern und auch deine eigenen Spracheinstellungen hinzufügen, beispielsweise Bildunterschriften. Deine Änderungen werden bei der Aktualisierung der Webseite nicht überschrieben.

Die Standardsprache wird in den [Systemeinstellungen](#einstellungen-system) in der Datei `system/extensions/yellow-system.ini` festgelegt. Eine andere Sprache lässt sich in den [Seiteneinstellungen](#einstellungen-seite) ganz oben auf jeder Seite festlegen, zum Beispiel `Language: de`.

Falls du eine mehrsprachige Webseite hast, aktiviere den Mehrsprachen-Modus. Öffne die Datei `system/extensions/yellow-system.ini` und ändere `CoreMultiLanguageMode: 1`. Erstelle für jede Sprache ein neues Inhaltsverzeichnis und verschiebe die vorhandenen Inhaltsverzeichnisse hinein. Zum Beispiel `content/1-en/1-home`, `content/2-de/1-home` und `content/3-sv/1-home`. Du kannst außerdem ein zusätzliches Verzeichnis `content/default/` erstellen, das leer ist, dann erhältst du eine Startseite die automatisch die Sprache des Besuchers ermittelt.

## Wie man eine Fehlerseite anpasst

Bei fehlenden Dateien und anderen Fehlern wird eine Fehlerseite angezeigt. Du kannst die Fehlerseite für fehlende Dateien anpassen indem du die Datei `content/shared/page-error-404.md` bearbeitest. Bei einer statischen Webseite musst du eventuell deinen Webserver so konfigurieren dass er die erzeugte `404.html`-Datei anzeigt.

## Wie man eine Fußzeile anpasst

Eine Fußzeile kann am unteren Rand aller Seiten angezeigt werden. Du kannst die Fußzeile anpassen indem du die Datei `content/shared/footer.md` bearbeitest. Du kannst auch die HTML-Dateien im `system/layouts`-Verzeichnis bearbeiten, wenn du den Standard-HTML-Footer anpassen möchtest.

## Wie man eine Seite weiterleitet

Ganz oben auf einer Seite kannst du `Redirect` in den [Seiteneinstellungen](#einstellungen-seite) festlegen. Beispielsweise `Redirect: /wiki/wiki-example-page` oder `Redirect: https://mayberg.se/yellow-content-management-system`. Die Seite wird dann zu einer anderen Seite oder URL weitergeleitet. Du kannst die Seite weiterhin im [Webbrowser](https://github.com/annaesvensson/yellow-edit/tree/main/readme-de.md) und Texteditor bearbeiten.

## Wie man eine Seite versteckt

Ganz oben auf einer Seite kannst du `Status: unlisted` in den [Seiteneinstellungen](#einstellungen-seite) festlegen. Die Seite ist dann in der Navigation, der Sitemap und Suchergebnissen nicht mehr sichtbar. Du kannst zwischen verschiedenen [Statuswerten](#einstellungen-status) wählen, um zu bestimmen wer eine Seite sehen und darauf zugreifen kann.

## Wie man eine Seite löscht

Du kannst Inhaltsdateien manuell aus dem `content`-Verzeichnis löschen oder den [Webbrowser](https://github.com/annaesvensson/yellow-edit/tree/main/readme-de.md) verwenden.

## Wie man die Befehlszeile benutzt

Für Entwickler und Designer stehen verschiedene Entwicklungswerkzeuge in der Befehlszeile zur Verfügung. Das gibt dir beispielsweise die Möglichkeit [einen Webserver zu starten](https://github.com/annaesvensson/yellow-serve/tree/main/readme-de.md) und [eine statische Webseite zu generieren](https://github.com/annaesvensson/yellow-generate/tree/main/readme-de.md). Die verfügbaren Befehle hängen von den installierten Erweiterungen ab. Öffne ein Terminalfenster. Gehe ins Installations-Verzeichnis, dort wo sich die Datei `yellow.php` befindet. Gib ein `php yellow.php`, um die verfügbaren Befehle anzuzeigen.

Die folgenden Befehle sind verfügbar:

`php yellow.php about` = Erweiterungen anzeigen, [erfordert Update-Erweiterung](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md)  
`php yellow.php check` = Defekte Links finden, [erfordert Check-Erweiterung](https://github.com/annaesvensson/yellow-check/tree/main/readme-de.md)  
`php yellow.php clean` = Statische Webseite löschen, [erfordert Generate-Erweiterung](https://github.com/annaesvensson/yellow-generate/tree/main/readme-de.md)  
`php yellow.php generate` = Statische Webseite generieren, [erfordert Generate-Erweiterung](https://github.com/annaesvensson/yellow-generate/tree/main/readme-de.md)  
`php yellow.php install` = Erweiterungen installieren, [erfordert Update-Erweiterung](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md)  
`php yellow.php maintain` = Erweiterungen pflegen, [erfordert Maintain-Erweiterung](https://github.com/annaesvensson/yellow-maintain/tree/main/readme-de.md)  
`php yellow.php serve` = Webserver starten, [erfordert Serve-Erweiterung](https://github.com/annaesvensson/yellow-serve/tree/main/readme-de.md)  
`php yellow.php skip installation` = Installation überspringen, [erfordert Install-Erweiterung](https://github.com/annaesvensson/yellow-install/tree/main/readme-de.md)  
`php yellow.php traffic` = Zugriffsanalysen erstellen, [erfordert Traffic-Erweiterung](https://github.com/annaesvensson/yellow-traffic/tree/main/readme-de.md)  
`php yellow.php uninstall` = Erweiterungen deinstallieren, [erfordert Update-Erweiterung](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md)  
`php yellow.php update` = Erweiterungen aktualisieren, [erfordert Update-Erweiterung](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md)  
`php yellow.php user` = Benutzerkonten erstellen, [erfordert Edit-Erweiterung](https://github.com/annaesvensson/yellow-edit/tree/main/readme-de.md)  

## Beispiele

Inhaltsdatei mit Seitentitel und Text:

    ---
    Title: Beispielseite
    ---
    Das ist eine Beispielseite.

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
    tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
    quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo.

Inhaltsdatei mit kurzem Titel für die Navigation:

    ---
    Title: Beispielseite
    TitleNavigation: Beispiel
    ---
    Das ist eine Beispielseite mit einem kurzen Titel für die Navigation.

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
    tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
    quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo.

Inhaltsdatei mit Weiterleitung:

    ---
    Title: Seite weiterleiten
    Redirect: /wiki/wiki-example-page
    ---
    Diese Seite wird zu einer anderen Seite weitergeleitet.

Inhaltsdatei mit ungelisteter Seite:

    ---
    Title: Ungelistete Seite
    Status: unlisted
    ---
    Diese Seite ist in der Navigation, der Sitemap und Suchergebnissen nicht sichtbar.

Inhaltsdatei für Fehlerseite:

    ---
    Title: Datei nicht gefunden
    Layout: error
    ---
    Die angeforderte Datei wurde nicht gefunden. Oh nein …

Inhaltsdatei für Fußzeile:

    ---
    Title: Footer
    ---
    Copyright © Webseite 

Layoutdatei für Standard-Seite:

    <?php $this->yellow->layout("header") ?>
    <div class="content">
    <div class="main" role="main">
    <h1><?php echo $this->yellow->page->getHtml("titleContent") ?></h1>
    <?php echo $this->yellow->page->getContentHtml() ?>
    </div>
    </div>
    <?php $this->yellow->layout("footer") ?>

## Einstellungen

<a id="einstellungen-system"></a>Die folgenden Einstellungen können in der Datei `system/extensions/yellow-system.ini` vorgenommen werden:

`Sitename` = Name der Webseite  
`Author` = Name des Webmasters  
`Email` = E-Mail des Webmasters  
`From` = E-Mail für ausgehende Nachrichten  
`Language` = Standard-Sprache, z.B. `de`  
`Layout` = Standard-Layout  
`Theme` = Standard-Theme  
`Parser` = Standard-Inhaltsparser  
`Status` = Standard-Seitenstatus, [unterstützte Statuswerte](#einstellungen-status)  
`CoreServerUrl` = URL der Webseite, `auto` für automatische Erkennung  
`CoreTimezone` = Zeitzone der Webseite, [unterstützte Zeitzonen](https://www.php.net/manual/de/timezones.php)  
`CoreContentExtension` = Dateiendung für den Inhalt  
`CoreContentDefaultFile` = Inhaltsdatei für Verzeichnisse  
`CoreContentErrorFile` =  Inhaltsdatei für Fehlerseite  
`CoreLanguageFile` = Datei mit Spracheinstellungen  
`CoreUserFile` = Datei mit Benutzereinstellungen  
`CoreWebsiteFile` = Logdatei der Webseite, `none` um zu deaktivieren  
`CoreAssetLocation` = Ort für virtuell zugeordnete Systemdateien  
`CoreMediaLocation` = Ort für Mediendateien  
`CoreDownloadLocation` = Ort für Dateien zum Herunterladen  
`CoreImageLocation` = Ort für Bilder  
`CoreThumbnailLocation` = Ort für Miniaturbilder  
`CoreMultiLanguageMode` = Mehrsprachen-Modus aktivieren, 1 oder 0  
`CoreDebugMode` = Debug-Modus aktivieren, 0 bis 3  

<a id="einstellungen-seite"></a>Die folgenden Einstellungen können ganz oben auf einer Seite vorgenommen werden:

`Title` = Seitentitel  
`TitleContent` = Seitentitel der im Inhalt angezeigt wird  
`TitleNavigation` = Seitentitel der in der Navigation angezeigt wird  
`TitleHeader` = Seitentitel der im Webbrowser angezeigt wird  
`TitleSlug` = Seitentitel zum Speichern der Seite  
`Description` = Beschreibung der Seite  
`Author` = Autoren der Seite, durch Komma getrennt  
`Email` = E-Mail des Seitenautors  
`Language` = Sprache der Seite, z.B. `de`  
`Layout` = Layout der Seite  
`LayoutNew` = Layout um eine neue Seite zu erzeugen  
`Theme` = Theme der Seite  
`Parser` = Inhaltsparser der Seite  
`Status` = Status der Seite, [unterstützte Statuswerte](#einstellungen-status)  
`Redirect` = Weiterleitung zu einer anderen Seite oder URL  
`Image` = Bild der Seite  
`ImageAlt` = Beschreibung des Bildes der Seite  
`Modified` = Änderungsdatum der Seite, JJJJ-MM-TT Format  
`Published` = Veröffentlichungsdatum der Seite, JJJJ-MM-TT Format  
`Tag` = Tags zur Kategorisierung der Seite, durch Komma getrennt  
`Generate` = Optionen zum Generieren einer statischen Webseite, durch Komma getrennt  
`Comment` = Optionen zum Anzeigen von Kommentaren, durch Komma getrennt  

<a id="einstellungen-status"></a>Die folgenden Seiten-Statuswerte werden unterstützt:

`public` = Seite ist eine normale Seite  
`draft` = Seite ist nicht sichtbar, Benutzer muss sich einloggen, [erfordert Draft-Erweiterung](https://github.com/annaesvensson/yellow-draft/tree/main/readme-de.md)  
`unlisted` = Seite ist nicht sichtbar, aber kann mit dem richtigen Link abgerufen werden  
`shared` = Seite ist nicht sichtbar, aber kann in andere Seiten eingebunden werden  

<a id="einstellungen-files"></a>Die folgenden Dateien können angepasst werden:

`content/1-home/page.md` = Inhaltsdatei für die Startseite  
`content/shared/page-error-404.md` = Inhaltsdatei für Fehlerseite  
`content/shared/footer.md` = Inhaltsdatei für Fußzeile  
`system/layouts/default.html` = Layoutdatei für Standard-Seite  
`system/layouts/error.html` = Layoutdatei für Fehler-Seite  
`system/layouts/header.html` = Layoutdatei für Standard-HTML-Header  
`system/layouts/footer.html` = Layoutdatei für Standard-HTML-Footer  
`system/layouts/navigation.html` = Layoutdatei für Standard-HTML-Navigation  
`system/layouts/pagination.html` = Layoutdatei für Standard-HTML-Paginierung  

Die folgenden Dateien sind wichtig für die Funktionsweise der Webseite:

`system/extensions/yellow-system.ini` = Datei mit Systemeinstellungen  
`system/extensions/yellow-language.ini` = Datei mit Spracheinstellungen  
`system/extensions/yellow-user.ini` = Datei mit Benutzereinstellungen  
`system/extensions/yellow-website.log` = Logdatei der Webseite  

Die folgenden Dateien sind Teil des Aktualisieriungsmechanismus:

`system/extensions/yellow-update-installed.ini` = Datei mit Aktualisierungseinstellungen für installierte Erweiterungen  
`system/extensions/yellow-update-maintained.ini` = Datei mit Aktualisierungseinstellungen für gepflegte Erweiterungen  

## Danksagung

Diese Erweiterung enthält Beiträge von David Fehrmann und Mark Seuffert. Danke für die gute Arbeit.
