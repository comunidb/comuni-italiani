**Italiano** · [English](#english)

# Comuni italiani: Anteprima Gratis, i 20 capoluoghi di regione

I **20 comuni capoluogo di regione** con i dati di ogni piano di [comunidb](https://comunidb.it): **una cartella per
ogni piano**, ciascuna il file di quel piano (CAP, PEC, codici ISTAT, catastali e fiscali, e nei piani superiori
popolazione, coordinate, frazioni e le altre colonne) solo per questi comuni, senza lo storico e le differenze tra aggiornamenti di Aggiornato Pro. Così vedi i dati reali prima di comprare.

Edizione del **6 dicembre 2026**. L'edizione è fissa: si rifà il 1° gennaio di ogni anno e quando un piano guadagna una
colonna.

**Tutta Italia (7.894 comuni) in CSV, Excel (XLSX), JSON e SQL: [comunidb.it/database-comuni-italiani](https://comunidb.it/database-comuni-italiani) · [English: comunidb.it/en](https://comunidb.it/en/).**

## Cartelle

| Cartella | Piano | Colonne della tabella `comuni` | Prezzo del file completo |
|---|---|---|---|
| `base/` | Base | 18 | 19 euro, una tantum |
| `aggiornato/` | Aggiornato | 61 | 39 euro all'anno |
| `aggiornato-pro/` | Aggiornato Pro | 102 | 79 euro all'anno |

Ogni cartella ha i file nei formati del suo piano (CSV, JSON, Excel e SQL; in Aggiornato Pro anche i confini GeoJSON)
e `GUIDA-E-LICENZE.txt` con il significato di ogni colonna, le fonti e le licenze (`GUIDE-AND-LICENSES.txt` in inglese).
`GUIDA-E-LICENZE.txt` (e `GUIDE-AND-LICENSES.txt` in inglese), qui nella cartella principale, elenca per piano le colonne
che aggiunge.

I CSV sono in UTF-8 con BOM (si aprono correttamente in Excel), separati da virgola. I codici (ISTAT, CAP, provincia,
regione) sono testo: mantengono gli zeri iniziali. Le schede di ogni comune e di ogni CAP si consultano gratis su
[comunidb.it](https://comunidb.it).

## Fonti e licenze

- **ISTAT**, **IndicePA** (AgID), Protezione Civile, ISPRA, MEF, Ministero dell'Interno e le altre fonti ufficiali:
  CC BY 4.0 o IODL 2.0, indicate in `GUIDA-E-LICENZE.txt` di ogni cartella; il reddito imponibile medio del MEF
  (Aggiornato Pro) è CC BY 3.0 IT.
- **OpenStreetMap**: CAP dei comuni con più CAP. © OpenStreetMap contributors, ODbL 1.0: la tabella `cap` resta sotto ODbL
  e si può ridistribuire alle sue condizioni.

I dati sono forniti così come sono, senza garanzia di completezza o esattezza. Lo stesso file è su GitHub, Hugging Face e
Kaggle (`comunidb/comuni-italiani`).

## English

**Free preview of Italian municipal data: the 20 regional capitals, one folder per plan.**

Each folder is the file of a [comunidb](https://comunidb.it/en/) plan (postal codes, PEC, ISTAT, cadastral and tax
codes, and in the higher plans population, coordinates, frazioni and more columns), for these municipalities only and without the history and release diffs of Aggiornato Pro, so you
see real data before you buy.

Edition of **6 December 2026**, fixed: rebuilt on 1 January of every year and whenever a plan gains a column.

**All of Italy (7,894 municipalities) in CSV, Excel (XLSX), JSON and SQL: [comunidb.it/en](https://comunidb.it/en/).**

### Folders

| Folder | Plan | Columns of the `comuni` table | Price of the full file |
|---|---|---|---|
| `base/` | Base | 18 | 19 euro, one-off |
| `aggiornato/` | Aggiornato | 61 | 39 euro a year |
| `aggiornato-pro/` | Aggiornato Pro | 102 | 79 euro a year |

Every folder holds the files in its plan's formats (CSV, JSON, Excel and SQL; Aggiornato Pro adds GeoJSON boundaries)
and `GUIDE-AND-LICENSES.txt`, describing every column in English and giving the sources and licences in full (the Italian
`GUIDA-E-LICENZE.txt` prevails in case of any difference). At the top, `GUIDE-AND-LICENSES.txt` lists the columns each plan
adds. CSV files are UTF-8
with a BOM and comma-separated; codes (ISTAT, postal code, province, region) are text and keep their leading zeros.
Column names are Italian.

### Sources and licences

- **ISTAT**, **IndicePA** (AgID), Protezione Civile, ISPRA, MEF, the Ministry of the Interior and other official sources:
  CC BY 4.0 or IODL 2.0, listed in each folder's `GUIDE-AND-LICENSES.txt`; the MEF average taxable income (Aggiornato Pro)
  is CC BY 3.0 IT.
- **OpenStreetMap**: postal codes of the municipalities with several. © OpenStreetMap contributors, ODbL 1.0: the `cap`
  table stays under the ODbL and may be redistributed on its terms.

Provided as is, without warranty of completeness or accuracy. The same file is on GitHub, Hugging Face and Kaggle
(`comunidb/comuni-italiani`).
