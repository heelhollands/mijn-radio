# Mijn Radio – GitHub Pages / JSON-versie

Deze versie is statisch en gebruikt geen database, backend of externe hostingpartij.

## Bestanden
- `index.html` – de website.
- `data/shows.json` – de 37 overgenomen uitzendingen uit de Floot-database.

## Publiceren
Upload `index.html` en de map `data` naar de hoofdmap (`/`) van de repository `mijn-radio`.
GitHub Pages staat ingesteld op branch `main`, map `/ (root)`.

## Belangrijke beperkingen van GitHub Pages
- De website kan zelf geen bestanden op GitHub wijzigen.
- Beheerwijzigingen worden lokaal in de browser opgeslagen.
- Gebruik Beheer → JSON downloaden en upload het bestand daarna als `data/shows.json` naar GitHub om de openbare planning te vervangen.
- Er is geen beveiligde gebruikerslogin of centrale synchronisatie op een statische website.
- Streamstatuscontroles via externe status-JSON zijn niet opgenomen: browsers kunnen die door CORS blokkeren.
- HTTP-streams kunnen door browsers worden geblokkeerd wanneer de website via HTTPS wordt geopend. HTTPS-streams hebben de voorkeur.

## Gegevens
De JSON bevat 37 uitzendingen. In de Floot-database stonden op het moment van export geen regels in `radio_checks`; er was dus geen streamcontrolehistorie om mee te nemen.
