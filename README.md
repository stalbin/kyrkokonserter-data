# Kyrkokonserter – data

Offentlig datafil för appen Kyrkokonserter: konserter och musikgudstjänster i Svenska kyrkans församlingar, uppdaterad varje natt.

- `konserter.json` – händelserna för de kommande 26 veckorna
- `privacy-policy.md` – appens integritetspolicy

**Källa: Svenska kyrkan**, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Uppgifterna är urval och bearbetning av Svenska kyrkans kalender (urval av konserter och musikgudstjänster, ort och län från församlingsuppgifter). Appen och den här datafilen är fristående och ges inte ut av Svenska kyrkan.

## Arbetsflöden (Actions)
- **Hämta konserter** – varje natt kl. 02:45 (svensk vintertid) och för hand: hämtar kalendern och uppdaterar `konserter.json`.
- **Bygg Android-appen** – för hand: bygger en signerad `app-release.aab` med den senaste datan.

Koden ligger i ett privat repo och hämtas med en läsnyckel. Hemligheter: `CODE_DEPLOY_KEY`, `SVK_CALENDAR_KEY`, `SVK_API_KEY`,
`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
