# Seznam všech stavů v aplikaci SDNNT

<!--
Stavy CSV
Stav, Licence, Popis stavu, Role
A, DNNTO/DNNTT, Zařazeno, "kurátor, admin, knihovna, nakladatel"
N, -, Vyřazeno (bylo na seznamu A), "kurátor, admin, knihovna, nakladatel"
PA, DNNTO/DNNTT, Návrh na zařazení, "kurátor, admin, knihovna, nakladatel"
NL, DNNTT, "Omezení na terminál - plánované vydání po získání licence - na 18 měsíců. Jiní nakladatelé, kteří mají novou licenční smlouvu nebo budou vydávat tematicky podobné dílo", "kurátor, admin, knihovna, nakladatel"
X, -, Volná díla, "kurátor, admin, knihovna"
D, -, Smazáno, "kurátor, admin"
NPA, -, Návrh na zařazení, "kurátor, admin"
PX, DNNTO/DNNTT, Pravděpodobně volná díla, "kurátor, admin"
NLX, DNNTT, Pracovní stav - označení díla po 18ti měsících, "kurátor, admin"
DX, DNNTO/DNNTT, Pravděpodobně bude smazáno, "kurátor, admin"
-->

|Stav| Licence| Popis stavu| Role|
|---|---|---|---|
|A| DNNTO/DNNTT| Zařazeno| nakladatel, knihovna, kurátor, admin|
|N| -| Vyřazeno (bylo na seznamu A)| nakladatel, knihovna, kurátor, admin|
|PA| DNNTO/DNNTT| Návrh na zařazení| nakladatel, knihovna, kurátor, admin|
|NL| DNNTT| Omezení na terminál - plánované vydání po získání licence - na 18 měsíců. Jiní nakladatelé, kteří mají novou licenční smlouvu nebo budou vydávat tematicky podobné dílo| nakladatel, knihovna, kurátor, admin|
|X| -| Volná díla| knihovna, kurátor, admin|
|D| -| Smazáno| kurátor, admin|
|NPA| -| Návrh na zařazení| kurátor, admin|
|PX| DNNTO/DNNTT| Pravděpodobně volná díla| kurátor, admin|
|NLX| DNNTT| Pracovní stav - označení díla po 18ti měsících| kurátor, admin|
|DX| DNNTO/DNNTT| Pravděpodobně bude smazáno| kurátor, admin|

# Délka jednotlivých lhůt

<!--
Lhůty CSV
Lhůta, Délka
lhůta 0, termín 1.2 nebo 1.8 (podle toho co je blíž)
lhůta 1, 6 měsíců
lhůta 2, 28 dní
lhůta 3, 5 pracovních dní
lhůta 4, 18 měsíců
lhůta 5, 5 pracovních dní
 -->
|Lhůta| Délka lhůty|
|---|---|
|lhůta 0| termín 1.2 nebo 1.8 (podle toho co je blíž)|
|lhůta 1| 6 měsíců|
|lhůta 2| 28 dní|
|lhůta 3| 5 pracovních dní|
|lhůta 4| 18 měsíců|
|lhůta 5| 5 pracovních dní|

# Stavy a licence
| STAV |  LICENCE |POPIS STAVU | LHUTA |  AUTOMATICKÝ PROCES| RUČNÍ PROCES | POZNÁMKA |
|---|---|---|---|---|---|---|
| NPA |  | Návrh na zařazení | 0 | čekání na termín 1.2. nebo 1.8., podle toho co je blíž | | 
| PX |  | Pravděpodobně volná díla | | | | 
| X |  | Volná díla | | | | 
| NLX | | Pracovní stav - označení díla po 18ti měsících | 5 | | 5 pracovních dní | 
| PA | dnnto/dnntt | Návrh na zařazení – dostupné online/dostupné na terminálu | 1 | 6 měsíců | | 
| A | dnnto/dnntt | Zařazeno – dostupné online/dostupné na terminálu | | | | 
| N |  | Vyřazeno (bylo na seznamu A) | | | | 
| NL | dnntt| Omezení na terminál – připravovaná produkce | 4 | 18 měsíců | | 
| VN |  | Výzva k vyřazení | 2 | | 28 dní | 
| VNL |  | Výzva k vyřazení díla jiného nakladatele při získání licence na dílo | 3 | | 5 pracovních dní | 
| VNZ |  | Výzva k licenci pro terminál na místě samém | 3 | | 5 pracovních dní | 
| NZN |  |  Návrh na zařazení | 5 | | 5 pracovních dní | 


