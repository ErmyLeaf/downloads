# ErmyLeaf — download ufficiali / official downloads

**Leggi. Scrivi. Impara.** · **Read. Write. Learn.**

Questo repository raccoglie le informazioni sui **pacchetti di installazione** di ErmyLeaf, l'app di
studio per leggere e annotare PDF, scrivere, creare flashcard e quiz: licenza, sicurezza e istruzioni
per verificare i file. Il codice sorgente non è pubblico.
This repository holds the information about the **installation packages** of ErmyLeaf: licence,
security and how to verify the files. The source code is not public.

Sito ufficiale / Official website: https://ermyleaf.com
Contatto / Contact: contact@ermyleaf.com

## Download temporaneamente sospesi / Downloads temporarily paused

**Download temporaneamente sospesi.** I download di ErmyLeaf sono temporaneamente sospesi mentre
completiamo alcune verifiche tecniche e di conformità. Chi ha già installato l'app può continuare a
usarla: i documenti restano sul dispositivo. Aggiornamenti e assistenza: https://ermyleaf.com

**Downloads temporarily paused.** ErmyLeaf downloads are temporarily paused while we complete some
technical and compliance checks. If you already have the app you can keep using it: your documents
stay on your device. Updates and support: https://ermyleaf.com/en/

Gli unici canali ufficiali sono questo repository e il sito: non usare copie di ErmyLeaf pubblicate
altrove. / The only official channels are this repository and the website: do not use copies of
ErmyLeaf published elsewhere.

## Verificare un file già scaricato / Verify a file you already have

1. Impronte / Checksums: confronta l'impronta SHA-256 del tuo file con l'elenco della sua versione,
   qui sotto. / Compare the SHA-256 of your file with the list of its version, below.

   ```bash
   sha256sum ErmyLeaf.apk                             # Linux
   shasum -a 256 ErmyLeaf-macOS.dmg                   # macOS
   Get-FileHash .\ErmyLeaf-Windows-Setup.exe          # Windows (PowerShell)
   ```

2. Firma dello sviluppatore sulle impronte / Developer signature on the checksums: salva i due testi
   della versione come `SHA256SUMS.txt` e `SHA256SUMS.txt.sig` (chiave pubblica in
   [`allowed_signers`](allowed_signers)). / Save the two texts of the version under those names.

   `ermyleaf@gmail.com` è il nome registrato nella chiave di firma, non il contatto. / It is the name recorded in the
   signing key, not the contact address.

   ```bash
   ssh-keygen -Y verify -f allowed_signers -I ermyleaf@gmail.com -n file -s SHA256SUMS.txt.sig < SHA256SUMS.txt
   ```

3. Android: l'impronta SHA-256 del certificato di firma è sempre
   `E2:7A:0C:7A:30:6D:5D:40:88:63:AB:33:AF:14:6C:1E:D0:2B:EB:3C:B2:44:79:2C:BD:EB:52:7C:34:75:CC:D2`.

### ErmyLeaf 1.12.4

`SHA256SUMS.txt`

```text
52b61fd4f91e379bad6c4cd06d3ee179322895597bf66369e13f30cc9fab6bd1  ErmyLeaf-Windows-Portable.zip
7538ecaff5e629c9ea334eebf79878cea723d01dc95e64e0c1cc43a0d5712e9b  ErmyLeaf-Windows-Setup.exe
f28b5ff9af5e01dbf7885ad4c2769803a415761cdf39161320fec451f073557b  ErmyLeaf-macOS.dmg
0cc11bb27976473b16145d7a57277ee24a0c004ae8abdc058b9e18d3303e063d  ErmyLeaf.apk
```

`SHA256SUMS.txt.sig`

```text
-----BEGIN SSH SIGNATURE-----
U1NIU0lHAAAAAQAAADMAAAALc3NoLWVkMjU1MTkAAAAgTHy4++D/E1MUyKpdkGlkeFAaww
evHLPfdS2hA1+JxRMAAAAEZmlsZQAAAAAAAAAGc2hhNTEyAAAAUwAAAAtzc2gtZWQyNTUx
OQAAAECGn3ozFiYdsmDDFJzZUDvkzmE4Gz9l9wU7LgbtEqVcfDxC17xKVSSsiOItnbsbfV
t1sdDrxuK2u36CPkmxmF4B
-----END SSH SIGNATURE-----
```

### ErmyLeaf 1.12.2

`SHA256SUMS.txt`

```text
af8f49aa970f6530955152024a1a54954d3a856e7f1a1c481274cafceb0803b2  ErmyLeaf-Windows-Portable.zip
0b1365792fc4b362290dc250a732dd7e1ea82fa9a416f2d83ca140dbda595571  ErmyLeaf-Windows-Setup.exe
9aec4c64aa84fb35bb7f0fcd6e7748609134a2ee55e58c94f690efc655f50615  ErmyLeaf-macOS.dmg
07a5f3d8533d967acf24dca35622b256799cf570d812a65ff97dd549a69ef1f5  ErmyLeaf.apk
```

`SHA256SUMS.txt.sig`

```text
-----BEGIN SSH SIGNATURE-----
U1NIU0lHAAAAAQAAADMAAAALc3NoLWVkMjU1MTkAAAAgTHy4++D/E1MUyKpdkGlkeFAaww
evHLPfdS2hA1+JxRMAAAAEZmlsZQAAAAAAAAAGc2hhNTEyAAAAUwAAAAtzc2gtZWQyNTUx
OQAAAEC4AcOgXKZv9XYkxD17M841UHMfAU0FsxK4wo3hkyoowV7ycVMa1M5ku0JZg1g25q
cUDd4N10+Rd698JUEILJgL
-----END SSH SIGNATURE-----
```

## Licenza / Licence

ErmyLeaf è software **proprietario**, distribuito gratuitamente con licenza d'uso personale: vedi
[LICENSE.md](LICENSE.md) e i Termini d'uso sul sito. È vietato ridistribuire i pacchetti su altri
siti o store. / ErmyLeaf is **proprietary** software, free of charge under a personal licence; do not
redistribute the packages.

Sicurezza / Security: [SECURITY.md](SECURITY.md) · © 2026 Gabriele Vella
