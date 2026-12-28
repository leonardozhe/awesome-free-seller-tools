# Awesome Free Seller Tools

[English](README.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | **Deutsch**

Kostenlose Tools für Indie-Verkäufer und grenzüberschreitende E-Commerce-Betreiber: geprüfte Free-Tarife, harte Limits, konkrete Workflow-Hinweise und die Fallstricke, die beim Betrieb eines kleinen Shops auftauchen.

Zusammengestellt von [IndieSellerStack](https://indiesellerstack.com). Die Liste konzentriert sich auf Tools, die mit einem Software-Budget von $0 Storefront oder Landingpage, Funnels und E-Mail, Print-on-Demand, Marktdaten, Analytics und Sucharbeit abdecken können. „Kostenlos“ bedeutet hier ein Software-Tarif für $0, nicht $0 Gesamtkosten – Domains, Hosting, Versand, Zahlungsgebühren, Werbung und Zusatzkosten bleiben echtes Geld. Nützlich, egal ob du Shopify, WooCommerce oder einen statischen Shop betreibst.

## So liest du diese Liste

- Bei jedem Eintrag steht, wann die Limits anhand der offiziellen Preisliste oder Dokumentation geprüft wurden. Kontingente können sich ändern. Prüfe sie vor dem Einsatz erneut.
- **Der Praxisstatus ist explizit.** „Early testing“ (Frühtest) bedeutet: Ein kostenloses Konto wurde eröffnet, aber ein End-to-End-Workflow ist noch nicht abgeschlossen. „Untested by us“ (von uns nicht getestet) bedeutet: Die Limits stammen nur aus der offiziellen Dokumentation – keine Behauptung aus eigener Nutzung. Keine Bewertungen, Einkommensschätzungen oder erfundenen Volumen.
- `†` markiert einen Affiliate-Link; die einzeilige Offenlegung steht als Kleingedrucktes unten.

## Inhalt

- [Automatisierung & Betrieb](#automatisierung--betrieb)
- [Storefront, Funnels & E-Mail](#storefront-funnels--e-mail)
- [Print-on-Demand](#print-on-demand)
- [Produkt- & Marktdaten](#produkt--marktdaten)
- [Analytics & Suchleistung](#analytics--suchleistung)
- [SEO & Keyword-Recherche](#seo--keyword-recherche)
- [Kostenlose Infrastruktur & Back-Office](#kostenlose-infrastruktur--back-office)
- [Mitwirken](#mitwirken)
- [Lizenz](#lizenz)

## Automatisierung & Betrieb

### Make †

**Was es macht:** Visuelle No-Code-Automatisierung über 3.500+ Apps. Typische Verkäufer-Flows: neue Bestellung → Google Sheets, abgebrochener Checkout → E-Mail, Formularübermittlung → CRM/Benachrichtigung.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** $0: 1.000 Credits/Monat (1 Standard-Moduloperation = 1 Credit; manche KI-Module kosten mehr), maximal 2 aktive Szenarien, mindestens 15 Minuten zwischen geplanten Läufen, maximal 5 Minuten Laufzeit pro Szenario, maximal 5 MB Dateigröße, 512 MB Datentransfer, 7 Tage Aufbewahrung der Ausführungslogs, kein Make-API-Zugriff. Offizielle [Preise](https://www.make.com/en/pricing) · [Credits-Guide](https://help.make.com/credits-and-operations).

**Passt / überspringen:** Passt für 1–2 einfache zeit- oder triggerbasierte Flows bei geringem Volumen. Überspringen, wenn du Abfragen häufiger als alle 15 Minuten, mehr als 2 aktive Szenarien, API-Zugriff oder schwere Schleifen im Free-Tarif brauchst – selbst gehostetes n8n oder ein Bezahltarif passt besser.

**Workflow-Hinweis:** Beginne mit einem Trigger (neue Bestellung oder geplantes „Zeilen suchen“), setze direkt danach einen Router, der Datensätze ohne SKU oder Lieferland verwirft, und hänge saubere Zeilen an Google Sheets an. Ein Szenario pro Aufgabe, Felder explizit zuordnen.

**Fallstrick:** Credits werden pro Modul-Lauf abgerechnet, nicht pro Szenario: Ein Flow mit 6 Modulen, der alle 15 Minuten läuft, sind 576 Modul-Läufe/Tag – 1.000 Credits reichen also unter 2 Tage. Das 15-Minuten-Minimum schließt zeitkritische Bestellalarme im Free-Tarif aus.

**Praxis:** Early testing – kostenloses Konto im Dez. 2026 eröffnet; End-to-End-Verkäufer-Workflows laufen noch ([erste Erkenntnisse](https://indiesellerstack.com/reviews/make/)).

**Links:** [Offizielle Preise](https://www.make.com/en/pricing) · [Credits-Guide](https://help.make.com/credits-and-operations) · [Affiliate-Kurzlink](https://go.indiesellerstack.com/make?src=github-de)†

### n8n (selbst gehostet, nicht Affiliate)

**Was es macht:** Selbst gehostete Workflow-Automatisierung mit visuellen Nodes, Code-Nodes, Webhooks, Cron-Triggern und HTTP-/Datenbank-Integrationen.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Kostenlose Community Edition, selbst gehostet, ohne Anbieter-Ausführungsquote – du zahlst Server und Wartungszeit. Die Sustainable Use License erlaubt kostenlose Nutzung für interne Geschäftszwecke, persönliche oder nichtkommerzielle Zwecke; Weiterverkauf oder n8n als Hosting-Dienst für andere anzubieten ist nicht erlaubt. Die Community Edition enthält kein SSO, keine Environments, External Secrets, External Binary Storage, Log Streaming, Multi-Main-Modus, Team-Projekte oder Git-Versionskontrolle (Queue-Modus ist enthalten). Offizielle [Preise](https://n8n.io/pricing/) · [Lizenz](https://docs.n8n.io/sustainable-use-license/) · [Community-Funktionen](https://docs.n8n.io/deploy/host-n8n/community-edition-features).

**Passt / überspringen:** Passt für technische Verkäufer, die mehr als 2 Workflows, Minuten-Schedules oder eigene HTTP-Logik brauchen und einen VPS betreiben können. Überspringen, wenn du einen Managed Service willst, SSO/Team-Sharing brauchst oder Upgrades, Backups und Webhook-Sicherheit nicht selbst verantworten kannst.

**Workflow-Hinweis:** Betreibe n8n hinter einem HTTPS-Reverse-Proxy, persistiere in Postgres (oder SQLite für kleine Setups), sichere den Verschlüsselungsschlüssel und Workflow-Exporte und speichere Zugangsdaten im Credential-Store von n8n statt in hartcodierten Headern. Fehler-Workflows und Retry-Einstellungen für jeden Webhook-/Cron-Trigger setzen.

**Fallstrick:** „Kostenlos“ verschiebt die Kosten in den Betrieb: Upgrades, Backups, TLS und Alerting liegen bei dir. Die Lizenz verbietet n8n als Hosting-Dienst; fehlende Community-Funktionen (SSO, External Secrets, Log Streaming) werden zum Blocker, sobald Team oder Compliance dazukommen.

**Praxis:** Untested by us – offizielle Preise, Lizenz und Doku am 2026-12-26 geprüft.

**Links:** [Offizielle Preise](https://n8n.io/pricing/) · [Community-Funktionen](https://docs.n8n.io/deploy/host-n8n/community-edition-features) · [Lizenz](https://docs.n8n.io/sustainable-use-license/)

### Order Check (nicht Affiliate)

**Was es macht:** Vergleicht Bestellungen und Lieferungen im Browser nach Bestellnummer und SKU. Das Tool summiert Teillieferungen und zeigt fehlende Positionen und Mengenabweichungen an.

**Free-Tarif & harte Limits (geprüft 2026-12-27):** Kostenlos ohne Konto. Pro Seite eine UTF-8-Datei (CSV oder TSV) mit maximal 5 MB, 25.000 Datenzeilen und 150 Spalten. Nur ganze Stückzahlen von 0 bis 999.999.999.

**Passt / überspringen:** Geeignet für den Abgleich von Lagerexporten. Überspringen, wenn du eine Live-Anbindung an den Shop oder eine automatische Dublettenprüfung brauchst.

**Workflow-Hinweis:** Bestellnummern als Text importieren, damit führende Nullen erhalten bleiben. Wähle **To review** und dann **Lines**, um die ursprünglichen Zeilen zu finden.

**Fallstrick:** Zwei identische Versandzeilen mit je zwei Stück ergeben vier Stück. Prüfe die Lieferscheine, bevor du eine Zeile löschst.

**Praxis:** Live use durch den Entwickler mit fiktiven Daten. Beide Dateien enthielten je acht Stück. Bei Bestellung `001` fehlte ein Stück, bei Bestellung `1` war es eines zu viel.

**Links:** [Importgrenzen](https://github.com/Lz020316/order-check#compare-your-own-files) · [Beispiel mit 40 Stück](https://lz020316.github.io/order-check/#sample)

## Storefront, Funnels & E-Mail

### Systeme.io †

**Was es macht:** All-in-one-Funnel-Builder mit Landingpages, E-Mail-Kampagnen, Automatisierungsregeln, Checkout, Blog und Kursen.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Dauerhaft $0, keine Kreditkarte: bis zu 2.000 Kontakte, 3 Sales-Funnels, 1 Automatisierungsregel, 1 E-Mail-Kampagne, 1 Custom Domain, 1 Blog, 1 Kurs, 1 Partnerprogramm, 500 Teilnehmer, unbegrenzter E-Mail-Versand, 0 % Plattform-Transaktionsgebühren. Offizielle [Preise](https://systeme.io/pricing). Startup kostet $17/Monat für 5.000 Kontakte, 10 Funnels und 5 Kurse.

**Passt / überspringen:** Passt für einen Solo-Verkäufer, der einen Lead-Magnet- oder Produkt-Funnel mit einer einfachen Follow-up-Sequenz validiert. Überspringen, wenn du mehrere aktive Automatisierungsregeln oder E-Mail-Kampagnen, mehr als 3 Funnels oder mehr als 2.000 Kontakte ohne Upgrade brauchst.

**Workflow-Hinweis:** Behalte einen Funnel für den Lead-Magnet und eine Automatisierungsregel, die Kontakte taggt und die Liefer-E-Mail sendet. Custom Domain hinzufügen, Domain-/DNS-Verifizierung abschließen und vor dem Listenimport einen Seed-Test senden.

**Fallstrick:** Die Limits sind harte Obergrenzen, keine weichen Warnungen: 1 Automatisierungsregel, 1 E-Mail-Kampagne, 1 Custom Domain, 3 Funnels. „Unbegrenzte E-Mails“ ist ein Versandlimit, keine Posteingangs-Garantie – nicht authentifizierte Domains und schmutzige Listen schaden der Zustellbarkeit weiterhin.

**Praxis:** Early testing – kostenloses Konto im Dez. 2026 eröffnet; Funnel-/E-Mail-Sequenz läuft noch ([erste Erkenntnisse](https://indiesellerstack.com/reviews/systeme-io/)).

**Links:** [Offizielle Preise](https://systeme.io/pricing) · [Affiliate-Kurzlink](https://go.indiesellerstack.com/systeme-io?src=github-de)†

### Astro + Cloudflare Pages (nicht Affiliate)

**Was es macht:** Static-First-Site-Generator (Astro) plus Git-gesteuertes Static Hosting (Cloudflare Pages) für Landingpages, Blogs, Docs und Katalog-/SEO-Seiten.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Astro ist MIT-lizenziert und kostenlos ([Lizenz](https://github.com/withastro/astro/blob/main/LICENSE)). Cloudflare Pages Free: unbegrenzte Sites, Seats, statische Requests und Bandbreite; 500 Builds/Monat pro Konto (1 gleichzeitiger Build, 20-Minuten-Timeout), 20.000 Dateien pro Site, max. 25 MiB pro Datei, 100 Custom Domains pro Projekt. Statische Asset-Requests sind kostenlos und unbegrenzt; Pages Functions zählen gegen Workers Free (100.000 Requests/Tag, 10 ms CPU). Offizielle [Limits](https://developers.cloudflare.com/pages/platform/limits/) · [Functions-Preise](https://developers.cloudflare.com/pages/functions/pricing/).

**Passt / überspringen:** Passt für technische Verkäufer, die schnelle statische SEO-Seiten und Git-Deploys wollen. Überspringen, wenn du einen visuellen Klick-Editor brauchst, eine Site mit mehr als 20.000 Dateien oder Einzelassets über 25 MiB (große Medien auf R2 oder einen Image-Host auslagern).

**Workflow-Hinweis:** Repo verbinden mit Build-Befehl `npm run build` und Ausgabeverzeichnis `dist`; Custom Domain setzen; `_headers` für statisches Caching nutzen; Content-Commits bündeln, um unter 500 Builds/Monat zu bleiben; Bilder unter 25 MiB halten.

**Fallstrick:** 500 Builds/Monat und ein gleichzeitiger Build gelten kontowweit, daher verbraucht „bei jedem Push bauen“ die Quote schnell. Statische Requests sind unbegrenzt, aber Pages Functions sind an Workers Free mit 100k/Tag und 10 ms CPU gebunden.

**Praxis:** Untested by us – offizielle Doku und Lizenz am 2026-12-26 geprüft.

**Links:** [Astro-Lizenz](https://github.com/withastro/astro/blob/main/LICENSE) · [Pages-Limits](https://developers.cloudflare.com/pages/platform/limits/) · [Pages-Functions-Preise](https://developers.cloudflare.com/pages/functions/pricing/)

## Print-on-Demand

### Printful †

**Was es macht:** Print-on-Demand-Produktion und Fulfillment mit Store-Integrationen, Design Maker und Mockup-Generator.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** $0/Monat, keine Monatsgebühr für Produktanlage oder Store-Verbindung; du zahlst pro Bestelle die Produktbasis und Fulfillment/Versand. Der Free-Plan umfasst 635 Custom-Produkte, eigene Produktion mit automatischer Qualitätsprüfung, unbegrenzte Stores, 10 Quick Stores, kostenlosen Design Maker und Mockup-Generator sowie 20+ E-Commerce-Plattform/Marketplace-Integrationen. Growth kostet $24,99/Monat und wird bei $12K Jahressatz kostenlos, mit bis zu 33 % Rabatt auf Produktpreise. Offizielle [Preise](https://www.printful.com/pricing).

**Passt / überspringen:** Passt für Verkäufer, die POD ohne Lager und ohne monatliche Plattformgebühr mit kleinem Katalog testen. Überspringen, wenn du günstigere Stückpreise im Volumen ohne Plan brauchst oder dein Hauptmarkt erst einen sample-geprüften Druck/Versand-Setup verlangt.

**Workflow-Hinweis:** Marge pro SKU vor Veröffentlichung rechnen: Verkaufspreis − Produktbasis − Versand zum Ziel − Zahlungsabwicklung − Steuern. Zuerst einen Store verbinden, Varianten synchronisieren und den kostenlosen Mockup-Generator für Listing-Bilder nutzen.

**Fallstrick:** Das Konto ist kostenlos, die Bestellungen nicht. Produktbasis plus Versand kann die Marge bei günstigen Artikeln auffressen, und der Free-Plan enthält keine Growth-Produktrabatte. „Unbegrenzte Stores“ ist etwas anderes als das Limit von 10 Quick Stores – vor dem Skalieren ein Sample bestellen.

**Praxis:** Early testing – kostenloses Konto im Dez. 2026 eröffnet; Sample-Bestellung und echte Landed-Marge laufen noch ([erste Erkenntnisse](https://indiesellerstack.com/reviews/printful/)).

**Links:** [Offizielle Preise](https://www.printful.com/pricing) · [Affiliate-Kurzlink](https://go.indiesellerstack.com/printful?src=github-de)†

## Produkt- & Marktdaten

### Monid †

**Was es macht:** Nutzungsbasierte Daten-API-Schicht für KI-Agenten (MCP, Skill, CLI oder REST) mit Endpunkten für Social-Daten (Reddit, TikTok, YouTube), Personen-/LinkedIn-Suche und weiteren Datenquellen.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Neue Konten starten mit $1 Gratis-Credit. Free Social API: 50 Calls/Stunde, 200 Calls/Tag über Reddit/TikTok/YouTube (Reset 00:00 UTC). Free People API: 30 kostenlose Calls/Tag pro Endpunkt, bis zu 600 Personen; fehlgeschlagene Calls werden nicht berechnet. Insgesamt gilt eine Obergrenze von 300 Calls/Tag über alle kostenlosen Tools. Bezahlendpunkte sind Pay-as-you-go pro Call oder pro Ergebnis – kein Abo oder Enterprise-Vertrag. Offizielle [Preis-Doku](https://docs.monid.ai/guide/pricing.html) · [Free Social API](https://monid.ai/lp/free-social-api) · [Free People API](https://monid.ai/lp/free-people-api).

**Passt / überspringen:** Passt für Entwickler und KI-Agent-Workflows mit leichtgewichtiger Social-Recherche, Review-Scraping oder Lead-Listen-Aufbau bei kleinem Budget. Überspringen, wenn du ein Dashboard, einen pauschalen unbegrenzten Monatstarif oder planbares Hochvolumen-Scraping brauchst.

**Workflow-Hinweis:** Vor dem Lauf mit `monid discover` und `monid inspect` den Preis pro Endpunkt lesen; mit den `/free/...`-Endpunkten starten, Items pro Call begrenzen und den API-Key in einer Umgebungsvariable halten. Das tatsächliche `cost` aus jeder Run-Antwort loggen, damit das Budget nicht entgleist.

**Fallstrick:** „Kein Abo“ heißt nicht „kostenlos“: Der $1-Credit läuft ab, sobald Bezahlendpunkte laufen, und die Preise unterscheiden sich je Endpunkt (pro Call vs. pro Ergebnis). Kostenlose Calls stoppen an der Stunden-/Tagesgrenze, und eine Agent-Retry-Schleife kann den Credit unbeaufsichtigt aufbrauchen.

**Praxis:** Untested by us – offizielle Preis- und Free-Endpoint-Seiten am 2026-12-26 geprüft.

**Links:** [Preis-Doku](https://docs.monid.ai/guide/pricing.html) · [Free Social API](https://monid.ai/lp/free-social-api) · [Free People API](https://monid.ai/lp/free-people-api) · [Affiliate-Kurzlink](https://go.indiesellerstack.com/monid?src=github-de)†

## Analytics & Suchleistung

### Microsoft Clarity (nicht Affiliate)

**Was es macht:** Kostenlose Heatmaps, Session-Aufzeichnungen und Dashboard-Metriken; die Data Export API holt aggregierte Live-Insights in eigene Skripte.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Dauerhaft kostenlos, ohne Traffic-Limits im Produkt. Data Export API: 10 Requests pro Projekt und Tag; Daten nur aus den letzten 1–3 Tagen (letzte 24/48/72 Stunden); maximal 3 Dimensionen pro Request; 1.000 Zeilen pro Antwort ohne Pagination; UTC-Zeitstempel; 429 bei Überschreitung des Tageslimits. Offizielle [Clarity](https://clarity.microsoft.com/) · [Data-Export-API-Doku](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api).

**Passt / überspringen:** Passt für schnelle Funnel-/UX-Checks und einen kleinen täglichen Metrik-Snapshot. Überspringen, wenn du historisches Backfill, hochfrequentes Monitoring oder zeilenweise Session-Exporte per API brauchst.

**Workflow-Hinweis:** Einmal täglich zu fester UTC-Zeit einen schmalen Abruf planen, JSON in Google Sheets oder einer Datenbank speichern und nur die Dimensionen behalten, die du wirklich chartest (max. 3). Ältere Daten und tiefe Aufzeichnungen über das Dashboard ansehen.

**Fallstrick:** Wir sind in der Praxis auf das 1–3-Tage-Fenster gestoßen: Verpasst du einen täglichen Pull oder brauchst die Zahlen des Vormonats, kann die API sie nicht mehr holen. 10 Calls/Tag und 1.000 Zeilen ohne Pagination erzwingen schmale, geplante Abfragen – Retry-Schleifen verbrennen nur Quote.

**Praxis:** Live use – die 1–3-Tage-API-Grenze ist ein Fallstrick aus unseren eigenen Läufen.

**Links:** [Clarity](https://clarity.microsoft.com/) · [Data-Export-API-Doku](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api)

### Google Analytics 4 (nicht Affiliate)

**Was es macht:** Kostenlose Web-/App-Analytics mit Event- und E-Commerce-Reporting sowie Data API und BigQuery-Export.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Standard-GA4 ist kostenlos. Data API v1 (Standard-Property): 200.000 Core-Tokens/Property/Tag, 40.000 Tokens/Property/Stunde, 14.000 Tokens/Projekt/Property/Stunde, 10 gleichzeitige Requests; Tagesquoten reset um Mitternacht PST. Datenaufbewahrung: 2 oder 14 Monate für Nutzer- und Eventdaten (Large/XL-Properties sind auf 2 Monate begrenzt). Collection-Limits: 25 Event-Parameter pro Event, 25 User-Properties, 50 event-bezogene Custom Dimensions und 50 Custom Metrics, 10 item-bezogene Custom Dimensions, 30 Key Events. Explore-Sampling: 10 Mio. Events pro Query; unsampled Explorations gibt es im Standard nicht. BigQuery-Tagesexport: 1 Mio. Events/Tag; Streaming-Export: unbegrenzt (BigQuery-Speicher/Queries separat abgerechnet). Offizielle [Analytics](https://marketingplatform.google.com/about/analytics/) · [Feature-Limits](https://support.google.com/analytics/answer/11202874?hl=en) · [Data-API-Quoten](https://developers.google.com/analytics/devguides/reporting/data/v1/quotas) · [Aufbewahrung](https://support.google.com/analytics/answer/7667196?hl=en).

**Passt / überspringen:** Passt für Shops, die eine $0-Analytics-Basis mit E-Commerce-Events und Google-Ads-/Search-Console-Anbindung brauchen. Überspringen, wenn du mehr als 14 Monate nutzerbezogene Aufbewahrung, unsampled große Explorations oder langfristige Raw-Event-Speicherung in GA selbst brauchst.

**Workflow-Hinweis:** Kleine Event-Taxonomie definieren (purchase, view_item, add_to_cart, begin_checkout) mit `value`, `currency` und `items`; unter 25 Event-Parametern bleiben; in der DebugView prüfen. BigQuery-Export ergänzen, wenn du Daten über 14 Monate hinaus brauchst.

**Fallstrick:** Die Standard-Aufbewahrung endet bei 14 Monaten, Explore ist auf 10 Mio. Events pro Query begrenzt und unsampled Explorations fehlen. Die 200k/Tag-Tokenquote sinkt bei breiten Datumsbereichen und hochkardinalen Filtern schneller – wiederkehrende Reports cachen oder voraggregieren.

**Praxis:** Untested by us – offizielle Doku und Limits am 2026-12-26 geprüft.

**Links:** [Analytics](https://marketingplatform.google.com/about/analytics/) · [Feature-Limits](https://support.google.com/analytics/answer/11202874?hl=en) · [Data-API-Quoten](https://developers.google.com/analytics/devguides/reporting/data/v1/quotas)

### Google Search Console (nicht Affiliate)

**Was es macht:** Google-Suchleistungsdaten (Queries, Seiten, Länder, Geräte), Indexierungsberichte, Sitemaps und URL-Prüfung.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Kostenlos. Search Analytics API: 1.200 QPM pro Site und pro Nutzer; projektweit 30.000.000 QPD und 40.000 QPM. URL Inspection API: 2.000 QPD und 600 QPM pro Site; Projekt 10.000.000 QPD und 15.000 QPM. Andere Ressourcen: 20 QPS / 200 QPM pro Nutzer, 100.000.000 QPD pro Projekt. Datenaufbewahrung 16 Monate; bei Load-Quota-Überschreitung 15 Minuten warten oder Queries vereinfachen. Offizieller [Performance-Bericht](https://support.google.com/webmasters/answer/7576553?hl=en) · [API-Limits](https://developers.google.com/webmaster-tools/limits) · [16-Monats-Hinweis](https://support.google.com/analytics/answer/10737381?hl=en).

**Passt / überspringen:** Passt für jeden Shop mit öffentlicher Site – es ist die einzige First-Party-Quelle für die Google-Queries und Seiten, die tatsächlich Impressionen gebracht haben. Für Suchvolumen-Recherche oder Echtzeit-Alerting überspringen; es zeigt deine eigenen Query-Daten, keine Marktvolumina.

**Workflow-Hinweis:** Eine Domain-Property per DNS-TXT verifizieren, Sitemap einreichen und Search Analytics täglich in Batches nach Sheets/BigQuery exportieren, mit den benötigten Dimensionen date, query, page, country und device. Query+Page-Abrufe schmal halten, um Load-Quota zu vermeiden.

**Fallstrick:** 16 Monate Historie sind kürzer, als viele Verkäufer annehmen – täglich Snapshots exportieren, wenn du längere Historie willst. Breite `query` + `page`-Abrufe über viele Tage können Load-Quota reißen, und alle Daten sind verzögert statt live.

**Praxis:** Untested by us – offizielle Doku und API-Limits am 2026-12-26 geprüft.

**Links:** [Performance-Bericht-Guide](https://support.google.com/webmasters/answer/7576553?hl=en) · [API-Limits](https://developers.google.com/webmaster-tools/limits)

## SEO & Keyword-Recherche

### Google Keyword Planner (nicht Affiliate)

**Was es macht:** Keyword-Ideen, monatliche Suchvolumenschätzungen und Gebots-/Wettbewerbsprognosen in Google Ads.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Kostenloses Tool in Google Ads. Erfordert Google-Ads-Konto-Setup und Rechnungsinformationen; keine aktive Kampagne und kein Ad-Spend nötig. Konten ohne aktive Ausgaben sehen typischerweise breite Suchvolumenbereiche; mit laufender Kampagne werden detailliertere Monatsschätzungen freigeschaltet. Prognosen aktualisieren täglich auf Basis der letzten 7–10 Tage, saisonal angepasst. Offizielle [Keyword-Planner-Seite](https://business.google.com/us/ad-tools/keyword-planner/) · [Hilfeguide](https://support.google.com/google-ads/answer/7337243?hl=en).

**Passt / überspringen:** Passt für frühe Nachfrage-Checks, Listing-Ideen und Keyword-Brainstorming für Blogartikel. Überspringen, wenn du exakte Nischenvolumina, programmatischen Massenzugriff oder saisonale Prognosen aus einem Konto ohne Spend brauchst.

**Workflow-Hinweis:** 2–3 Seed-Begriffe plus deine Produktseiten-URL eingeben, auf Ziel-Land/Sprache filtern und aussichtsreiche Longtails notieren. Vor dem Schreiben von Seiten das richtige Volumen mit Google Trends und den eigenen Search-Console-Impressionen abgleichen.

**Fallstrick:** Ohne aktive Ausgaben sind Volumina breite Bänder – nützlich für die Richtung, nicht für Umsatzrechnungen. Das Kontosetup fragt nach Rechnungsdaten, obwohl kein Spend nötig ist, und Prognosen aus den letzten 7–10 Tagen können bei saisonalen Produkten in die Irre führen.

**Praxis:** Untested by us – offizielle Google-Ads-Seiten am 2026-12-26 geprüft.

**Links:** [Keyword Planner](https://business.google.com/us/ad-tools/keyword-planner/) · [Keyword Planner nutzen](https://support.google.com/google-ads/answer/7337243?hl=en)

### Google Trends (nicht Affiliate)

**Was es macht:** Relatives Suchinteresse über Zeit, nach Region, mit verwandten und aufsteigenden Queries.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Kostenlose Weboberfläche. Bis zu 8 Begriffgruppe gleichzeitig und bis zu 50 Begriffe pro Gruppe vergleichen. Werte sind ein normalisierter 0–100-Index auf Basis einer Google-Suchstichprobe – keine absoluten Suchvolumina. Für die kostenlose Oberfläche gibt es keine allgemein verfügbare öffentliche API; plane manuelle CSV-Exporte. Offizielle [Trends-Hilfe](https://support.google.com/trends/answer/4365533?hl=en) · [Vergleichshilfe](https://support.google.com/trends/answer/4359550?hl=en).

**Passt / überspringen:** Passt für Saisonalitäts-Checks und den Vergleich von zwei bis drei Produktbegriffen über Märkte hinweg. Überspringen, wenn du exakte Suchvolumina oder automatisiertes Reporting ohne eigenen Exporter brauchst.

**Workflow-Hinweis:** Hauptbegriff im Ziel-Land über ein 5-Jahres-Fenster gegen einen Ersatzbegriff und einen Kategoriebegriff vergleichen; „Rising“-Queries für Content-Ideen öffnen; monatlich CSV exportieren und mit Keyword-Planner-Bändern kombinieren.

**Fallstrick:** Der 0–100-Index ist relativ zu gewählten Begriffen, Standort und Zeitfenster – „100“ in einem Vergleich ist nicht „100“ in einem anderen. Unterschiedliche Filter lassen sich nicht naiv vergleichen, und bei geringem Volumen kann „not enough data“ erscheinen.

**Praxis:** Untested by us – offizielle Trends-Hilfe am 2026-12-26 geprüft.

**Links:** [Trends-FAQ](https://support.google.com/trends/answer/4365533?hl=en) · [Begriffe vergleichen](https://support.google.com/trends/answer/4359550?hl=en)

### Ahrefs Webmaster Tools (nicht Affiliate)

**Was es macht:** Kostenloses Site Audit, Site Explorer und Web Analytics für Websites, die du als Inhaber verifizierst.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Kostenlos für unbegrenzt viele verifizierte Websites: Site Audit 5.000 Crawl-Credits/Monat pro verifiziertem Projekt (nur HTML-Seiten mit Status 200 verbrauchen Credits); Site Explorer zeigt bis zu 1.000 Backlinks und 1.000 Keywords gleichzeitig; Web Analytics bis zu 1 Mio. Events pro Projekt; AI Content Helper 1 kostenloses Dokument/Monat. Offizielle [Ahrefs Webmaster Tools](https://ahrefs.com/webmaster-tools).

**Passt / überspringen:** Passt für technische SEO-Checks und Backlink-Monitoring der eigenen Sites. Überspringen, wenn du Wettbewerbsrecherche im großen Stil, vollständige Backlink-Exporte oder mehr als 1.000 Zeilen auf einmal brauchst.

**Workflow-Hinweis:** Site einmal verifizieren, monatlich Site Audit laufen lassen, die High-Impact-Probleme exportieren (gebrochene Links, fehlende Meta-Tags, Redirect-Ketten) und die Fix-Liste in GitHub Issues oder Obsidian halten. Site Explorer auf der verifizierten Site nutzen, um Seiten mit Backlinks aber schwachem Traffic zu finden.

**Fallstrick:** 5.000 Crawl-Credits/Monat decken nur HTML-Seiten mit Status 200 ab, daher brauchen große Sites mehrmonatige Abschnitts-Audits. Site Explorer begrenzt die Sichtbarkeit auf 1.000 Backlinks/Keywords auf einmal – kein vollständiger Datenexport.

**Praxis:** Untested by us – offizielle Seite am 2026-12-26 geprüft.

**Links:** [Ahrefs Webmaster Tools](https://ahrefs.com/webmaster-tools)

### Ahrefs Free Keyword Generator (nicht Affiliate)

**Was es macht:** Kostenloser Keyword-Ideengenerator für Google, Bing, YouTube und Amazon mit monatlichen Volumenschätzungen.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Kostenloses Webtool; die offizielle Seite bewirbt „100+ keyword ideas“ pro Query, mit lokalen und globalen monatlichen Suchvolumenschätzungen und SEO-Metriken. Unterstützt Google, Bing, YouTube und Amazon sowie Standortauswahl. Keine kostenlose API für dieses Tool; die Seite nennt kein tägliches Query-Limit. Offizieller [Free Keyword Generator](https://ahrefs.com/keyword-generator).

**Passt / überspringen:** Passt für schnelle Keyword-Erweiterung für Produktseiten, Blogposts und Amazon-/YouTube-Titel. Überspringen, wenn du erschöpfende Keyword-Datenbanken, Rank-Tracking oder automatisierte Abrufe brauchst.

**Workflow-Hinweis:** 3–5 Seed-Begriffe mit gewähltem Zielstandort laufen lassen, relevante Longtails notieren und dann Volumen und Intent gegen Keyword-Planner-Bänder und Search-Console-Impressionen prüfen, bevor du Content festlegst.

**Fallstrick:** 100+ Ideen sind ein vorderer Ausschnitt, nicht das ganze Keyword-Universum, und Volumenschätzungen von Drittanbietern weichen von Google Keyword Planner oder deinen Search-Console-Daten ab. Keinen Content-Plan allein auf die Zahlen eines Tools bauen.

**Praxis:** Untested by us – offizielle Seite am 2026-12-26 geprüft.

**Links:** [Free Keyword Generator](https://ahrefs.com/keyword-generator)

## Kostenlose Infrastruktur & Back-Office

### Cloudflare — DNS, CDN, SSL, DDoS (nicht Affiliate)

**Was es macht:** DNS-Hosting, CDN-Caching, Universal SSL, unbegrenzter DDoS-Schutz und ein kostenloses Managed Ruleset für deine Domains.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** $0-Tarif: schnelles DNS, CDN, Universal SSL, unbegrenzter DDoS-Schutz und ein kostenloses Managed Ruleset. Cloudflare positioniert Free für persönliche oder Hobby-Projekte, die nicht business-kritisch sind; Lossless Image Optimization ist im Free-Tarif nicht enthalten. Offizielle [Tarife](https://www.cloudflare.com/plans/).

**Passt / überspringen:** Passt für jeden kleinen Shop, der DNS/CDN/SSL ohne Monatsgebühr will. Überspringen, wenn du ein vertragliches SLA für business-kritischen Traffic oder integrierte Bildoptimierung im Free-Tarif brauchst.

**Workflow-Hinweis:** Nameserver an Cloudflare delegieren, A-/CNAME-Record des Shops proxien, SSL/TLS auf Full (strict) setzen, sobald das Origin-Zertifikat gültig ist, das kostenlose Managed Ruleset aktivieren und Antworten mit `curl -I` prüfen (`cf-cache-status`). Warenkorb-, Checkout- und Konto-Pfade vom HTML-Caching ausschließen.

**Fallstrick:** Free ist für nicht business-kritische Projekte positioniert. Aggressives HTML-Caching kann veraltete Preise oder Bestände ausliefern, daher dynamische Pfade nicht cachen und nach Katalogänderungen purgen; DNS zu Cloudflare zu verschieben heißt auch, dass deine Records dort liegen – für Rollback dokumentieren.

**Praxis:** Untested by us – offizielle Tarifseite am 2026-12-26 geprüft.

**Links:** [Cloudflare-Tarife](https://www.cloudflare.com/plans/)

### Cloudflare Workers (nicht Affiliate)

**Was es macht:** Edge-Funktionen für Redirects, Auth-Checks, Webhook-Transformationen und kleine APIs.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Workers Free: 100.000 Requests/Tag über alle Worker-Skripte (UTC+0), 10 ms CPU-Zeit pro Request, 128 MB Speicher, 50 Subrequests/Request, 6 gleichzeitige ausgehende Verbindungen, 64 Umgebungsvariablen (5 KB), 100 Workers, 5 Cron Triggers, 20.000 statische Asset-Dateien pro Worker-Version, 25 MiB pro Asset. KV Free: 100.000 Reads/Tag, 1.000 Writes/Deletes/Lists/Tag, 1 GB Storage. Offizielle [Limits](https://developers.cloudflare.com/workers/platform/limits/) · [Preise](https://www.cloudflare.com/plans/developer-platform/).

**Passt / überspringen:** Passt für leichte Edge-Redirects, kleine Webhook-Receiver, Auth-Gates und tägliche Cron-Jobs. Überspringen für CPU-lastige Arbeit (Bild-/PDF-Erzeugung, großes Parsing), mehr als 100k Requests/Tag oder Dinge, die im Free-Tarif dauerhafte Job-Queues brauchen.

**Workflow-Hinweis:** Lokal mit `wrangler dev` testen, Secrets per `wrangler secret put` speichern (nie in Klartext-Variablen), Cron Triggers für tägliche Jobs nutzen und Antworten mit der Cache API cachen, um unter 100k/Tag zu bleiben. CPU-Zeit beachten – 10 ms sind für großes JSON, Regex oder Signaturarbeit knapp.

**Fallstrick:** 10 ms CPU/Request ist eine harte Obergrenze, und 100k Requests/Tag gelten kontoweit für alle Worker-Skripte. Die 50 Subrequests und 6 gleichzeitigen Verbindungen begrenzen Fan-out; mit 1.000 Writes/Tag ist KV ein Cache, keine Bestelldatenbank.

**Praxis:** Untested by us – offizielle Limits und Preise am 2026-12-26 geprüft.

**Links:** [Workers-Limits](https://developers.cloudflare.com/workers/platform/limits/) · [Workers-Preise](https://www.cloudflare.com/plans/developer-platform/)

### Cloudflare Email Routing (nicht Affiliate)

**Was es macht:** Leitet eingehende E-Mails deiner Domain an verifizierte Ziel-Postfächer oder an einen Worker zum Parsen weiter.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Kostenlos in Workers Free und Paid: eingehende Mails an Zieladressen weiterleiten oder mit Workers verarbeiten. In Workers Free sendet die Email-Sending-Beta nur an verifizierte Zieladressen im eigenen Konto; das Senden an andere Empfänger erfordert Workers Paid. Offizielle [Email-Routing-Doku](https://developers.cloudflare.com/email-routing/).

**Passt / überspringen:** Passt für support@/orders@-Weiterleitung, Inbound-Parsing und interne Alerts. Für kundenorientierte Transaktionsmails (Bestellbestätigungen, Login-Resets) in Workers Free überspringen – dafür einen dedizierten E-Mail-Anbieter nutzen.

**Workflow-Hinweis:** Domain zu Cloudflare hinzufügen, Email Routing aktivieren, eine Zieladresse hinzufügen und verifizieren, dann eine Custom-Address-Regel anlegen. Für Inbound-Parsing an einen Worker SPF/DKIM/DMARC im DNS prüfen und eine Testmail von einem externen Postfach senden.

**Fallstrick:** Es ist ein Forwarder/Inbound-Prozessor, kein Postfach und kein Massenversender. Die Workers-Free-Beschränkung für Email Sending (nur verifizierte Ziele) erwischt Teams, die Bestellbestätigungen darüber senden wollen.

**Praxis:** Untested by us – offizielle Doku am 2026-12-26 geprüft.

**Links:** [Email-Routing-Doku](https://developers.cloudflare.com/email-routing/)

### GitHub (nicht Affiliate)

**Was es macht:** Git-Repository-Hosting, Issues/Projects, Dependabot und Actions CI/CD.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** $0: unbegrenzte öffentliche und private Repositories, Dependabot-Sicherheits- und Versionsupdates, 2.000 CI/CD-Minuten/Monat (für öffentliche Repositories kostenlos), 500 MB Packages-Speicher, Issues und Projects, Community-Support. Offizielle [Preise](https://github.com/pricing).

**Passt / überspringen:** Passt für Storefront-Code, Dokumentation, Issue-Tracking und kleine CI-Pipelines. Überspringen, wenn du SSO, Enterprise-Compliance oder schwere Private-Repo-CI über 2.000 Minuten/Monat im Free-Tarif brauchst.

**Workflow-Hinweis:** Ein Repo pro Storefront, Default-Branch schützen, Lint/Build bei Pull Requests laufen lassen und nur aus gemergtem `main` deployen. `.env*` in `.gitignore` aufnehmen, Dependabot aktivieren und jeden Schlüssel rotieren, der je die Historie eines öffentlichen Repos berührt hat.

**Fallstrick:** 2.000 Actions-Minuten/Monat gelten für private Repos (öffentliche sind kostenlos), daher ist es ein Datenleck, privaten Shop-Code nur zum Minuten sparen öffentlich zu machen. Die 500 MB Packages-Speicher sind kontoweit und füllen sich mit großen Artefakten schnell.

**Praxis:** Untested by us – offizielle Preise am 2026-12-26 geprüft.

**Links:** [GitHub-Preise](https://github.com/pricing)

### Obsidian (nicht Affiliate)

**Was es macht:** Local-First-Markdown-Notizen und Wissensbasis für SOPs, Lieferantennotizen, Produktrecherche und Entwürfe.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Kostenlos ohne Limits; keine Registrierung nötig. Optionale Bezahl-Add-ons: Sync ab $4/Nutzer/Monat jährlich abgerechnet ($5 monatlich), Publish ab $8/Site/Monat jährlich ($10 monatlich), Commercial-Lizenz $50/Nutzer/Jahr (die offizielle FAQ sagt, sie ist nicht erforderlich, für Organisationen empfohlen), Catalyst $25 einmalig. Offizielle [Preise](https://obsidian.md/pricing).

**Passt / überspringen:** Passt für persönliche SOP-Wikis, Lieferanten-/Produktrecherche und Content-Entwürfe, die auf der Festplatte liegen sollen. Überspringen, wenn du integrierte Echtzeit-Mehrbenutzer-Kollaboration oder zentrale Verwaltung brauchst, ohne bezahltes Sync oder selbst gehostetes Git hinzuzufügen.

**Workflow-Hinweis:** Einen Vault mit den Ordnern `Products/`, `Suppliers/`, `SOPs/`, `Drafts/` und einem Daily-Note-Template nutzen; den Vault in Git (oder Syncthing) für versionierte Backups halten; niemals Zugangsdaten oder API-Keys in reinem Markdown speichern.

**Fallstrick:** Free enthält kein Geräte-übergreifendes Sync und kein Web-Publishing – das sind Bezahl-Add-ons. Sync über iCloud/Dropbox kann Konfliktdateien erzeugen; einen Sync-Weg wählen (Obsidian Sync oder Git) und `.obsidian/workspace*.json` aus der Versionskontrolle heraushalten.

**Praxis:** Untested by us – offizielle Preise am 2026-12-26 geprüft.

**Links:** [Obsidian-Preise](https://obsidian.md/pricing)

### Bitwarden (nicht Affiliate)

**Was es macht:** Open-Source-Credential-Manager mit Browser-, Mobile- und Desktop-Apps.

**Free-Tarif & harte Limits (geprüft 2026-12-26):** Immer kostenlos: unbegrenzte Geräte und unbegrenzt gespeicherte Logins, Browser-/Mobile-/Desktop-Apps, Credential-Generator, verschlüsselter Export, Passkey-Verwaltung, kostenloses Teilen mit einem weiteren Nutzer und Bitwarden Send. Jedes Konto enthält Open-Source-Sicherheit, Zero-Knowledge-Verschlüsselung, Zwei-Schritt-Login und Phishing-Schutz. Teams kostet $4/Nutzer/Monat jährlich für gemeinsame Organisationsfunktionen. Offizielle [Preise](https://bitwarden.com/pricing/).

**Passt / überspringen:** Passt für Solo-Verkäufer oder Zwei-Personen-Teams, die Store-, Lieferanten- und Domain-Logins speichern. Überspringen, wenn du mehrere geteilte Sammlungen, zentrale Verwaltung, SSO oder Event-Logs brauchst – im Free-Tarif ist Teilen auf einen weiteren Nutzer begrenzt.

**Workflow-Hinweis:** 2FA für das Bitwarden-Konto selbst aktivieren, Recovery-Codes offline speichern, Einträge in `Stores/`, `Suppliers/` und `Domains/` organisieren und Bitwarden Send für einmalige Credential-Übergaben an Auftragnehmer nutzen. API-Keys so weit wie möglich in Umgebungsvariablen halten.

**Fallstrick:** Kostenloses Teilen endet bei einem weiteren Nutzer; Team-Rollen, SSO und Event-Logs brauchen einen Bezahltarif. Ein Credential-Manager schützt nur, was du hineinlegst – Passphrase nicht wiederverwenden und Offline-Recovery-Codes behalten, falls der Zugang verloren geht.

**Praxis:** Untested by us – offizielle Preise am 2026-12-26 geprüft.

**Links:** [Bitwarden-Preise](https://bitwarden.com/pricing/)

## Mitwirken

Vorschläge sind willkommen. Lies [CONTRIBUTING.md](CONTRIBUTING.md) vor einem Pull Request – jeder Eintrag braucht eine offizielle Quell-URL, ein `checked YYYY-MM-DD`-Datum, exakte Limits, einen konkreten Workflow-Hinweis, einen Fallstrick und einen ehrlichen Praxisstatus.

Die Liste werbe- und primär nicht-Affiliate halten. Keine bezahlten Platzierungen, keine Provisionssatz-Details, keine rohen Affiliate-URLs, keine erfundenen Volumina oder Bewertungen.

## Lizenz

Der Listentext steht unter der [MIT License](LICENSE). Produktnamen, Logos und verlinkte Seiten gehören ihren jeweiligen Inhabern.

<sub>† Affiliate-Links: Vier mit † markierte Einträge nutzen `go.indiesellerstack.com`-Kurzlinks mit `src=github-de`; wir können eine Provision verdienen, ohne dass dir zusätzliche Kosten entstehen. Die meisten Tools in dieser Liste sind nicht Affiliate. <a href="https://indiesellerstack.com/disclosure/">Vollständige Offenlegung</a>.</sub>
