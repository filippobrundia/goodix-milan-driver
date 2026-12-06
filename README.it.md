# goodix-milan-driver (ASUS UX370UAR / Chip ID `0x2208xx`)

*[English](README.md)*

Fork di [enBeg-Code/goodix-milan-driver](https://github.com/enBeg-Code/goodix-milan-driver)
che aggiunge il supporto al sensore di impronte SPI **Goodix GXFP3200** con **ID chip `0x2208xx`**
(testato su `0x002208a4`, **176 × 54 pixel**, Goodix Milan Type 2) montato su
**ASUS ZenBook Flip S UX370UAR / Q325UAR** (serie UX370), che finora funzionava solo su Windows.

> **Supporta automaticamente entrambe le varianti Milan:**
> - **Chip ID `0x2202xx`** (108 × 88, es. ASUSPRO P5440FA / ExpertBook P5440)
> - **Chip ID `0x2208xx`** (176 × 54, es. ASUS ZenBook Flip S UX370UAR / Q325UAR)

È un driver per [libfprint](https://fprint.freedesktop.org/), caricato come modulo TOD dalla
libfprint di Ubuntu / Linux Mint: tutto lo stack standard funziona senza modifiche (`fprintd`,
login `lightdm` / GDM, blocco schermo `cinnamon-screensaver` / GNOME, Polkit e `sudo` tramite
`pam_fprintd`).

> **Stato: sperimentale.** Provato e funzionante su **ASUS ZenBook Flip S UX370UAR** con
> **Linux Mint 22.3 (base Ubuntu 24.04)**, kernel `7.0.0-44-generic` (HWE) e `libfprint-2-tod1`.
> Segnalazioni da altri portatili UX370 / `0x2208xx` sono benvenute.

## Hardware supportato

Per sapere se il tuo portatile ha questo sensore:

```bash
ls /sys/bus/spi/devices/ | grep GXFP3200
```

Questo fork è dedicato al **Chip ID `0x2208xx` (`176 × 54`)** e risolve le particolarità
hardware dell'ASUS UX370UAR:

- **Regola udev con wildcard**: intercetta `acpi:GXFP3200:*` (l'UX370UAR espone `acpi:GXFP3200:GXFP3200:`).
- **Reset hardware via GPIO**: il BIOS dell'UX370UAR avvia il sensore tenuto in reset sul pin
  `GPP_F10` (linea `130` su `INT344B:00`); il driver esegue l'impulso di reset all'apertura e
  installa un drop-in systemd (`/etc/systemd/system/fprintd.service.d/10-goodixmilan-gpio.conf`)
  che concede a `fprintd` l'accesso a `char-gpiochip`.
- **Protocollo Milan Type 2 (`0x2208`)**: sequenza di abilitazione post-reset, lettura della
  calibrazione OTP di fabbrica a 32 byte (`0x005C`), tabelle registri `0x2208` e decodifica
  `176 × 102` (82 byte attivi/riga, 54 px/riga) + trasposizione a `176 × 54` con verifica
  CRC-32/MPEG-2.

## Installazione (Ubuntu / Linux Mint / Debian con libfprint TOD)

```bash
git clone https://github.com/filippobrundia/goodix-milan-driver.git
cd goodix-milan-driver
sudo ./install.sh --pam-retries
```

Lo script installa le dipendenze (`build-essential`, `pkg-config`, `libfprint-2-tod-dev`,
`fprintd`, `libpam-fprintd`), compila e installa il modulo TOD, installa la regola udev
`spidev` e il drop-in systemd per il GPIO, riavvia `fprintd` e attiva l'autenticazione con
impronta in PAM (con 3 tentativi prima del fallback alla password usando `--pam-retries`).

Poi registra una o più dita (usare `sudo` evita conflitti Polkit mentre PAM con impronta è attivo):

```bash
sudo fprintd-enroll -f right-index-finger "$USER"   # 12 appoggi, spostando leggermente il dito
sudo fprintd-enroll -f left-index-finger "$USER"    # secondo dito opzionale
fprintd-verify
```

Per cancellare tutte le impronte e ricominciare da capo:

```bash
sudo fprintd-delete "$USER"
```

Le distribuzioni la cui libfprint non supporta i moduli TOD (per esempio Fedora e Arch)
richiedono di compilare il driver dentro libfprint: per ora non è disponibile.

## Disinstallazione

```
sudo ./uninstall.sh
```

Le impronte registrate restano in `/var/lib/fprint` finché non le cancelli con
`fprintd-delete <utente>`.

## Come funziona

- **Protocollo**: semplici letture e scritture di registri via SPI; un'immagine si acquisisce
  con una breve sequenza di comandi e si legge da una coda a blocchi di 4 KiB, quindi basta
  il buffer predefinito di `spidev`. Descrizione completa in [docs/PROTOCOL.md](docs/PROTOCOL.md).
- **Immagini**: 176 × 54 pixel (su `0x2208xx`) a 12 bit; il dito si ottiene come differenza tra
  un frame e un'immagine di riferimento del sensore vuoto, aggiornata ogni volta che il sensore
  è libero.
- **Riconoscimento**: il sensore è troppo piccolo per il riconoscimento a minuzie di libfprint
  (NBIS trova 1-2 minuzie per immagine), quindi il driver ne ha uno proprio
  (`src/gm-match.c`, in C puro): punti caratteristici di tipo ORB con verifica geometrica
  RANSAC. Il modello è fatto di 12 immagini; una verifica richiede circa 0,1 s.
- **Precisione** (una persona, 4 dita, 50 immagini): nessun falso accettato, circa 7-12% di
  falsi rifiuti per appoggio. Servono più dati: vedi *Contribuire*.

## Sicurezza

Lo sblocco con l'impronta è una comodità. Il driver non rileva dita finte e la sua
precisione è stata misurata su pochi dati. La password resta sempre utilizzabile in
alternativa. I modelli delle impronte sono salvati da `fprintd` in `/var/lib/fprint`,
leggibili solo da root.

## Risoluzione dei problemi

- `journalctl -u fprintd -b` mostra i messaggi del driver; per più dettagli:
  `sudo systemctl stop fprintd` e poi `sudo G_MESSAGES_DEBUG=all /usr/libexec/fprintd`.
- `ls /sys/bus/spi/devices/spi-GXFP3200:00/spidev` deve mostrare `spidev0.0` (o simile).
  Se non c'è, riapplica la regola:
  `sudo udevadm trigger --action=add /sys/bus/spi/devices/spi-GXFP3200:00`.
- Un solo programma alla volta può usare il sensore: ferma `fprintd` prima di usare gli strumenti.

## Contribuire

In `tools/` ci sono script Python per provare il sensore, raccogliere immagini e valutare il
riconoscimento (`pip install numpy opencv-python-headless pillow`):

```
sudo systemctl stop fprintd
sudo python3 tools/gmsensor.py                 # ID del chip e un frame
sudo python3 tools/collect.py right-index 20   # raccolta guidata in ./dataset
make libgmmatch.so && python3 tools/eval_matcher.py dataset
```

Le immagini raccolte sono dati biometrici: tienile private e non allegarle a issue o pull
request. Sono invece molto utili i numeri di precisione prodotti da `eval_matcher.py`.

Possibili sviluppi: rilevare il dito con la modalità a interrupt del sensore (FDT) invece del
polling, calibrazione da OTP, supporto ad altri chip Milan, integrazione del driver in
libfprint.

## Progetti correlati

Altri driver della comunità per lo stesso sensore, sviluppati in modo indipendente:

- [bchapoton/goodix-gxfp3200-linux](https://github.com/bchapoton/goodix-gxfp3200-linux):
  provato sull'ASUSPRO P5440FA (Debian 13); ricompila libfprint con il driver e la installa in
  `/usr/local`, riconoscimento basato su SIFT, reimposta il sensore tramite il suo GPIO dopo
  la sospensione.
- [guillermodoghel/goodix-gxfp3200-linux](https://github.com/guillermodoghel/goodix-gxfp3200-linux):
  provato sull'ASUS ZenBook 13 UX331F (Arch); driver `goodixspi` con riconoscimento a
  correlazione, sostituisce la libfprint di sistema.

Questo progetto si distingue soprattutto perché è un modulo TOD per la libfprint di Ubuntu,
ha un riconoscimento in C senza dipendenze e legge la coda dell'immagine a blocchi, quindi
basta il buffer predefinito di `spidev`. Scegli quello adatto al tuo sistema; unire gli
sforzi è benvenuto.

## Riconoscimenti

- **Driver originale e matcher**: sviluppati da **enBeg** ([enBeg-Code/goodix-milan-driver](https://github.com/enBeg-Code/goodix-milan-driver))
  con l'aiuto di **[Claude](https://www.anthropic.com/claude)** (Anthropic).
- **Porting ASUS UX370UAR / Chip ID `0x2208xx` (`176 × 54`)**: test hardware di **Filippo**
  (`filippobrundia`), con analisi ACPI/protocollo e adattamento del driver assistiti da
  **Antigravity** (Google DeepMind). Lo dichiariamo apertamente perché chi usa o esamina il
  progetto sappia come è stato realizzato; come per qualsiasi driver, rivedilo prima di fidarti.

## Ha funzionato sul tuo portatile?

Se questo driver ti ha permesso di usare finalmente il lettore di impronte su Linux:

- Lascia una **⭐ Stella (Star)** al repository così sarà più facile da trovare anche per altri utenti ASUS ZenBook / Goodix `GXFP3200`.
- Lascia un saluto o segnala il tuo modello di portatile e distribuzione in [Issues](https://github.com/filippobrundia/goodix-milan-driver/issues) o [Discussions](https://github.com/filippobrundia/goodix-milan-driver/discussions): sapere che è stato utile fa sempre piacere!

## Sostieni il progetto originale

Se questo driver ti è utile, puoi sostenere il progetto con una donazione:

[![Dona con PayPal](https://img.shields.io/badge/Dona-PayPal-blue.svg)](https://paypal.me/enbeg)

Le donazioni sono del tutto libere e non comportano alcun obbligo per nessuna delle due
parti: non danno diritto ad assistenza, nuove funzioni o garanzie. Il driver è e resterà
gratuito.

## Note legali

Questo progetto non è affiliato, autorizzato né approvato da Goodix o ASUS. Il nome "Goodix"
è usato solo per identificare l'hardware. Il protocollo è stato ricavato osservando il
comportamento del dispositivo e del driver Windows al solo scopo di ottenere
l'interoperabilità (direttiva UE 2009/24/CE, art. 6). Il repository non contiene codice,
firmware o file binari dei produttori.

## Licenza

[LGPL-2.1-or-later](LICENSE), la stessa licenza di libfprint.
