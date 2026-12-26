# ErmyLeaf — download ufficiali / official downloads

**Leggi. Scrivi. Impara.** · **Read. Write. Learn.**

Questo repository contiene **solo i pacchetti di installazione** di ErmyLeaf, l'app di studio per
leggere e annotare PDF, scrivere, creare flashcard e quiz. Il codice sorgente non è pubblico.
This repository contains **only the installation packages** of ErmyLeaf. The source code is not public.

Sito ufficiale / Official website: https://ermy-anteprima.pages.dev
Contatto / Contact: ermyleaf@gmail.com

## Scaricare / Download

Apri **Releases** e scegli l'ultima versione. / Open **Releases** and pick the latest version.

| Sistema | File |
|---|---|
| Windows 10/11 (64 bit) | `ErmyLeaf-Windows-Setup.exe` (installazione) o `ErmyLeaf-Windows-Portable.zip` (portatile) |
| macOS 12 o successivo | `ErmyLeaf-macOS.dmg` |
| Android 7.0 o successivo | `ErmyLeaf.apk` |

ErmyLeaf è in **Open Beta**: gratuita, senza pubblicità, senza account, funziona offline. Al primo
avvio Windows e macOS possono chiedere una conferma perché i pacchetti desktop non hanno ancora una
firma commerciale: le istruzioni sono nelle FAQ del sito. Scarica ErmyLeaf **solo** da questo
repository o dal sito ufficiale.

## Verificare i file / Verify the files

1. Impronte / Checksums:

   ```bash
   sha256sum -c SHA256SUMS.txt                        # Linux
   shasum -a 256 -c SHA256SUMS.txt                    # macOS
   Get-FileHash .\ErmyLeaf-Windows-Setup.exe          # Windows (PowerShell): confronta con SHA256SUMS.txt
   ```

2. Firma dello sviluppatore sulle impronte / Developer signature on the checksums
   (file `SHA256SUMS.txt.sig`, chiave pubblica in [`allowed_signers`](allowed_signers)):

   ```bash
   ssh-keygen -Y verify -f allowed_signers -I ermyleaf@gmail.com -n file -s SHA256SUMS.txt.sig < SHA256SUMS.txt
   ```

3. Android: l'impronta SHA-256 del certificato di firma è sempre
   `E2:7A:0C:7A:30:6D:5D:40:88:63:AB:33:AF:14:6C:1E:D0:2B:EB:3C:B2:44:79:2C:BD:EB:52:7C:34:75:CC:D2`.

## Licenza / Licence

ErmyLeaf è software **proprietario**, distribuito gratuitamente con licenza d'uso personale: vedi
[LICENSE.md](LICENSE.md) e i Termini d'uso sul sito. È vietato ridistribuire i pacchetti su altri
siti o store. / ErmyLeaf is **proprietary** software, free of charge under a personal licence; do not
redistribute the packages.

Sicurezza / Security: [SECURITY.md](SECURITY.md) · © 2026 Gabriele Vella
