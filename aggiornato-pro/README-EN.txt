COMUNIDB: ITALIAN MUNICIPALITIES DATABASE (AGGIORNATO PRO)

Release of 6 December 2026: 20 municipalities (comuni), 384 municipality/postal code pairs,
20 provinces, 20 regions. https://comunidb.it/en/

The column names and the place names are Italian, as in the official sources. This file says what
each column means. Sources and licences are in ATTRIBUZIONI.txt (Italian); a summary in English is
at the end of this file.


FILES

csv/          one CSV file per table: comuni, cap, province, regioni, frazioni, cap_vie, cap_zone, localita_produttive
json/         the same tables in JSON: each file is an array of objects, one per row
comunidb.xlsx the same tables in Excel, one sheet per table
comunidb.sql  CREATE TABLE and INSERT statements for PostgreSQL, MySQL, MariaDB and SQLite
parquet/      the same tables in Apache Parquet
confini.geojson municipal boundaries (GeoJSON), one feature per municipality

CSV files are UTF-8 with a BOM (they open correctly in Excel) and comma-separated. Every code
(ISTAT, cadastral, postal code, province, region) is text, so leading zeros survive: 015146, 00124.


TABLE comuni: one row per municipality

codice_istat                               ISTAT municipality code (6 digits, text)
comune                                     Municipality name
codice_catastale                           Cadastral (Belfiore) code, as used in the Italian tax code
codice_fiscale                             Tax code of the municipality
sigla_provincia                            Province abbreviation, as written on addresses (MI, VE)
codice_provincia                           ISTAT province code
provincia                                  Province name
codice_regione                             ISTAT region code
regione                                    Region name
ripartizione                               ISTAT geographic area (Nord-ovest, Nord-est, Centro, Sud, Isole)
nuts3                                      NUTS 3 code (Eurostat)
cap                                        Postal codes (CAP): a list in JSON, comma-separated in CSV, Excel and SQL
multi_cap                                  true when the municipality has several postal codes (all in table cap)
pec                                        Certified email address (PEC, from IndicePA)
email                                      Institutional email address
indirizzo                                  Town hall address
cap_sede                                   Postal code of the town hall address
sito_web                                   Municipality website
popolazione                                Resident population on the date in popolazione_data
popolazione_data                           Reference date of popolazione, maschi, femmine, eta_media and quota_65_piu (ISO date)
superficie_kmq                             Area in square kilometres
latitudine                                 Latitude of the municipality's centroid, decimal degrees (WGS84)
longitudine                                Longitude of the municipality's centroid, decimal degrees (WGS84)
patrono                                    Patron saint (Wikidata)
patrono_festa                              Day of the patron saint's feast (empty when the sources give no single date)
maschi                                     Resident males on the date in popolazione_data
femmine                                    Resident females on the date in popolazione_data
eta_media                                  Average age of the residents, in years
quota_65_piu                               Share of the residents aged 65 or more, in percent
popolazione_2022                           Resident population on 1 January 2022 (empty after a merger or boundary change from 2022 on)
altitudine_centro                          Altitude of the main built-up centre, in metres (ISTAT 2021)
residenti_centro_2021                      Residents of the main centre, 2021 census
famiglie_centro_2021                       Households of the main centre, 2021 census
abitazioni_centro_2021                     Dwellings of the main centre, 2021 census
edifici_centro_2021                        Residential buildings of the main centre, 2021 census
residenti_case_sparse_2021                 Residents of the scattered houses (case sparse) outside the centres, 2021 census
famiglie_case_sparse_2021                  Households of the scattered houses, 2021 census
abitazioni_case_sparse_2021                Dwellings of the scattered houses, 2021 census
edifici_case_sparse_2021                   Residential buildings of the scattered houses, 2021 census
prefisso                                   Telephone area code (Wikidata)
capoluogo_provincia                        true when the municipality is a capoluogo (seat) of its province
capoluogo                                  Name of the nearest capoluogo of the municipality's province
distanza_capoluogo_km                      Straight-line distance to that capoluogo in km, rounded, at least 1
comune_litoraneo                           true when ISTAT classifies the municipality as coastal (litoraneo)
zona_altimetrica                           ISTAT altimetric zone: Montagna interna, Montagna litoranea, Collina interna, Collina litoranea or Pianura
degurba                                    Degree of urbanisation (DEGURBA 2021): 1 city, 2 towns and suburbs, 3 rural area
area_interna_snai                          Inner-area class of the national strategy (SNAI 2020): A hub, B hub with inter-municipal ties, C belt, D intermediate, E peripheral, F ultra-peripheral
zona_sismica                               Seismic zone of the municipality (Protezione Civile): 1 highest hazard to 4 lowest, with regional sub-zones such as 2A or 3S as the source writes them
zona_sismica_data                          Date of the Protezione Civile classification the seismic zone comes from
frane_area_p3p4_pct                        Share of the municipality's area in high or very high landslide hazard (P3 and P4), in percent (ISPRA IdroGEO, mapping 2024)
frane_residenti_p3p4_pct                   Share of the residents (2021 census) living in high or very high landslide hazard areas, in percent
alluvioni_area_p2_pct                      Share of the municipality's area in medium flood hazard (P2), in percent (ISPRA IdroGEO, mapping 2020)
alluvioni_residenti_p2_pct                 Share of the residents (2011 census) living in medium flood hazard areas, in percent
alluvioni_area_p3_pct                      Share of the municipality's area in high flood hazard (P3), in percent; empty where ISPRA did not map it
alluvioni_residenti_p3_pct                 Share of the residents (2011 census) living in high flood hazard areas, in percent; empty where ISPRA did not map it
reddito_imponibile_medio                   Average taxable income in euro per taxpayer with a taxable income (MEF, IRPEF returns by municipality)
reddito_anno                               Tax year (anno d'imposta) of the average taxable income
addizionale_irpef_aliquota_effettiva_pct   Effective rate of the municipal IRPEF surcharge due: the amount due over the taxable income it was charged on, in percent with two decimals (MEF, IRPEF returns by municipality); not the rate the municipality decided; empty where the source hides small values
addizionale_irpef_versanti                 Taxpayers the municipal IRPEF surcharge is due from (MEF); empty where the source hides small values
addizionale_irpef_contribuenti             Taxpayers the municipal IRPEF surcharge is counted among, those with a taxable income for the surcharge (MEF); empty where the source hides small values
addizionale_irpef_media_euro               Euro of municipal IRPEF surcharge due on average from each taxpayer it is due from, whole euro (MEF); empty where the source hides small values or nobody owes it
raccolta_differenziata_pct                 Share of the municipal waste collected separately, in percent (ISPRA Catasto rifiuti); empty for municipalities that report together with a union
rifiuti_anno                               Year of the waste figures
stranieri_residenti                        Foreign residents on 1 January (ISTAT, estimate by age and sex)
stranieri_data                             Date the foreign residents are counted at
cittadinanze_principali                    The five largest foreign citizenships among the residents, largest first, each as the citizenship and its number of residents
cittadinanze_data                          Date the residents by citizenship are counted at
nati                                       Live births in the year of the demographic balance
morti                                      Deaths in the year of the demographic balance
bilancio_anno                              Year of the demographic balance, with the note when the figures are provisional
sindaco                                    Name of the mayor in office (Ministero dell'Interno, Anagrafe degli amministratori locali), empty when the comune is run by commissioners
sindaco_data_elezione                      Date of the election of the mayor in office
giunta                                     The members of the giunta (the deputy mayor and the assessori), each as the name and the office, in the order of the source
prossime_elezioni_anno                     Projected year of the next municipal elections: five years after the election of the mayor in office, six for an election from July onward (an early end of the term moves it); empty in Valle d'Aosta, whose comuni vote in an autumn round of their own
amministratori_data                        Date of the Interior ministry file the mayor, giunta and next elections come from
posti_letto                                Beds in all tourist accommodation of the comune (ISTAT, capacity of accommodation establishments); from 2025 private short lets are counted too
esercizi_ricettivi                         Number of tourist accommodation establishments of the comune (ISTAT); from 2025 private short lets are counted too
arrivi                                     Tourist arrivals in the comune's accommodation establishments in the year, residents and non residents (ISTAT); empty where ISTAT does not publish the comune
presenze                                   Nights spent by tourists in the comune's accommodation establishments in the year, residents and non residents (ISTAT); empty where ISTAT does not publish the comune
turismo_anno                               Year of the beds and establishments
arrivi_presenze_anno                       Year of the arrivals and nights, from their own ISTAT file; a release publishes them only when it is the year of turismo_anno
comune_montano                             True when the comune is on the list of comuni montani of DPCM 11 May 2026 n. 121, false for every other comune
comuni_montani_data                        Edition (year and month) of the list of comuni montani
censimento_2001                            Resident population at the 2001 census (21 October 2001), summed over the comuni that form today's comune
censimento_2011                            Resident population at the 2011 census (9 October 2011), summed over the comuni that form today's comune
censimento_2021                            Resident population of the permanent census at the end of 2021, summed over the comuni that form today's comune
zona_climatica                             Climate zone of the comune, A (mildest) to F (coldest), from DPR 412/1993 Allegato A and its amending decrees; empty where the comune has no single row to take: it was formed by a merger or an incorporation and no decree dated after that names it, or it was formed after 1993 and no decree names it
gradi_giorno                               Degree days of the comune (DPR 412/1993). The climate zone usually follows it (up to 600 zone A, up to 900 B, up to 1,400 C, up to 2,100 D, up to 3,000 E, above 3,000 F), but the published zone is the one given: a few comuni are placed in another zone by the Allegato or a decree (Cunico, Vito d'Asio)
riscaldamento                              Heating limits of the climate zone (DPR 74/2013 art. 4): the dates of the heating season and the hours a day, or no limit for zone F
censimento_1861                            Resident population at the 1861 census, from ISTAT's census volumes, summed over the comuni that form today's comune; empty where no single count exists
censimento_1871                            Resident population at the 1871 census, from ISTAT's census volumes, summed over the comuni that form today's comune; empty where no single count exists
censimento_1881                            Resident population at the 1881 census, from ISTAT's census volumes, summed over the comuni that form today's comune; empty where no single count exists
censimento_1901                            Resident population at the 1901 census, from ISTAT's census volumes, summed over the comuni that form today's comune; empty where no single count exists
censimento_1911                            Resident population at the 1911 census, from ISTAT's census volumes, summed over the comuni that form today's comune; empty where no single count exists
censimento_1921                            Resident population at the 1921 census, from ISTAT's census volumes, summed over the comuni that form today's comune; empty where no single count exists
censimento_1931                            Resident population at the 1931 census, from ISTAT's census volumes, summed over the comuni that form today's comune; empty where no single count exists
censimento_1936                            Resident population at the 1936 census, from ISTAT's census volumes, summed over the comuni that form today's comune; empty where no single count exists
censimento_1951                            Resident population at the 1951 census, from ISTAT's census volumes, summed over the comuni that form today's comune; empty where no single count exists
censimento_1961                            Resident population at the 1961 census, from ISTAT's census volumes, summed over the comuni that form today's comune; empty where no single count exists
censimento_1971                            Resident population at the 1971 census, from ISTAT's census volumes, summed over the comuni that form today's comune; empty where no single count exists
censimento_1981                            Resident population at the 1981 census, from ISTAT's census volumes, summed over the comuni that form today's comune; empty where no single count exists
censimento_1991                            Resident population at the 1991 census, from ISTAT's census volumes, summed over the comuni that form today's comune; empty where no single count exists


TABLE cap: one row per municipality and postal code

codice_istat                               ISTAT municipality code (joins table comuni)
cap                                        One postal code of the municipality


TABLE province: one row per province

codice_provincia                           ISTAT province code
sigla_provincia                            Province abbreviation
provincia                                  Province name
tipo_uts                                   ISTAT type of supra-municipal unit (code)
codice_regione                             ISTAT region code
regione                                    Region name
comuni                                     Number of municipalities


TABLE regioni: one row per region

codice_regione                             ISTAT region code
regione                                    Region name
ripartizione                               ISTAT geographic area
province                                   Number of provinces
comuni                                     Number of municipalities


TABLE frazioni: one row per locality (frazione) of a municipality

codice_istat                               ISTAT municipality code (joins table comuni)
localita                                   Name of the locality (frazione)
tipo                                       Kind of locality: centro abitato (built-up centre) or nucleo abitato (small settlement)


TABLE cap_vie: one row per street and postal code, for municipalities with several postal codes

codice_istat                               ISTAT municipality code (joins table comuni)
via                                        Street name (OpenStreetMap)
cap                                        Postal code of that street
indirizzi                                  Number of OpenStreetMap addresses on that street with that postal code


TABLE cap_zone: one row per postal code and named zone, for the larger cities

codice_istat                               ISTAT municipality code (joins table comuni)
comune                                     Municipality name
cap                                        Postal code
zona                                       Named zone (quartiere, municipio and the like) that the postal code covers


TABLE localita_produttive: one row per named industrial or craft area

codice_istat                               ISTAT municipality code (joins table comuni)
localita                                   Name of the industrial or craft area


TABLE confini: properties of each feature in confini.geojson (one boundary per municipality)

codice_istat                               ISTAT municipality code (joins table comuni)
comune                                     Municipality name


SOURCES AND LICENCES (summary of ATTRIBUZIONI.txt)

ISTAT and IndicePA and Dipartimento della Protezione Civile and ISPRA and Ministero dell'Interno
data: CC BY 4.0. MEF, Dipartimento delle Finanze (average taxable income): CC BY 3.0 IT. ISTAT,
Popolazione residente dei Comuni. Censimenti dal 1861 al 1991 (1994), census populations 1861-1991:
reproduction, distribution and use authorised by the volume's own notice. Presidenza del Consiglio
dei ministri, Dipartimento per gli affari regionali (list of mountain comuni, DPCM 121/2026):
official act. Presidenza della Repubblica (climate zone, degree days and heating limits, DPR
412/1993 and DPR 74/2013): official acts. Wikidata (patron saint, feast day, telephone prefix): CC0
1.0. Tables derived from OpenStreetMap (tables cap, cap_vie, cap_zone): (c) OpenStreetMap
contributors, ODbL 1.0; they stay under the ODbL when redistributed. Provided as is, without
warranty of completeness or accuracy.
