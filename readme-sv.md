# Core 1.0.10

Redigera din webbplats i en textredigerare. Tillägg för Yellow. Utvecklad av Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Skärmdump" /></p>

## Hur man installerar ett tillägg

[Ladda ner ZIP-filen](https://github.com/annaesvensson/yellow-core/archive/refs/heads/main.zip) och kopiera den till din `system/extensions` mapp. [Läs mer om tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md).

## Hur man redigerar en webbplats i en textredigerare

Du kan redigera din webbplats i en textredigerare. Mappen `content` innehåller webbplatsens innehållsfilerna. Du kan redigera din webbplats här. Mappen `media` innehåller webbplatsens mediefilerna. Du kan lagra dina bilder och filer här. Mappen `system` innehåller webbplatsens systemfilerna. Du kan konfigurera [systeminställningarna](#inställningar-system) här.

Högst upp på en sida kan du ändra `Title` och andra [sidinställningar](#inställningar-page). Nedan kan du ändra text och bilder. Om du vill att ett annat namn ska visas i navigeringen, använd `TitleNavigation` med ett kort namn för navigeringen. Textformatering med Markdown stöds. [Läs mer om textformatering](https://github.com/annaesvensson/yellow-markdown/tree/main/readme-sv.md).

## Hur man anpassar en webbplats

Det första alternativet är att anpassa din webbplats med hjälp av [tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md). Det finns tillägg med ytterligare funktioner, språk och teman som du kan installera. Tanken är att en ny installation inkluderar de viktigaste sakerna för en liten webbsida. Du kan installera fler tillägg senare och även göra dina egna tillägg. Detta ger dig möjlighet att anpassa nästan alla aspekter av en webbplats.

Det andra alternativet är att anpassa din webbplats med hjälp av [inställningar](#inställningar), till exempel namnet på din webbplats. Systeminställningarna innehåller inställningarna för din webbplats och för alla installerade tillägg. En ny installation kommer automatiskt att ställa in `Sitename`, `Author`, `Email`, `From` och `Language`. Alla systeminställningar lagras i filen `system/extensions/yellow-system.ini`.

Det tredje alternativet är att anpassa din webbplats med hjälp av [HTML och CSS](#hur-man-anpassar-html-och-css). Alla HTML-filer finns i `system/layouts` mappen. Alla CSS-filer finns i `system/themes` mappen. Du kan ändra dessa filer som du vill och även lägga till dina egna filer. Dina ändringar kommer inte att skrivas över när webbplatsen uppdateras.

## Hur man anpassar HTML och CSS

Du kan anpassa utseendet på din webbplats med HTML och CSS. Alla HTML-filer finns i `system/layouts` mappen. Alla CSS-filer finns i `system/themes` mappen. Du kan ändra dessa filer som du vill och även lägga till dina egna filer. Dina ändringar kommer inte att skrivas över när webbplatsen uppdateras. Det finns ett [API för utvecklare och formgivare](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md).

Standardtemat definieras i [systeminställningarna](#inställningar-system) i filen `system/extensions/yellow-system.ini`. Ett annat tema kan definieras i [sidinställningarna](#inställningar-page) högst upp på varje sida, till exempel `Theme: stockholm`.

En webbplats kan innehålla HTML, CSS, JavaScript och andra filer, som ofta kallas assets. Du kan ändra dessa filer som du vill eller ta bort dem om du inte behöver dem. Direkt åtkomst till `system` mappen är inte tillåten. Därför är assets tillgängliga via den virtuella platsen `/assets/`. Filformaten CSS, GIF, ICO, JS, JPEG, JPG, JSON, MAP, PNG, SCSS, SVG, WEBMANIFEST, WOFF och WOFF2 stöds. Till exempel skulle CSS-filen för Stockholm-temat vara filen` system/themes/stockholm.css`, som finns tillgänglig på din webbplats som `http://website/assets/stockholm.css`.

## Hur man anpassar språk

Du kan anpassa språket på din webbplats med språkinställningar. Alla språkinställningar lagras i filen `system/extensions/yellow-language.ini`. Du kan ändra den här filen som du vill och även lägga till dina egna språkinställningar, till exempel bildtexter. Dina ändringar kommer inte att skrivas över när webbplatsen uppdateras.

Standardspråket definieras i [systeminställningarna](#inställningar-system) i filen `system/extensions/yellow-system.ini`. Ett annat språk kan definieras i [sidinställningarna](#inställningar-page) högst upp på varje sida, till exempel `Language: sv`.

Om du har en flerspråkig webbplats aktiverar du flerspråkigt läget. Öppna filen `system/extensions/yellow-system.ini` och ändra `CoreMultiLanguageMode: 1`. Skapa en ny innehållsmapp för varje språk och flytta de befintliga innehållsmapparna inuti. Till exempel `content/1-en/1-home`, `content/2-de/1-home` och `content/3-sv/1-home`. Du kan också skapa en extra mapp `content/default/`, som är tom, sedan får du en startsida som automatiskt känner av besökarens språk.

## Hur man anpassar en felsida

En felsida visas vid saknade filer och andra fel. Du kan anpassa felsidan för saknade filer genom att redigera filen `content/shared/page-error-404.md`. För en statisk webbplats kan du behöva konfigurera din webbserver för att visa den genererade `404.html`-filen.

## How man anpassar en sidfot

En sidfot kan visas längst ner på alla sidor. Du kan anpassa sidfoten genom att redigera filen `content/shared/footer.md`. Du kan också redigera HTML-filerna i `system/layouts` mappen om du vill anpassa standard HTML-footer.

## Hur man omdirigerar en sida

Ställ `Redirect` i [sidinställningarna](#inställningar-page) högst upp på en sida. Till exempel `Redirect: /wiki/wiki-example-page` eller `Redirect: https://mayberg.se/yellow-content-management-system`. Sidan omdirigeras till en annan sida eller URL. Du kan fortsätta att redigera sidan i [webbläsaren](https://github.com/annaesvensson/yellow-edit/tree/main/readme-sv.md) och textredigeraren. 

## Hur man döljer en sida

Ställ `Status: unlisted` i [sidinställningarna](#inställningar-page) högst upp på en sida. Sidan är inte längre synlig i navigeringen, webbplatskartan och sökresultat. Du kan välja mellan olika [statusvärden](#inställningar-status) för att bestämma vem som kan se och komma åt en sida. 

## Hur man tar bort en sida

Du kan ta bort innehållsfilerna manuellt från mappen `content` eller använda [webbläsaren](https://github.com/annaesvensson/yellow-edit/tree/main/readme-sv.md).

## Hur man använder kommandoraden

För utvecklare och formgivare finns olika utvecklingsverktyg tillgängliga i kommandoraden. Detta ger dig möjlighet att till exempel [starta en webbserver](https://github.com/annaesvensson/yellow-serve/tree/main/readme-sv.md) och [generera en statisk webbplats](https://github.com/annaesvensson/yellow-generate/tree/main/readme-sv.md). De tillgängliga kommandona beror på installerade tillägg. Öppna ett terminalfönster. Gå till installationsmappen där filen `yellow.php` finns. Skriv `php yellow.php` för att visa tillgängliga kommandona.

Följande kommandon är tillgängliga:

`php yellow.php about` = Visa tillägg, [kräver update-tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md)  
`php yellow.php check` = Hitta trasiga länkar, [kräver check-tillägg](https://github.com/annaesvensson/yellow-check/tree/main/readme-sv.md)  
`php yellow.php clean` = Rengör statisk webbplats, [kräver generate-tillägg](https://github.com/annaesvensson/yellow-generate/tree/main/readme-sv.md)  
`php yellow.php generate` = Generera statisk webbplats, [kräver generate-tillägg](https://github.com/annaesvensson/yellow-generate/tree/main/readme-sv.md)  
`php yellow.php install` = Installera tillägg, [kräver update-tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md)  
`php yellow.php maintain` = Underhålla tillägg, [kräver maintain-tillägg](https://github.com/annaesvensson/yellow-maintain/tree/main/readme-sv.md)  
`php yellow.php serve` = Starta webbserver, [kräver serve-tillägg](https://github.com/annaesvensson/yellow-serve/tree/main/readme-sv.md)  
`php yellow.php skip installation` = Hoppa över installationen, [kräver install-tillägg](https://github.com/annaesvensson/yellow-install/tree/main/readme-sv.md)  
`php yellow.php traffic` = Skapa trafikanalyser, [kräver traffic-tillägg](https://github.com/annaesvensson/yellow-traffic/tree/main/readme-sv.md)  
`php yellow.php uninstall` = Avinstallera tillägg, [kräver update-tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md)  
`php yellow.php update` = Uppdatera tillägg, [kräver update-tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md)  
`php yellow.php user` = Skapa användarkonton, [kräver edit-tillägg](https://github.com/annaesvensson/yellow-edit/tree/main/readme-sv.md)  

## Exempel

Innehållsfil med namn på sidan och text:

    ---
    Title: Exempelsida
    ---
    Detta är en exempelsida.

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
    tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
    quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo.

Innehållsfil med kort namn för navigeringen:

    ---
    Title: Exempelsida
    TitleNavigation: Exempel
    ---
    Detta är en exempelsida med ett kort namn för navigeringen.

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
    tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
    quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo.

Innehållsfil med omdirigering:

    ---
    Title: Omdirigera sida
    Redirect: /wiki/wiki-example-page
    ---
    Den här sidan omdirigeras till en annan sida.

Innehållsfil med olistad sida:

    ---
    Title: Olistad sida
    Status: unlisted
    ---
    Den här sidan är inte synlig i navigeringen, webbplatskartan och sökresultaten.

Innehållsfil för felsidan:

    ---
    Title: Filen hittades inte
    Layout: error
    ---
    Den begärda filen kunde inte hittas. Å nej…

Innehållsfil för sidfoten:

    ---
    Title: Footer
    ---
    Copyright © Webbplats 

Layoutfil för standardsidan:

    <?php $this->yellow->layout("header") ?>
    <div class="content">
    <div class="main" role="main">
    <h1><?php echo $this->yellow->page->getHtml("titleContent") ?></h1>
    <?php echo $this->yellow->page->getContentHtml() ?>
    </div>
    </div>
    <?php $this->yellow->layout("footer") ?>

## Inställningar

<a id="inställningar-system"></a>Följande inställningar kan konfigureras i filen `system/extensions/yellow-system.ini`:

`Sitename` = webbplatsens namn  
`Author` = webmasterns namn  
`Email` = webmasterns email  
`From` = email för utgående meddelanden  
`Language` = standardspråk, t.ex. `sv`  
`Layout` = standardlayout  
`Theme` = standardtema  
`Parser` = standard innehållsparser  
`Status` = standard sidstatus, [stödda statusvärden](#inställningar-status)  
`CoreServerUrl` = webbplatsens URL, `auto` för automatisk detektering  
`CoreTimezone` = webbplatsens tidszon, [stödda tidszoner](https://www.php.net/manual/en/timezones.php)  
`CoreContentExtension` = filändele för innehåll  
`CoreContentDefaultFile` = innehållsfil för mappar  
`CoreContentErrorFile` = innehållsfil för felsida  
`CoreLanguageFile` = fil med språkinställningar  
`CoreUserFile` = fil med användarinställningar  
`CoreWebsiteFile` = webbplatsens loggfil, `none` för att inaktivera  
`CoreAssetLocation` = plats för virtuellt mappade systemfiler  
`CoreMediaLocation` = plats för mediafiler  
`CoreDownloadLocation` = plats för nedladdningar  
`CoreImageLocation` = plats för bilder  
`CoreThumbnailLocation` = plats för miniatyrbilder  
`CoreMultiLanguageMode` = aktivera flerspråkigt läge, 1 eller 0  
`CoreDebugMode` = aktivera felsökningsläget, 0 till 3  

<a id="inställningar-page"></a>Följande inställningar kan konfigureras högst upp på en sida:

`Title` = namn på sidan  
`TitleContent` = namn på sidan som visas i innehållet  
`TitleNavigation` = namn på sidan som visas i navigeringen  
`TitleHeader` = namn på sidan som visas i webbläsaren  
`TitleSlug` = namn för att spara sidan  
`Description` = sidans beskrivning  
`Author` = sidans författare, kommaseparerade  
`Email` = email av sidans författare  
`Language` = sidans språk, t.ex. `sv`  
`Layout` = sidans layout  
`LayoutNew` = sidans layout för att skapa en ny sida  
`Theme` = sidans tema  
`Parser` = sidans innehållsparser  
`Status` = sidans status, [stödda statusvärden](#inställningar-status)  
`Redirect` = omdirigera till en ny sida eller URL  
`Image` = sidans bild  
`ImageAlt` = beskrivning av sidans bild  
`Modified` = sidans ändringsdatum, ÅÅÅÅ-MM-DD format  
`Published` = sidans publiceringsdatum, ÅÅÅÅ-MM-DD format  
`Tag` = taggar för kategorisering av sidan, kommaseparerade  
`Generate` = alternativ för att generera en statisk webbplats, kommaseparerade  
`Comment` = alternativ för att visa kommentarer, kommaseparerade  

<a id="inställningar-status"></a>Följande sidstatusvärden stöds:

`public` = sidan är en vanlig sida  
`draft` = sidan är inte synlig, användaren måste logga in, [kräver draft-tillägg](https://github.com/annaesvensson/yellow-draft/tree/main/readme-sv.md)  
`unlisted` = sidan är inte synlig, men kan nås med rätt länk  
`shared` = sidan är inte synlig, men kan ingå i andra sidor  

<a id="inställningar-files"></a>Följande filer kan anpassas:

`content/1-home/page.md` = innehållsfil för hemsidan  
`content/shared/page-error-404.md` = innehållsfil för felsidan  
`content/shared/footer.md` = innehållsfil för sidfoten  
`system/layouts/default.html` = layoutfil för standardsidan  
`system/layouts/error.html` = layoutfil för felsidan  
`system/layouts/header.html` = layoutfil för standard HTML-header  
`system/layouts/footer.html` = layoutfil för standard HTML-footer  
`system/layouts/navigation.html` = layoutfil för standard HTML-navigering  
`system/layouts/pagination.html` = layoutfil för standard HTML-paginering  

Följande filer är viktiga för webbplatsens funktion:

`system/extensions/yellow-system.ini` = fil med systeminställningar  
`system/extensions/yellow-language.ini` = fil med språkinställningar  
`system/extensions/yellow-user.ini` = fil med användarinställningar  
`system/extensions/yellow-website.log` = webbplatsens loggfil  

Följande filer är del av uppdateringsmekanismen:

`system/extensions/yellow-update-installed.ini` = fil med uppdateringsinställningar för installerade tillägg  
`system/extensions/yellow-update-maintained.ini` = fil med uppdateringsinställningar för underhållna tillägg  

## Tack

Detta tillägg innehåller bidrag från David Fehrmann och Mark Seuffert. Tack för ett bra jobb.
