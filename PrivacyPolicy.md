# Wegerich – Privacy Policy / Datenschutzerklärung

> **Draft (2026-12-12), to be completed and published by the developer.** Replace every
> `«…»` with your details, have it checked if in doubt (this is not legal advice), publish it at
> a public URL and enter that URL in App Store Connect. Keep it in step with
> `Wegerich/Resources/PrivacyInfo.xcprivacy` and `AppPrivacy.md` whenever servers change
> (`Wegerich/App/AppConfiguration.swift`).

---

## English

**Responsible:** «Full name», «street and number», «postcode and city», «country»
**Contact:** «e-mail address»
Last updated: «date»

### Summary

Wegerich has no user accounts, no analytics, no advertising and no tracking. There is no
Wegerich server: your tracks, routes, recordings, photos and settings stay on your device and
are never uploaded by the app. To show maps, weather, paths, places and search results, the app
asks the public services listed below. These requests contain only what the service needs.

### Data on your device

- **Tracks, routes and hike recordings** are stored in the app on your device. They leave it only
  when you share them yourself (export a GPX file, AirDrop, mail, QR code).
- **Pins**, including the meeting point, are stored on your device. If you share one, the text you
  send contains its name, address, coordinates and links to Google Maps and Apple Maps. The address
  comes from a downloaded region; only where none has it is it looked up with Photon (see below).
  Without a connection, the app uses the map on the device.
- **Tapping a house** shows its address from a downloaded region. Nothing is sent unless you tap
  "Look Up Address", which asks Photon (see below).
- **Your position** is used on the device: to show it on the map, to record a hike, to tell you
  when you leave your route and to find places nearby. While hiking, the app also uses your
  position in the background, which iOS shows with the location indicator. The position itself is
  not sent anywhere; see the services below for the coarse areas that are.
- **Photos and camera:** a photo or scanned page you choose for "Route from Photo" and the camera
  image when scanning QR codes are processed only on the device and are not stored after use.
  Text on the photo is read on the device; place names that no downloaded region knows may be
  looked up with Photon (see below).
- **Photos attached to a track:** if you attach photos, the app asks for read access to your photo
  library (you can share only selected photos). It stores a link to each photo (the library's
  identifier), its position and time, never the picture itself; pictures are shown from your
  library and never leave the device, unless you share them yourself. Removing a link or deleting
  the track never deletes a photo. A photo story is put together on your device; its video, with the
  photos and a map of the hike, goes only where you send it with the share sheet.
  Photos you take with "Take Photo" during a hike are saved to your library with their position
  and time, like the Camera app does. If the app may read your photo library, it looks there after
  a hike for photos taken during the hike (by their time and position) and asks which ones to
  attach. This happens on your device; "Suggest photos after a hike" in Settings turns it off.
- **Apple Health:** only if you turn on "Save hikes to Apple Health" in Settings, each hike you
  record and save is added to Health as a hiking workout (times, distance, ascent and the recorded
  route). This happens on your device through Apple's HealthKit. Wegerich asks only to write
  workouts, reads nothing from Health and never uses or sends Health data anywhere else. You can
  revoke access in Settings → Health → Data Access & Devices.
- **Siri, Shortcuts and Spotlight:** the voice commands and Shortcuts actions run in the app on
  your device; Siri hears only what you say to it, under Apple's privacy policy. Only if you turn on
  "Show tracks and pins in Siri and Spotlight" in Settings (off at first) are the names, kinds,
  lengths, dates and areas of your tracks and the names of your pins added to the search index on
  your device, so Siri and Spotlight can find them. Positions and routes are never added; turning
  the setting off removes them. While a track is open, iOS is told which one it is, so Siri knows
  what "this route" means; it is not offered in search or suggestions.
- **Emergency:** the Emergency screen shows your position, the nearest forest rescue points and
  the first aid pages from data in the app, also without a connection. While "Get Help" is open, it
  shows the address of a house nearby, because the emergency services ask for it first: from a
  downloaded region, and only where none has addresses, your exact position is sent to Photon to
  look it up (see below). "Call 112" hands the number to your phone's Phone app. Otherwise your
  position leaves the device only if you tap "Copy" or "Send as Text" and pass it on yourself. The ticks and own items of the first aid kit
  list are stored on your device (and in your backup file).
- **Notifications** (off route, weather warnings) are created on the device.
- **Backups:** "Back Up Now" in Settings writes your tracks, recordings, pins and settings into one
  file that you save where you choose (for example iCloud Drive). Wegerich doesn't upload it anywhere.
  To secure your private data, the file is encrypted with a password you choose, unless you decide to
  back up without one. The password is not sent anywhere; unless you switch "Remember on
  This Device" off, it is stored in this device's Keychain, where only Wegerich can read it. iOS may keep
  it there after the app is deleted, so that a backup can be opened again after reinstalling. Only someone who knows
  the password can open the file; the developer cannot either.
- **Crash and hang reports** that iOS hands the app (MetricKit) are stored on the device. They are
  sent only if you copy or share one yourself.
- Downloaded offline regions and caches are stored on the device and can be deleted in Settings.

### Services the app contacts

Every request carries your device's IP address and the app's name and version ("Wegerich/x.y");
the operators may keep server logs under their own privacy policies. The app sends no identifiers.

| Service | Operator | What is sent | When |
|---|---|---|---|
| Map tiles (VersaTiles) | VersaTiles project, Germany (tiles.versatiles.org); region map files through Cloudflare, Inc. (download.versatiles.org) | Tile numbers of the map area you view; which parts of the map file a region needs | Map outside downloaded regions, region downloads |
| Elevation data (Terrarium tiles) | Amazon Web Services (AWS Open Data) | Tile numbers of the area | Elevations, hillshading, contour lines |
| Paths, places and hiking routes (Overpass API) | FOSSGIS e.V. (overpass-api.de, Germany); Private.coffee, a non-profit association (overpass.private.coffee, Austria) | Map areas of about 5 × 5 km | Planning and cleaning routes, places nearby, marked hiking routes on the map, outside downloaded regions |
| Search (Photon) | komoot GmbH, Germany | Your search text and the map's centre rounded to about 1 km; for "Route from Photo", up to 10 place names read from the photo (no position, never the photo itself) that no downloaded region knows; when you share a pin or look up a house's address that no downloaded region has, the exact coordinates of that place; on the Emergency screen, where no downloaded region has addresses, your exact position | When you search, place a photo automatically, tap "Share" on a pin or "Look Up Address" on a house, and while "Get Help" is open on the Emergency screen |
| Offline regions (Geofabrik) | Geofabrik GmbH, Germany | Which region you download or have downloaded | Region downloads, and checks for updates of downloaded regions (also in the background) |
| Weather (Apple WeatherKit) | Apple Inc. | The centre of an area of about 5 × 5 km around your position; for a finished hike opened in the hiking statistics, the area of that hike and its hours | Weather in the browse panel, while hiking, and in the details of a finished hike |
| Rain radar (Bright Sky, data of the Deutscher Wetterdienst) | Bright Sky, an open-source project (api.brightsky.dev) | Which square of about 32 × 32 km of the DWD radar grid you are in (not your position) | Only while hiking in Germany and its border areas, on days with rain in the forecast, at most every 10 minutes |
| Rain radar on the map (Bright Sky, data of the Deutscher Wetterdienst) | Bright Sky, an open-source project (api.brightsky.dev) | A square of about 128 × 128 km of the DWD radar grid, placed on a fixed 64 km raster, around your area while hiking or around the area the map shows (not your position) | While the "Rain Radar" map layer is on, and while hiking when a severe weather warning is shown; at most every 5 minutes |
| Directions to a track (Apple MapKit) | Apple Inc. | Your position, or the starting point you chose, and the track's first point | Only when you open "Getting There" |
| Google Maps (hand-off) | Google LLC | The track's first point and, if you chose one, your starting point (not your position) | Only when you tap "Open in Google Maps"; the Google Maps app or website opens and Google's privacy policy applies |

Weather data is provided by Apple Weather; see Apple's privacy policy for WeatherKit. Rain radar
data: Deutscher Wetterdienst (DWD open data), served by Bright Sky. Map and
path data © OpenStreetMap contributors.

### Legal basis (GDPR)

Requests to the services above are needed to provide the functions you use (Art. 6(1)(b) GDPR)
and are in the legitimate interest of offering the app without our own servers (Art. 6(1)(f)
GDPR). Apart from Apple (WeatherKit, MapKit), Google (only when you open Google Maps), Amazon Web Services (elevation tiles) and Cloudflare
(region map files), whose own safeguards for transfers to the USA apply, the app's requests go to
services in Germany and Austria. The app does not contact servers in Russia.

### Your rights

You can request information about, correction or deletion of personal data, restrict or object
to processing and complain to a data protection authority. Because the app sends no identifiers
and we run no server, we hold no personal data about you; data on your device can be deleted by
deleting it in the app or deleting the app.

---

## Deutsch

**Verantwortlich:** «Vor- und Nachname», «Straße und Hausnummer», «PLZ und Ort», «Land»
**Kontakt:** «E-Mail-Adresse»
Stand: «Datum»

### Kurz gesagt

Wegerich hat keine Benutzerkonten, keine Analyse, keine Werbung und kein Tracking. Es gibt keinen
Wegerich-Server: Tracks, Routen, Aufzeichnungen, Fotos und Einstellungen bleiben auf dem Gerät und
werden von der App nie hochgeladen. Für Karten, Wetter, Wege, Orte und Suchergebnisse fragt die
App die unten genannten öffentlichen Dienste. Diese Anfragen enthalten nur, was der Dienst braucht.

### Daten auf dem Gerät

- **Tracks, Routen und Wanderaufzeichnungen** werden in der App auf dem Gerät gespeichert. Sie
  verlassen es nur, wenn sie selbst geteilt werden (GPX-Export, AirDrop, Mail, QR-Code).
- **Markierungen**, auch der Sammelpunkt, werden auf dem Gerät gespeichert. Beim Teilen einer
  Markierung enthält der gesendete Text Name, Adresse, Koordinaten und Links zu Google Maps und Apple
  Karten. Die Adresse kommt aus einer geladenen Region; nur wenn keine sie kennt, wird sie mit Photon
  nachgeschlagen (siehe unten). Ohne Verbindung nutzt die App die Karte auf dem Gerät.
- **Ein Tipp auf ein Haus** zeigt dessen Adresse aus einer geladenen Region. Gesendet wird nur etwas
  nach einem Tipp auf „Adresse nachschlagen“; dann wird Photon gefragt (siehe unten).
- **Der Standort** wird auf dem Gerät verwendet: um ihn auf der Karte zu zeigen, eine Wanderung
  aufzuzeichnen, beim Verlassen der Route zu warnen und Orte in der Nähe zu finden. Während einer
  Wanderung nutzt die App den Standort auch im Hintergrund; iOS zeigt das mit dem Standortsymbol an.
  Der Standort selbst wird nicht übertragen; welche groben Bereiche gesendet werden, steht bei den
  Diensten unten.
- **Fotos und Kamera:** Ein Foto oder eine gescannte Seite für „Route aus Foto“ und das Kamerabild
  beim Scannen von QR-Codes werden nur auf dem Gerät verarbeitet und danach nicht gespeichert.
  Text auf dem Foto wird auf dem Gerät gelesen; Ortsnamen, die keine geladene Region kennt, können
  mit Photon nachgeschlagen werden (siehe unten).
- **An Tracks angehängte Fotos:** Beim Anhängen von Fotos fragt die App nach Lesezugriff auf die
  Mediathek (auch nur ausgewählte Fotos lassen sich freigeben). Sie speichert einen Verweis auf jedes
  Foto (die Kennung der Mediathek), seinen Ort und seine Zeit, nie das Bild selbst; Bilder werden
  aus der Mediathek angezeigt und verlassen das Gerät nie, außer beim eigenen Teilen. Einen Verweis
  zu entfernen oder den Track zu löschen, löscht nie ein Foto. Eine Fotogeschichte entsteht auf dem
  Gerät; ihr Video mit den Fotos und einer Karte der Wanderung geht nur dorthin, wohin es über das
  Teilen-Menü gesendet wird. Fotos, die während einer Wanderung mit „Foto aufnehmen“
  entstehen, werden mit Ort und Zeit in der Mediathek gesichert, wie es die Kamera-App tut. Darf
  die App die Mediathek lesen, sucht sie dort nach einer Wanderung nach Fotos, die während der
  Wanderung entstanden sind (nach Zeit und Ort), und fragt, welche angehängt werden sollen. Das
  geschieht auf dem Gerät; „Fotos nach einer Wanderung vorschlagen“ in den Einstellungen schaltet es aus.
- **Apple Health:** Nur wenn „Wanderungen in Apple Health sichern“ in den Einstellungen eingeschaltet
  ist, wird jede aufgezeichnete und gesicherte Wanderung als Training „Wandern“ in Health eingetragen
  (Zeiten, Strecke, Anstieg und die aufgezeichnete Route). Das geschieht auf dem Gerät über Apples
  HealthKit. Wegerich fragt nur nach Schreibzugriff, liest nichts aus Health und verwendet oder
  überträgt Health-Daten nirgendwo sonst. Der Zugriff lässt sich unter Einstellungen → Health →
  Datenzugriff & Geräte widerrufen.
- **Siri, Kurzbefehle und Spotlight:** Die Sprachbefehle und Kurzbefehle-Aktionen laufen in der App
  auf dem Gerät; Siri hört nur, was ihr gesagt wird, nach Apples Datenschutzerklärung. Nur wenn
  „Tracks und Markierungen in Siri und Spotlight“ in den Einstellungen eingeschaltet ist (zunächst
  aus), kommen Namen, Arten, Längen, Daten und Gegenden der Tracks und die Namen der Markierungen in
  den Suchindex auf dem Gerät, damit Siri und Spotlight sie finden. Positionen und Routen kommen nie
  hinein; Ausschalten entfernt sie wieder. Ist ein Track geöffnet, erfährt iOS, welcher es ist,
  damit Siri versteht, was „diese Route“ meint; er wird dadurch nicht in Suche oder Vorschlägen
  angeboten.
- **Notfall:** Der Notfall-Bildschirm zeigt die Position, die nächsten Rettungspunkte im Wald und
  die Erste-Hilfe-Seiten aus Daten in der App, auch ohne Verbindung. Solange „Hilfe holen“ geöffnet
  ist, zeigt er die Adresse eines Hauses in der Nähe, weil die Leitstelle zuerst danach fragt: aus
  einer geladenen Region; nur wo keine Adressen hat, wird die genaue Position an Photon gesendet, um
  sie nachzuschlagen (siehe unten). „112 anrufen“ übergibt die Nummer an die Telefon-App. Sonst
  verlässt die Position das Gerät nur, wenn „Kopieren“ oder „Als Nachricht senden“ getippt und sie selbst weitergegeben wird. Häkchen und eigene
  Einträge der Liste für das Erste-Hilfe-Set werden auf dem Gerät gespeichert (und in der
  Backup-Datei).
- **Mitteilungen** (Route verlassen, Wetterwarnungen) entstehen auf dem Gerät.
- **Backups:** „Jetzt sichern“ in den Einstellungen schreibt Tracks, Aufzeichnungen, Markierungen und
  Einstellungen in eine Datei, deren Ablageort selbst gewählt wird (z. B. iCloud Drive). Wegerich
  lädt sie nirgendwohin hoch. Zum Schutz der privaten Daten wird die Datei mit einem selbst gewählten
  Passwort verschlüsselt, außer es wird bewusst ohne Passwort gesichert. Das Passwort wird nirgendwohin
  übertragen. Ist „Auf diesem Gerät merken“ nicht ausgeschaltet, wird es im Schlüsselbund dieses Geräts
  gespeichert, wo nur Wegerich es lesen kann. iOS kann es dort auch nach dem Löschen der App behalten,
  damit sich ein Backup nach einer Neuinstallation wieder öffnen lässt. Nur wer das
  Passwort kennt, kann die Datei öffnen; auch der Entwickler kann es nicht.
- **Absturz- und Hängerberichte**, die iOS der App übergibt (MetricKit), werden auf dem Gerät
  gespeichert. Sie werden nur übertragen, wenn einer selbst kopiert oder geteilt wird.
- Geladene Offline-Regionen und Zwischenspeicher liegen auf dem Gerät und lassen sich in den
  Einstellungen löschen.

### Dienste, die die App abfragt

Jede Anfrage enthält die IP-Adresse des Geräts sowie Name und Version der App („Wegerich/x.y“);
die Betreiber können Server-Protokolle nach ihren eigenen Datenschutzerklärungen führen. Die App
sendet keine Kennungen.

| Dienst | Betreiber | Was gesendet wird | Wann |
|---|---|---|---|
| Kartenkacheln (VersaTiles) | VersaTiles-Projekt, Deutschland (tiles.versatiles.org); Karten-Dateien für Regionen über Cloudflare, Inc. (download.versatiles.org) | Kachelnummern des angezeigten Kartenausschnitts; welche Teile der Kartendatei eine Region braucht | Karte außerhalb geladener Regionen, Regionen laden |
| Höhendaten (Terrarium-Kacheln) | Amazon Web Services (AWS Open Data) | Kachelnummern des Gebiets | Höhen, Schummerung, Höhenlinien |
| Wege, Orte und Wanderwege (Overpass API) | FOSSGIS e. V. (overpass-api.de, Deutschland); Private.coffee, ein gemeinnütziger Verein (overpass.private.coffee, Österreich) | Kartenbereiche von etwa 5 × 5 km | Routen planen und bereinigen, Orte in der Nähe, markierte Wanderwege auf der Karte, außerhalb geladener Regionen |
| Suche (Photon) | komoot GmbH, Deutschland | Der Suchtext und die Kartenmitte, auf etwa 1 km gerundet; bei „Route aus Foto“ bis zu 10 auf dem Foto gelesene Ortsnamen (ohne Standort, nie das Foto selbst), die keine geladene Region kennt; beim Teilen einer Markierung oder beim Nachschlagen der Adresse eines Hauses, die keine geladene Region kennt, die genauen Koordinaten dieses Ortes; auf dem Notfall-Bildschirm, wo keine geladene Region Adressen hat, die genaue Position | Beim Suchen, beim automatischen Platzieren eines Fotos, nach einem Tipp auf „Teilen“ bei einer Markierung oder „Adresse nachschlagen“ bei einem Haus und solange „Hilfe holen“ auf dem Notfall-Bildschirm geöffnet ist |
| Offline-Regionen (Geofabrik) | Geofabrik GmbH, Deutschland | Welche Region geladen wird oder wurde | Regionen laden und geladene Regionen auf Aktualisierungen prüfen (auch im Hintergrund) |
| Wetter (Apple WeatherKit) | Apple Inc. | Die Mitte eines Bereichs von etwa 5 × 5 km um den Standort; für eine in der Wanderstatistik geöffnete Wanderung deren Bereich und Stunden | Wetter im Startbereich, beim Wandern und in den Details einer beendeten Wanderung |
| Regenradar (Bright Sky, Daten des Deutschen Wetterdienstes) | Bright Sky, ein Open-Source-Projekt (api.brightsky.dev) | In welchem Quadrat von etwa 32 × 32 km des DWD-Radarrasters sich das Gerät befindet (nicht der Standort) | Nur beim Wandern in Deutschland und seinen Grenzgebieten, an Tagen mit Regen in der Vorhersage, höchstens alle 10 Minuten |
| Regenradar auf der Karte (Bright Sky, Daten des Deutschen Wetterdienstes) | Bright Sky, ein Open-Source-Projekt (api.brightsky.dev) | Ein Quadrat von etwa 128 × 128 km des DWD-Radarrasters, auf einem festen 64-km-Raster, um die Umgebung beim Wandern oder um den gezeigten Kartenausschnitt (nicht der Standort) | Solange die Kartenebene „Regenradar“ an ist, und beim Wandern, solange eine schwere Wetterwarnung angezeigt wird; höchstens alle 5 Minuten |
| Anreise zu einem Track (Apple MapKit) | Apple Inc. | Der Standort oder der gewählte Startpunkt und der erste Punkt des Tracks | Nur beim Öffnen von „Anreise“ |
| Google Maps (Übergabe) | Google LLC | Der erste Punkt des Tracks und, falls gewählt, der Startpunkt (nicht der Standort) | Nur nach einem Tipp auf „In Google Maps öffnen“; die Google-Maps-App oder -Website öffnet sich, es gilt Googles Datenschutzerklärung |

Wetterdaten stammen von Apple Wetter; es gilt Apples Datenschutzerklärung für WeatherKit.
Regenradar: Deutscher Wetterdienst (DWD Open Data), bereitgestellt über Bright Sky. Karten-
und Wegedaten © OpenStreetMap-Mitwirkende.

### Rechtsgrundlage (DSGVO)

Die Anfragen an die genannten Dienste sind nötig, um die genutzten Funktionen bereitzustellen
(Art. 6 Abs. 1 lit. b DSGVO), und liegen im berechtigten Interesse, die App ohne eigene Server
anzubieten (Art. 6 Abs. 1 lit. f DSGVO). Abgesehen von Apple (WeatherKit, MapKit), Google (nur beim Öffnen von Google Maps), Amazon Web Services
(Höhenkacheln) und Cloudflare (Karten-Dateien für Regionen), für deren Übermittlungen in die USA
deren eigene Garantien gelten, gehen die Anfragen der App an Dienste in Deutschland und Österreich.
Die App verbindet sich nicht mit Servern in Russland.

### Rechte der Nutzer

Es besteht das Recht auf Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung,
Widerspruch und Beschwerde bei einer Datenschutzaufsichtsbehörde. Da die App keine Kennungen
sendet und wir keinen Server betreiben, speichern wir keine personenbezogenen Daten über die
Nutzer; Daten auf dem Gerät lassen sich in der App oder durch Löschen der App löschen.
