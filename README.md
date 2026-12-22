# Cristiano Etzo Store — ZimaOS

Catalogo personale di applicazioni per ZimaOS App Store V2.

## Applicazioni

- **ExemplaLabEdu** — gestionale per agenzie formative.
- **ExemplaLabEdu AI** — gestionale per agenzie formative che usa un server PostgreSQL già presente su ZimaOS (container `postgresql`, rete `postgresql_default`) e una configurazione iniziale guidata.
- **Riepiloghi SIMI** — riepiloghi di ore, trasferte e costi del personale.
- **Simi Is Back OMV** — edizione per OpenMediaVault.
- **Conto** (prima ContaGest) — gestionale di contabilità didattico per i corsi di formazione, con PostgreSQL incluso (porta 18084).

## Pubblicazione

Il workflow GitHub Actions `.github/workflows/build-store.yml` genera il catalogo e lo pubblica su GitHub Pages.

URL pubblico: https://cristianoetzo.github.io/Cristiano-Etzo-store/

Il repository e il catalogo GitHub Pages sono pubblici. Non inserire credenziali, chiavi, backup o dati personali. I dati delle applicazioni rimangono nei volumi persistenti del dispositivo ZimaOS.

Le immagini Docker sono pubblicate separatamente su GitHub Container Registry (GHCR). Il workflow del catalogo pubblica soltanto i metadati e i file dell'App Store, non ricostruisce le immagini applicative.

## Prima installazione — ExemplaLabEdu AI

1. Su ZimaOS deve essere già installato PostgreSQL, con il container `postgresql` collegato alla rete Docker `postgresql_default`. Senza questa rete l'installazione si interrompe.
2. Installare l'app dallo Store e aprire `http://IP_ZIMAOS:18083`.
3. Il wizard chiede un **codice di installazione monouso**: si legge nei log del container `exemplalabedu-ai` (riga "Codice di installazione: …", visibile in ZimaOS dai log dell'app o con `docker logs exemplalabedu-ai`).
4. Inserire la password dell'utente amministratore di PostgreSQL: il wizard crea il database `exemplalabedu` e il ruolo `exemplalabedu_app` con una password generata, poi salva la connessione in `/app/data/database.env`.
5. Creare il primo utente amministratore del gestionale.

Gli aggiornamenti mantengono i dati: il database resta nel server PostgreSQL esterno e i file nel volume `exemplalabedu_ai_data`.

## Sicurezza accesso remoto — ExemplaLabEdu AI

Il Compose dello Store pubblica la porta 18083 in HTTP per consentire l'accesso dalla rete locale e l'apertura dalla scheda applicazione ZimaOS. Questa modalità **non cifra il traffico**: non esporre la porta direttamente su Internet e non completare il wizard iniziale su una rete non fidata, perché vengono inserite credenziali amministrative PostgreSQL.

Per l'accesso remoto:
1. Configurare un reverse proxy HTTPS davanti all'applicazione oppure usare Tailscale Serve con certificato HTTPS.
2. Verificare che l'URL pubblico funzioni in HTTPS prima di modificare i cookie.
3. Impostare `COOKIE_SECURE=1` nell'ambiente del servizio `web` (nel Compose dello Store, sostituire il valore interpolato con `"1"` oppure definire la variabile nel file ambiente supportato dall'installazione).
4. Riavviare il solo servizio applicativo e verificare login, logout e scadenza sessione.

Con `COOKIE_SECURE=1`, i cookie di sessione vengono marcati Secure e il middleware abilita HSTS. Il browser non invierà più il cookie su HTTP: se si imposta il flag prima di predisporre HTTPS, il login tramite HTTP non funzionerà. Lasciare `COOKIE_SECURE=0` solo per accessi HTTP in una LAN isolata/fidata; non è una configurazione sicura per Internet.

La porta host 18083 resta necessaria per l'integrazione con la scheda ZimaOS e per l'accesso LAN. Non è possibile sostituire il protocollo HTTP del manifest con HTTPS senza predisporre un endpoint TLS reale: impostare semplicemente `scheme: https` non abilita TLS nel container.

## Repository applicazioni

- [ExemplaLabEdu](https://github.com/cristianoetzo/ExemplaLabEdu)
- [ExemplaLabEdu AI](https://github.com/cristianoetzo/ExemplaLabEdu_ai)
- [ExemplaLabEdu OMV](https://github.com/cristianoetzo/ExemplaLabEdu_omv)
- [Simi-is-Back-right](https://github.com/cristianoetzo/Simi-is-Back-right)
- [Conto](https://github.com/cristianoetzo/contagest)
