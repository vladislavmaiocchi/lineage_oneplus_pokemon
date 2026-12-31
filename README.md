# LineageOS 24.0 per OnePlus 16 (PYB110)

![LineageOS 24.0, OnePlus 16 PYB110, Android 17](banner.png)

**[⬇️ Download](https://github.com/vladislavmaiocchi/lineage_oneplus_pokemon/releases)**

[Italiano](#-italiano-installare-lineageos-240-sul-oneplus-16) · [English](#-english-installing-lineageos-240-on-the-oneplus-16)

# 🇮🇹 Italiano: installare LineageOS 24.0 sul OnePlus 16

> **Provata il 31/12/2026 su un solo telefono**, seguendo questa guida dall'inizio alla fine: salvataggio
> di ColorOS, installazione, app Google, primo avvio. Provato anche il ritorno a ColorOS. Restano
> non provati lo slot A e i telefoni diversi da quello di sviluppo.

## Prima di iniziare
- **Telefono:** solo OnePlus 16 **PYB110**. Gli altri modelli vengono rifiutati.
- **Firmware:** ColorOS **PYB110_17.0.2.301** sullo slot in uso, avviata almeno una volta dopo
  l'ultimo aggiornamento. La ROM usa modem, kernel, fotocamera e touch di quel firmware. Con
  un'altra versione l'installazione si ferma senza scrivere niente.
- **Bootloader:** sbloccato. Lo sblocco cancella il telefono.
- **Computer:** `adb` e `fastboot` aggiornati (platform-tools di Google), Python 3 e 25 GB liberi per
  la copia di ColorOS. Vanno bene Windows, macOS e Linux.
- **Tutto quello che c'è sul telefono verrà cancellato.** Salva altrove foto, chat e codici 2FA.

**Con questa ROM installata non fare mai queste cose:** ribloccare il bootloader, installare un
aggiornamento ColorOS, cancellare `persist` (contiene la calibrazione del tuo telefono e nessuno
può dartene un'altra).

Servono due file della stessa release: `vendor_boot.img` (la recovery) e
`lineage-24.0-…-pokemon.zip`. Confronta il loro SHA-256 con quello pubblicato.

Per poter tornare indietro servono anche:
- [`coloros.py`](https://github.com/vladislavmaiocchi/lineage_oneplus_pokemon/releases), lo strumento che salva e rimette ColorOS;
- la `vendor_boot.img` **originale**, estratta dal pacchetto completo della 17.0.2.301 (per esempio
  con `payload-dumper-go`). Mettila in una cartella a parte: ha lo stesso nome della nostra.

## Installazione da ColorOS
1. **Bootloader:** `adb reboot bootloader`, poi controlla:
   ```
   fastboot getvar unlocked        # deve dire yes
   fastboot getvar current-slot    # a oppure b
   ```
2. **Recovery**, sullo slot in uso:
   ```
   fastboot flash vendor_boot vendor_boot.img
   fastboot reboot recovery
   ```
   Da qui ColorOS potrebbe non avviarsi più. Se non compare la recovery LineageOS, fermati.
3. **ADB:** nella recovery scegli `Advanced` → `Enable ADB`.
4. **Salva ColorOS**, adesso che è ancora tutta sul telefono:
   ```
   python3 coloros.py backup copia-coloros percorso/della/vendor_boot-originale.img
   ```
   Sono 21 GB. Non continuare se non finisce con `Done`. Tieni una seconda copia su un altro disco
   e non pubblicarla. Su Windows il comando può essere `python` al posto di `python3`.
5. **ROM:** scegli `Apply update` → `Apply from ADB`, poi dal computer:
   ```
   adb sideload lineage-24.0-…-pokemon.zip
   ```
   Aspetta `Installed and verified.` sul telefono. `adb` può fermarsi prima del 100%: è normale.
6. **Formattazione:** `Factory reset` → `Format data/factory reset`. Senza, Android non parte.
7. **App Google, solo se le vuoi** (vedi sotto). Fallo adesso, prima di avviare Android.
8. **Avvio:** `Reboot system now`. La prima volta ci mette qualche minuto.

## App Google
La ROM non ne contiene. Va bene qualsiasi pacchetto per **Android 17, arm64** che stia in 3 GB.

1. Dopo la ROM, **riavvia in recovery** (`Advanced` → `Reboot to recovery`): serve per farle
   vedere le partizioni nuove.
2. `Enable ADB`, `Apply update` → `Apply from ADB`, `adb sideload <pacchetto>.zip`.
3. La recovery avvisa che la firma non è verificata: scegli `Yes`. Il pacchetto non è firmato da
   noi.

Installale **prima del primo avvio**. Se le aggiungi dopo, Gboard, Orologio e Calcolatrice di
Google possono andare in crash. La ROM non è
certificata da Google: alcune app di banche e pagamenti possono non funzionare.

## Aggiornamento
1. Riavvia in recovery, `Enable ADB`, `Apply update` → `Apply from ADB`.
2. `adb sideload lineage-24.0-…-pokemon.zip`
3. Aspetta `Installed and verified.`, poi `Reboot system now`.

I dati restano: **non formattare**. Restano anche le app Google, se il loro pacchetto ha gli
script `addon.d` (NikGapps e MindTheGapps li hanno); la recovery scrive `Add-ons kept`.

**Per cambiare pacchetto Google:** installa `pokemon-forget-addons.zip`, poi la ROM, riavvia in
recovery e installa il pacchetto nuovo. Se è molto diverso, è più sicuro formattare i dati.

## Se qualcosa va storto
| Messaggio o problema | Cosa fare |
|---|---|
| `… is not from PYB110_17.0.2.301` | Firmware sbagliato. Non è stato scritto niente. |
| `a ColorOS update is not finished` | Avvia ColorOS, aspetta qualche minuto e riprova. Non è stato scritto niente. |
| `partitions are mounted` | Riavvia in recovery e riprova. |
| `cannot write …` o `… was not written correctly` | Non avviare Android. Riavvia in recovery e reinstalla lo stesso zip. |
| `… the add-ons are not` | La ROM è a posto. Riavvia in recovery e installa le app Google prima di avviare Android. |
| `sideload` non parte | Prima `Advanced` → `Enable ADB`, poi `Apply from ADB`. |
| Fermo sull'animazione dopo la prima installazione | Probabilmente i dati non sono stati formattati: punto 6. |
| Non si sente in chiamata | Alza il volume durante la chiamata. Auricolare e vivavoce hanno volumi separati. |

## Tornare a ColorOS
Serve la copia fatta al punto 4. **Cancella LineageOS e tutti i dati.**

1. Riavvia in recovery (la nostra) e scegli `Advanced` → `Enable ADB`.
2. Dal computer:
   ```
   python3 coloros.py restore copia-coloros
   ```
   Controlla la copia, il telefono e il firmware, poi chiede di scrivere `YES`. Se il cavo si stacca,
   ripeti il comando: riprende da dove era rimasto. **Non riavviare** finché non dice `ColorOS is back`.
3. Sul telefono, **prima di riavviare:** `Factory reset` → `Format data/factory reset`.
4. `Reboot system now`. Il primo avvio può durare qualche minuto.

Vengono scritti solo il sistema (`super`) e la recovery (`vendor_boot`). Modem, bootloader e
calibrazione non vengono toccati: per questo la copia va bene solo per lo stesso telefono, lo stesso
slot e lo stesso firmware. `python3 coloros.py verify copia-coloros` controlla la copia senza telefono.

**Non usare programmi che installano un firmware completo**, come LiberiFlasher, sopra questa ROM:
scrivono anche modem e bootloader, e con una versione sbagliata il telefono può non accendersi più.

Se `fastbootd` risponde `Download is not allowed on locked devices`, qualcosa sul telefono fa
risultare bloccato il bootloader, per esempio un modulo che nasconde lo sblocco. L'USB funziona. Questa
procedura passa dalla recovery e non ne ha bisogno.

---

# 🇬🇧 English: installing LineageOS 24.0 on the OnePlus 16

> **Tried on 2026-12-31 on one phone only**, following this guide from start to end: saving ColorOS,
> installation, Google apps, first start. Going back to ColorOS was tried too. Slot A and phones
> other than the development one have not been tried.

## Before you start
- **Phone:** OnePlus 16 **PYB110** only. Other models are refused.
- **Firmware:** ColorOS **PYB110_17.0.2.301** on the slot in use, started at least once after its
  last update. The ROM keeps the modem, kernel, camera and touch parts of that firmware. With
  any other version the installer stops before writing.
- **Bootloader:** unlocked. Unlocking erases the phone.
- **Computer:** current `adb` and `fastboot` (Google platform-tools), Python 3 and 25 GB free for the
  copy of ColorOS. Windows, macOS and Linux all work.
- **Everything on the phone will be erased.** Copy photos, chats and two-factor codes elsewhere.

**Never do these with this ROM installed:** lock the bootloader, install a ColorOS update, or
erase `persist` (it holds the calibration of your phone, and nobody can give you another one).

You need two files from the same release: `vendor_boot.img` (the recovery) and
`lineage-24.0-…-pokemon.zip`. Compare their SHA-256 with the published ones.

To be able to go back you also need:
- [`coloros.py`](https://github.com/vladislavmaiocchi/lineage_oneplus_pokemon/releases), the tool that saves ColorOS and puts it back;
- the **stock** `vendor_boot.img`, extracted from the full 17.0.2.301 package (for example with
  `payload-dumper-go`). Keep it in a separate folder: it has the same name as ours.

## Installing from ColorOS
1. **Bootloader:** `adb reboot bootloader`, then check:
   ```
   fastboot getvar unlocked        # must be yes
   fastboot getvar current-slot    # a or b
   ```
2. **Recovery**, on the slot in use:
   ```
   fastboot flash vendor_boot vendor_boot.img
   fastboot reboot recovery
   ```
   ColorOS may no longer start from here on. If the LineageOS recovery does not appear, stop.
3. **ADB:** in recovery choose `Advanced` → `Enable ADB`.
4. **Save ColorOS**, now that all of it is still on the phone:
   ```
   python3 coloros.py backup coloros-copy path/to/the/stock-vendor_boot.img
   ```
   It is 21 GB. Do not go on unless it ends with `Done`. Keep a second copy on another disk and do
   not publish it. On Windows the command may be `python` instead of `python3`.
5. **ROM:** choose `Apply update` → `Apply from ADB`, then on the computer:
   ```
   adb sideload lineage-24.0-…-pokemon.zip
   ```
   Wait for `Installed and verified.` on the phone. `adb` may stop before 100%, that is normal.
6. **Erase:** `Factory reset` → `Format data/factory reset`. Without it Android does not start.
7. **Google apps, only if you want them** (see below). Do it now, before Android starts.
8. **Start:** `Reboot system now`. The first start takes a few minutes.

## Google apps
The ROM has none. Any package for **Android 17, arm64** that fits in 3 GB can be used.

1. After the ROM, **reboot to recovery** (`Advanced` → `Reboot to recovery`), so that recovery
   sees the new partitions.
2. `Enable ADB`, `Apply update` → `Apply from ADB`, `adb sideload <package>.zip`.
3. Recovery says the signature is not verified: choose `Yes`. The package is not signed by us.

Install them **before the first start**. Added later, Gboard and the Google clock and calculator
can crash. The ROM is not certified by Google, so
some bank and payment apps may not work.

## Updating
1. Reboot to recovery, `Enable ADB`, `Apply update` → `Apply from ADB`.
2. `adb sideload lineage-24.0-…-pokemon.zip`
3. Wait for `Installed and verified.`, then `Reboot system now`.

Data stays: **do not format**. Google apps stay too when their package has `addon.d` scripts
(NikGapps and MindTheGapps do); recovery then says `Add-ons kept`.

**To change Google apps:** sideload `pokemon-forget-addons.zip`, then the ROM, reboot to recovery
and install the new package. For a very different package, formatting data is safer.

## If something goes wrong
| Message or problem | What to do |
|---|---|
| `… is not from PYB110_17.0.2.301` | Wrong firmware. Nothing was written. |
| `a ColorOS update is not finished` | Start ColorOS, wait a few minutes, retry. Nothing was written. |
| `partitions are mounted` | Reboot to recovery and retry. |
| `cannot write …` or `… was not written correctly` | Do not start Android. Reboot to recovery and install the same zip again. |
| `… the add-ons are not` | The ROM is fine. Reboot to recovery and install the Google apps before starting Android. |
| `sideload` does not start | `Advanced` → `Enable ADB` first, then `Apply from ADB`. |
| Stuck on the animation after the first install | Data was probably not formatted: step 6. |
| No sound in a call | Raise the volume during the call. Earpiece and speaker have separate volumes. |

## Going back to ColorOS
You need the copy from step 4. **This erases LineageOS and all data.**

1. Reboot to recovery (ours) and choose `Advanced` → `Enable ADB`.
2. On the computer:
   ```
   python3 coloros.py restore coloros-copy
   ```
   It checks the copy, the phone and the firmware, then asks you to type `YES`. If the cable comes
   off, run it again: it goes on from there. **Do not reboot** until it says `ColorOS is back`.
3. On the phone, **before rebooting:** `Factory reset` → `Format data/factory reset`.
4. `Reboot system now`. The first start can take a few minutes.

Only the system (`super`) and the recovery (`vendor_boot`) are written. Modem, bootloader and
calibration are not touched, so the copy is only good for the same phone, slot and firmware.
`python3 coloros.py verify coloros-copy` checks the copy without the phone.

**Do not use programs that install a complete firmware**, such as LiberiFlasher, over this ROM: they
also write the modem and the bootloader, and with the wrong version the phone may never start again.

If `fastbootd` answers `Download is not allowed on locked devices`, something on the phone makes the
bootloader look locked, for example a module that hides the unlock. USB works. This procedure goes
through recovery and does not need it.
