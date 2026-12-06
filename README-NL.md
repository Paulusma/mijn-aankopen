# Mijn Aankopen — PWA (eerste versie)

Deze map bevat een local-first Progressive Web App voor het fotograferen en registreren van kassabonnen.

## Wat werkt in deze versie
- Bonfoto maken met de camera of kiezen uit de fotobibliotheek.
- OCR via Tesseract.js (Nederlands + Engels); de bibliotheek wordt bij eerste gebruik via jsDelivr geladen.
- Eenvoudige herkenning van winkel, datum, tijd, totaal en mogelijke productregels.
- Productregels controleren en handmatig aanpassen.
- Bonnen en foto's lokaal bewaren in IndexedDB.
- Aankopen doorzoeken.
- Een beperkte lokale vraagassistent voor productzoekopdrachten, uitgaven, gemiddelden en winkelvergelijkingen.
- JSON-back-up inclusief foto's en CSV-export van productregels.
- PWA-manifest en service worker voor installatie en basis offline gebruik.

## Belangrijke beperkingen
1. Dit is een eerste werkende basis, geen volledig getraind generatief AI-agent. De vraagassistent gebruikt lokale vraagherkenning en berekeningen; hij verstuurt geen data naar een AI-provider.
2. OCR en de productregel-parser zijn heuristisch. Nederlandse kassabonnen verschillen sterk. Controleer alle herkende velden en regels.
3. De OCR-bibliotheek en Nederlandse taaldata worden via internet geladen. De eerste OCR-run vereist internet. De app-shell en reeds opgeslagen gegevens zijn offline beschikbaar nadat de app eenmaal is geopend.
4. De opslag is browsergebonden en staat op het toestel. Verwijder de browsergegevens niet zonder back-up.
5. Een PWA kan niet als APK vanuit deze ZIP worden geïnstalleerd. De app moet via HTTPS worden gepubliceerd (bijvoorbeeld GitHub Pages) en daarna in Chrome/Samsung Internet aan het startscherm worden toegevoegd.

## Gratis publiceren met GitHub Pages
1. Maak een gratis GitHub-account als u er nog geen heeft.
2. Maak een nieuwe repository, bijvoorbeeld `mijn-aankopen`.
3. Upload alle bestanden uit deze map naar de hoofdmap van de repository.
4. Open **Settings → Pages**.
5. Kies **Deploy from a branch**, selecteer `main` en `/ (root)`, en sla op.
6. Open de getoonde HTTPS-adres op de Samsung Galaxy A17.
7. In Chrome: menu ⋮ → **App installeren** of **Toevoegen aan startscherm**. In Samsung Internet: menu → **Pagina toevoegen aan** → **Startscherm** (benaming kan per versie verschillen).

## Gebruik
1. Open de app en kies **Bon toevoegen**.
2. Tik op **Fotografeer bon**.
3. Tik op **Tekst herkennen (OCR)**.
4. Controleer winkel, datum, totaal en alle productregels.
5. Vul locatie in en corrigeer eventuele fouten.
6. Tik op **Bon opslaan**.
7. Maak periodiek een JSON-back-up via **Back-up**.

## Privacy
De app verstuurt bonfoto's en aankoopgegevens niet naar een backend. De statische appbestanden en de OCR-engine/taaldata worden wel van de hosting/CDN-server geladen. De gegevens zelf blijven in de lokale browseropslag, tenzij u handmatig een back-up deelt.

## Technische gegevens
- HTML, CSS en JavaScript zonder buildstap.
- IndexedDB voor opslag.
- Tesseract.js 5 via CDN.
- PWA manifest + service worker.
- Geen accounts, analytics of betaalde API's.

## Volgende ontwikkelstappen
- Robuustere parsing per supermarkt (AH, Jumbo, Lidl, Aldi, Plus, Dirk).
- Korting/retour/statiegeld/VAT-regels afzonderlijk verwerken.
- Productnormalisatie en eenheden (€/kg, €/l, per stuk).
- Dubbele bonherkenning.
- Betere filters en grafieken.
- Optioneel een echte lokale LLM of een expliciet gekozen externe AI-provider voor vrije natuurlijke-taalvragen.
