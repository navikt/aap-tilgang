# aap-tilgang
Applikasjon for å sjekke om brukere har tilgang til Kelvin-ressurs.

## Plugin
For integrasjon mot tilgang-tjenesten finnes det en plugin og en http-klient, se [plugin/README.md](plugin/README.md) 

## Komme i gang
Bruker gradle wrapper, så bare klon og kjør `./gradlew build`

### Lokal kjøring
Prosjektet inneholder en run config som kan kjøres av IntelliJ. Burde være synlig under "Run configurations" med navnet
`dev-gcp.run.xml`.

For at det skal kjøre lokalt må du gjøre følgende:
1. Hent secret med [aap-cli/get-secret.sh](https://github.com/navikt/aap-cli): \
   `get-secret` \
2. Start container med redis/valkey: \
   `docker-compose up -d`
4. Kjør `dev-gcp` fra IntelliJ.

Etter dette vil appen kjøre mot dev-gcp fra lokal maskin. 
Her kan du velge om du vil koble deg på gjennom autentisert frontend eller f.eks. gyldig token med cURL e.l.

OBS: Krever at du har `EnvFile`-plugin i IntelliJ.

### TestApp med fast tokenport

`TestApp` bruker port `8088` for API-et. Sett `-Dtilgang.test.texas.port=60372` i **VM options**
i IntelliJ-konfigurasjonen `TestApp tilgang som virker` for å bruke en fast port for tokenserveren (Texas).
Sett `TILGANG_MOCK_OBO_TOKEN_URL=http://127.0.0.1:60372/token` i visningsklientens `.env.local-backend`,
og start begge applikasjonene på nytt.
Uten VM-alternativet velger tokenserveren en ledig port. Hvis den valgte porten er opptatt, feiler oppstarten.


### Github package registry
Miljøvariabelen `GITHUB_TOKEN` må være satt for å hente dependencies fra Github Package Registry.

Den skal være satt til din github personal access token.
Denne opprettes på Github ved å gå til settings -> developer settings. 
Husk `read:packages`-rettighet og enable SSO.


## Unleash

Feature toggle `TilgangsmaskinRaskRobustHttpklient` velger den dedikerte HTTP-klienten for Tilgangsmaskinen.
Når togglen er av eller ukjent, bruker appen den delte HTTP-klienten.
Appen sjekker togglen før hvert utgående kall. Endringer gjelder når Unleash-SDK-en har hentet dem, uten omstart.
Cachede tilgangsbeslutninger gjelder fortsatt.

Appen trenger `NAIS_APP_NAME`, `UNLEASH_SERVER_API_URL` og `UNLEASH_SERVER_API_TOKEN`.
Nais-manifestene henter Unleash-konfigurasjonen fra secret `kelvin-unleash-api-token`, som i Postmottak.
Den lokale `TestApp` bruker `FakeUnleash` med togglen av.

## Henvendelser
Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub

# For NAV-ansatte
Interne henvendelser kan sendes via Slack i kanalen #ytelse-aap-værsågod.
