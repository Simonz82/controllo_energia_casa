# ⚡ Controllo Energia Casa

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Simonz82&repository=controllo_energia_casa&category=plugin)

> ## 📦 Già disponibile in HACS
> Questa card fa già parte di **[smart-home-cards](https://github.com/Simonz82/smart-home-cards)**, il repository unico installabile da HACS che raccoglie tutte le mie card per Home Assistant — guida completa (incluso l'editor visuale) direttamente lì, nessun altro repo da aggiungere.
>
> **Preferisci installare questa card da sola, a mano?** Va benissimo: questa guida resta valida e funzionante, segui pure le istruzioni qui sotto.

Una card per **Home Assistant** che controlla l'energia di tutta la casa in un'unica vista: consumo istantaneo, 4 barre dei circuiti che scegli tu, costi per periodo, statistiche, avviso di soglia superata e notifiche (Push, Alexa, Telegram), ognuna con il suo interruttore.

Non richiede altre card: funziona da sola e legge/scrive solo tramite Home Assistant.

| Chiaro | Scuro |
|---|---|
| ![Card chiara](docs/screenshot/front-light.png) | ![Card scura](docs/screenshot/front-dark.png) |

## ✨ Cosa fa

- **Consumo istantaneo** in watt sul display della card e costo di oggi e del mese.
- **4 barre configurabili**: per ognuna scegli da un menu a tendina *quale sensore misurare* e *qual è il valore massimo* (la scala). Se non scegli nulla, la barra non compare.
- **Popup Circuiti**: tutti i tuoi circuiti e dispositivi, ordinati per consumo in tempo reale.
- **Popup Statistiche**: consumi e costi per ora, oggi, settimana, mese, bimestre, anno, con il confronto col periodo precedente, gli ultimi 7 giorni e la media settimanale. Grafico delle ultime 24 ore.
- **Grafico al clic** su ogni barra: le ultime 6 ore del circuito.
- **Soglia di allarme**: quando il consumo supera la soglia (con un ritardo che decidi tu) la card mostra un avviso e parte la notifica.
- **Notifiche separate**: Push sui telefoni, voce su Alexa e messaggio Telegram, ognuna con il suo interruttore (se spegni Telegram, Telegram non parte più). In più le notifiche di consumo giornaliero, mensile e annuale.
- **Due layout a scelta**: classico (foto a sinistra) o centrato (foto al centro in alto, blocco OGGI su due colonne). Si sceglie dalla **prima riga delle Impostazioni**.
- **Impostazioni** raggiungibili dall'ingranaggio della card: layout, soglia, ritardo, fascia oraria, costo del kWh, scale delle barre, interruttori e il reset dei contatori.

| Circuiti | Statistiche |
|---|---|
| ![Circuiti](docs/screenshot/circuiti-light.png) | ![Statistiche](docs/screenshot/statistiche-light.png) |

| Grafico di una barra | Impostazioni |
|---|---|
| ![Grafico](docs/screenshot/barra-light.png) | ![Impostazioni](docs/screenshot/impostazioni-light.png) |

Le stesse schermate in tema scuro si trovano nella cartella [`docs/screenshot`](docs/screenshot).

## 🎛️ Layout classico o centrato

La card è una sola, ma si può mostrare in due modi. La scelta è la **prima riga delle Impostazioni** (l'ingranaggio): un menu a tendina *Classico / Centrato*, e la card cambia subito.

| | Classico | Centrato |
|---|---|---|
| **Chiaro** | ![Classico chiaro](docs/screenshot/layout-classico-light.png) | ![Centrato chiaro](docs/screenshot/layout-centrato-light.png) |
| **Scuro** | ![Classico scuro](docs/screenshot/layout-classico-dark.png) | ![Centrato scuro](docs/screenshot/layout-centrato-dark.png) |

| La riga "Layout" è la prima delle Impostazioni |
|---|
| ![Layout nelle impostazioni](docs/screenshot/impostazioni-light.png) |

Nel layout centrato la colonna di destra (con il *Top consumo*) è più larga, e se il nome del dispositivo è troppo lungo si accorcia il nome, mai i watt. Come si attiva: [Configurazione](docs/configurazione.md#layout).

## 📈 Grafici storici

Un pulsante sulla card apre il **grafico storico** dei circuiti in **24 h · 7 gg · 30 gg · da … a** (date a scelta), adattato a PC e smartphone, con i picchi reali e curve sovrapposte. Guida: [docs/grafici.md](docs/grafici.md).

![Grafico 24 ore](docs/screenshot/grafico-24h-dark.png)

## 🖼️ Tutte le schermate

| Impostazioni (ingranaggio) | Statistiche (barrette) | Circuiti (fulmine) |
|---|---|---|
| ![Impostazioni](docs/screenshot/impostazioni-dark.png) | ![Statistiche](docs/screenshot/statistiche-dark.png) | ![Circuiti](docs/screenshot/circuiti-dark.png) |

I grafici (24 h · 7 gg · 30 gg · da … a) sono in [docs/grafici.md](docs/grafici.md). Tutte le schermate esistono anche in tema chiaro (`docs/screenshot/*-light.png`).

## 🚀 Metodo veloce: usa il mio package originale

Il repository contiene **il mio package vero**, quello che uso a casa, ripulito solo dei dati privati: [`packages/controllo_energia_casa.yaml`](packages/controllo_energia_casa.yaml). Crea da solo tutti i contatori, i costi, gli interruttori, le notifiche e i menu delle barre, con gli stessi nomi che usa la card.

1. Con HACS / Marketplace: clicca il pulsante per aprire il repository (da Home Assistant 2026.11 HACS e' il **Marketplace** integrato, in Impostazioni > Marketplace; a mano: Repository personalizzati > URL > tipo Dashboard).

   [![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Simonz82&repository=controllo_energia_casa&category=plugin)

    Senza HACS: copia `controllo-energia-casa.js` in `/config/www/` e aggiungilo alle risorse della dashboard.
2. Copia `packages/controllo_energia_casa.yaml` in `/config/packages/`.
3. **Cambia 4 cose** dentro il package (le trovi in testa al file): il tuo sensore di potenza totale, gli speaker Alexa, i telefoni e gli ID Telegram.
4. Riavvia Home Assistant e incolla la card di esempio.

Tutta la procedura, passo per passo: **[docs/installazione.md](docs/installazione.md)**.

## 📚 Guida

- [Grafici 24 h · 7 gg · 30 gg · da … a](docs/grafici.md)

| Pagina | Contenuto |
|---|---|
| [Installazione](docs/installazione.md) | File, risorse, package, primo avvio e cosa impostare |
| [Configurazione della card](docs/configurazione.md) | Tutti i parametri, con un esempio completo |
| [Barre e scale](docs/barre-e-scale.md) | Menu a tendina delle entità, scala massima, barre nascoste |
| [Impostazioni](docs/impostazioni.md) | Il popup dell'ingranaggio: versione nativa e versione con `browser_mod` |
| [Notifiche e soglia](docs/notifiche.md) | Push, Alexa, Telegram, fascia oraria, consumi giornalieri/mensili/annuali |

## 🧩 Requisiti

- Home Assistant recente (la card è un modulo JavaScript, nessuna dipendenza).
- Un sensore che misura la **potenza totale della casa in watt**.
- Opzionale: `browser_mod` (solo per il popup Impostazioni "classico"), l'integrazione Telegram, Alexa Media Player, l'app Companion.

---

## ☕ Vuoi darmi una mano?

Il contenuto di questa pagina è completamente gratuito e lo scopo non è certamente fare soldi. Se vuoi darmi una mano per le spese e il tempo perso, ecco alcuni modi:

| | |
|---|---|
| [![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/C0C713VTGJ) | Offrimi un caffè su Ko-fi |
| [![PayPal](https://github.com/Simonz82/shared-assets/blob/main/paypal.svg)](https://www.paypal.com/paypalme/simongmail) | Una donazione libera su PayPal |
| [![Amazon](https://github.com/Simonz82/shared-assets/blob/main/Amazon_logo.png)](https://amzn.to/3XWWTgz) | Fai i tuoi acquisti Amazon partendo da questo link |

**Canali Telegram:**

| | |
|---|---|
| [![Home_Assistant_News](https://github.com/Simonz82/shared-assets/blob/main/home_assistant_news.jpg)](https://t.me/Home_Assistant_News) | Notizie dedicate a Home Assistant |
| [![Offerte Domotica](https://github.com/Simonz82/shared-assets/blob/main/offerte_domotica.jpg)](https://t.me/offerte_domotica_ita) | Offerte sui prodotti di domotica |

---

Sviluppato e curato da [Simonz82](https://t.me/Simonz82) · © 2026
