# Cryptara

[English](README.md) | **Hrvatski**

Desktop aplikacija (Java, Swing) za kriptiranje, dekriptiranje, izračun sažetka i digitalno potpisivanje datoteka. Projektni zadatak iz kolegija *Napredni operacijski sustavi*. Kriptografija dolazi isključivo iz standardne Java biblioteke, bez vanjskih biblioteka.

> Sučelje je na engleskom jeziku. Nazivi gumba i polja u ovim uputama navedeni su kako se prikazuju u aplikaciji.

## Pokretanje

Potreban je **JDK 24 ili noviji** (razvijeno na JDK 25), jer su ML-KEM i ML-DSA u standardnoj biblioteci tek od verzije 24. Maven nije potreban.

Iz korijenske mape projekta (ona koja sadrži `src/` i `primjeri/`):

```
javac -d out -sourcepath src src/cryptara/Main.java
java -cp out cryptara.Main
```

Može i iz IDE-a (VS Code, IntelliJ, Eclipse): pokrenuti `main` u `src/cryptara/Main.java` s JDK-om 24+.

Zadana mapa ključeva `keys` je relativna putanja, pa ovisi o mapi iz koje je aplikacija pokrenuta. Pokrećite je iz korijena projekta ili upišite punu putanju u polje *Keys folder*.

## Implementacija

Aplikacija ima pet kartica. Sve izlazne datoteke zapisuju se u mapu ulazne datoteke, a ako već postoje, aplikacija traži potvrdu prepisivanja.

| Kartica | Funkcija | Algoritam | Izlazna datoteka |
|---|---|---|---|
| **Keys** | generiranje i spremanje ključeva | AES-256, RSA-3072 (dva para), ML-KEM-768, ML-DSA-65 | `tajni_kljuc.txt`, `javni_kljuc.txt`, `privatni_kljuc.txt` |
| **Symmetric** | kriptiranje, dekriptiranje | AES-256-GCM | `<ime>.aes`, `decrypted_<ime>` |
| **Asymmetric** | kriptiranje, dekriptiranje | RSA-OAEP 3072 ili ML-KEM-768 (post-kvantni) | `<ime>.rsa` ili `<ime>.kem`, `decrypted_<ime>` |
| **Hash** | izračun i provjera sažetka | SHA-256 | `<ime>.sha256` |
| **Signature** | potpisivanje i provjera potpisa | RSA-PSS 3072 ili ML-DSA-65 (post-kvantni) | `<ime>.rsa.sig` ili `<ime>.mldsa.sig` |

**Ključevi.** Tri datoteke s retcima `OZNAKA=Base64` (javni X.509, privatni PKCS#8). `tajni_kljuc.txt` sadrži AES ključ, a `javni_kljuc.txt` i `privatni_kljuc.txt` po četiri ključa: `RSA-OAEP`, `ML-KEM-768`, `RSA-PSS`, `ML-DSA-65`. RSA za kriptiranje i RSA za potpis su dva zasebna para.

**Simetrično.** AES-GCM, slučajni IV od 12 B ispred šifrata, oznaka 128 bita. Format: `[IV][šifrat][oznaka]`. Pogrešan ključ ili promjena šifrata otkriva se provjerom oznake.

**Asimetrično** je digitalna omotnica: datoteka se kriptira AES-256-GCM-om, a ključ štiti RSA-OAEP (SHA-256, MGF1-SHA-256) odnosno ML-KEM-768 (`javax.crypto.KEM`, zajednička tajna od 32 B je AES ključ). Format: `[duljina N, 4 B][ključni materijal][AES-GCM podaci]`, gdje je ključni materijal 384 B (RSA) ili 1088 B (ML-KEM).

**Sažetak.** SHA-256, datoteka se čita u dijelovima. Datoteka sažetka: `<hex>  <ime datoteke>`.

**Potpis.** RSASSA-PSS (SHA-256, MGF1-SHA-256, sol 32 B) i ML-DSA-65. Datoteka potpisa ima jedan redak `OZNAKA=Base64`. Pri provjeri se potpis ponovno učitava iz datoteke, a originalna datoteka s diska. Promjena originala ili datoteke potpisa daje `NOT VALID` (oštećen format potpisa daje poruku da je datoteka potpisa oštećena).

Digitalni pečat (potpisana omotnica) dobiva se potpisivanjem `.rsa` ili `.kem` datoteke na kartici Signature.

Ne koriste se DES, RSA ispod 1024 bita, SHA-1 ni MD5.

**Struktura koda:**

```
src/cryptara/
├── Main.java        ulazna točka
├── ui/              Swing prozor i po jedan panel za svaku karticu
├── keys/            KeyGeneration, KeyManager, KeyFiles, KeyLoader
├── symmetric/       SymmetricCrypto, SymmetricFiles
├── asymmetric/      AsymmetricAlgorithm, AsymmetricFiles, RsaOaep, MlKem, Envelope
├── hash/            FileHash
├── signature/       SignatureAlgorithm, FileSigner, SignatureFiles
└── util/            PathChecks
```

## Provedeno testiranje (primjeri)

Testirao sam na datoteci `primjeri/1.txt` koja sadrži `1234567890` (bez novog retka). Rezultate sam spremio u mapu `primjeri/`, a ključeve u zadanu mapu `keys/` u korijenu projekta. Redoslijed:

| # | Kartica | Radnja | Rezultat |
|---|---|---|---|
| 1 | Keys | *Output folder* `keys` (zadano), Generate keys | nastale tri datoteke ključeva |
| 2 | Symmetric | *Keys folder* `keys` (zadano), ulaz `primjeri/1.txt`, Encrypt | `1.txt.aes` (38 B) |
| 3 | Symmetric | ulaz `1.txt.aes`, Decrypt | `decrypted_1.txt` s `1234567890` |
| 4 | Asymmetric | RSA-OAEP, ulaz `1.txt`, Encrypt | `1.txt.rsa` (426 B) |
| 5 | Asymmetric | RSA-OAEP, ulaz `1.txt.rsa`, Decrypt | `decrypted_1.txt` s `1234567890` |
| 6 | Asymmetric | ML-KEM-768, ulaz `1.txt`, Encrypt | `1.txt.kem` (1130 B) |
| 7 | Asymmetric | ML-KEM-768, ulaz `1.txt.kem`, Decrypt | `decrypted_1.txt` s `1234567890` |
| 8 | Hash | ulaz `1.txt`, Compute hash | `1.txt.sha256`: `c775e7b757ede630cd0aa1113bd102661ab38829ca52a6422ab782862f268646` |
| 9 | Hash | Verify hash | `OK` |
| 10 | Signature | RSA-PSS, ulaz `1.txt`, Sign, zatim Verify | `1.txt.rsa.sig`, `VALID` |
| 11 | Signature | ML-DSA-65, ulaz `1.txt`, Sign, zatim Verify | `1.txt.mldsa.sig`, `VALID` |

Detekcija promjene:

| # | Radnja | Rezultat |
|---|---|---|
| 12 | Kopija originala s promijenjenim sadržajem: `primjeri/1_izmijenjen.txt` (`1234567891`). Hash Verify s datotekom sažetka `1.txt.sha256` | `MISMATCH` |
| 13 | Signature Verify za `1_izmijenjen.txt` s datotekom potpisa `1.txt.rsa.sig`, pa s `1.txt.mldsa.sig` | `NOT VALID` |
| 14 | Kopija potpisa s promijenjenim jednim znakom: `primjeri/1_potpis_izmijenjen.rsa.sig`. Signature Verify za `1.txt` s tom datotekom potpisa | `NOT VALID` |

Datoteke iz tablica nalaze se u mapi `primjeri/`, pa se dekriptiranje i provjera mogu ponoviti bez ponovnog kriptiranja. Dovoljno je odabrati ulaznu datoteku iz `primjeri/`, a *Keys folder* ostaje zadani `keys`.

**Vlastita datoteka.** Isto se može isprobati s bilo kojom drugom datotekom: odaberite je u polju *Input file*, a ključevi iz mape `keys/` rade bez ikakve promjene. Izlazne datoteke nastaju pokraj odabrane datoteke. Ako se ključevi ponovno generiraju u `keys/`, datoteke iz `primjeri/` više se ne mogu dekriptirati ni provjeriti, pa je za to bolje odabrati drugu mapu u polju *Output folder*. Ključevi u `keys/` generirani su za ovo testiranje i ne koriste se ni za što drugo.

## Napomene

- Privatni i tajni ključ spremaju se kao Base64 tekst bez lozinke.
- Kriptiranje i dekriptiranje učitavaju cijelu datoteku u memoriju. Sažetak i potpis čitaju datoteku u dijelovima.
- Ponovno generiranje ključeva zamjenjuje sve tri datoteke, pa se ranije kriptirane datoteke i potpisi više ne mogu dekriptirati odnosno provjeriti.

## Licenca

[MIT](LICENSE). © 2026 Jakov Kordić.