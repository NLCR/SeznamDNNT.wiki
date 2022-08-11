# Seznam všech licencí v aplikaci SDNNT

|Licence| Popis licence| Role|
|---|---|---|
|DNNTO| Licence pro online přístup| nakladatel, knihovna, kurátor, hl. kurátor, admin|
|DNNTT| Licence pro terminálový přístup| nakladatel, knihovna, kurátor, hl. kurátor, admin|

# Seznam všech stavů v aplikaci SDNNT

<!--
Stavy CSV
Stav, licence, Popis stavu, Role
A, DNNTO/DNNTT, Zařazeno, "nakladatel, knihovna, kurátor, hl. kurátor, admin"
N, -, Vyřazeno (bylo na seznamu A), "nakladatel, knihovna, kurátor, hl. kurátor, admin"
PA, DNNTO/DNNTT, Návrh na zařazení, "nakladatel, knihovna, kurátor, hl. kurátor, admin"
NL, DNNTT, "Omezení na terminál - plánované vydání po získání licence - na 18 měsíců. Jiní nakladatelé, kteří mají novou licenční smlouvu nebo budou vydávat tematicky podobné dílo", "nakladatel, knihovna, kurátor, hl. kurátor, admin"
X, -, Volná díla, "knihovna, kurátor, hl.kurátor, admin"
D, -, Smazáno, "kurátor, hl.kurátor, admin"
NPA, -, Návrh na zařazení, "kurátor, hl.kurátor, admin"
PX, DNNTO/DNNTT, Pravděpodobně volná díla, "kurátor, hl.kurátor, admin"
NLX, DNNTT, Pracovní stav - označení díla po 18ti měsících, "kurátor, hl.kurátor, admin"
DX, DNNTO/DNNTT, Pravděpodobně bude smazáno, "kurátor, hl.kurátor, admin"
-->

|Stav| Licence| Popis stavu| Role|
|---|---|---|---|
|A| DNNTO/DNNTT| Zařazeno| nakladatel, knihovna, kurátor, hl. kurátor, admin|
|N| -| Vyřazeno (bylo na seznamu A)| nakladatel, knihovna, kurátor, hl. kurátor, admin|
|PA| DNNTO/DNNTT| Návrh na zařazení| nakladatel, knihovna, kurátor, hl. kurátor, admin|
|NL| DNNTT| Omezení na terminál - plánované vydání po získání licence - na 18 měsíců. Jiní nakladatelé, kteří mají novou licenční smlouvu nebo budou vydávat tematicky podobné dílo| nakladatel, knihovna, kurátor, hl. kurátor, admin|
|X| -| Volná díla| knihovna, kurátor, hl. kurátor, admin|
|D| -| Smazáno| kurátor, hl. kurátor, admin|
|NPA| -| Návrh na zařazení| kurátor, hl. kurátor, admin|
|PX| DNNTO/DNNTT| Pravděpodobně volná díla| kurátor, hl. kurátor, admin|
|NLX| DNNTT| Pracovní stav - označení díla po 18ti měsících| kurátor, hl. kurátor, admin|
|DX| DNNTO/DNNTT| Pravděpodobně bude smazáno| kurátor, hl. kurátor, admin|

# Seznam všech žádostí v SDNNT
<!--
Žádost, Popis žádosti, Typ žádosti, Pro stavy, Právo
NZN, Návrh na zařazení, uživatelská žádost, "bez stavu, N", "nakladatel, knihovna, kurátor, hl. kurátor, admin"
VN, Výzva k vyřazení, uživatelská žádost, "PA DNNTO/DNNTT, A DNNTO/DNNTT", "nakladatel, knihovna, kurátor, hl. kurátor, admin"
VNL, "Výzva k vyřazení díla jiného nakladatele při získání licence na dílo. Mohou využít jiní nakladaelé, než kteří vydali původní dílo. Mohou získat licenci.", uživatelská žádost, "PA DNNTO, A DNNTO", "pouze jiný nakladatel, kurátor, hl. kurátor"
VNZ, "Výzva k licenci pro terminál na místě samém", uživatelská žádost, "PA DNNTO, A DNNTO", "nakladatel (u svých děl), knihovna, kurátor, hl. kurátor, admin"
PXN, "Návrhy na volná díla", systémem generovaná žádost, "A DNNTO/DNNTT, PA DNNTO/DNNTT, NL DNNTT", automaticky
DXN, "Návrhy na smazaná díla", systémem generovaná žádost, všechny stavy, automaticky
-->

|Žádost| Popis žádosti| Typ žádosti| Pro stavy| Právo|
|---|---|---|---|---|
|NZN| Návrh na zařazení| uživatelská žádost| bez stavu,  N| nakladatel, knihovna, kurátor, hl. kurátor, admin|
|VN| Výzva k vyřazení| uživatelská žádost| PA DNNTO/DNNTT, A DNNTO/DNNTT| nakladatel, knihovna, kurátor, hl. kurátor, admin|
|VNL| Výzva k vyřazení díla jiného nakladatele při získání licence na dílo. Mohou využít jiní nakladatelé, než kteří vydali původní dílo. Mohou získat licenci.| uživatelská žádost| PA DNNTO, A DNNTO| pouze jiný nakladatel, kurátor,  hl. kurátor|
|VNZ| Výzva k licenci pro terminál na místě samém| uživatelská žádost| PA DNNTO, A DNNTO| nakladatel (u svých děl), knihovna, kurátor, hl. kurátor, admin"|
|PXN| Návrhy na volná díla| systémem generovaná žádost| A DNNTO/DNNTT, PA DNNTO/DNNTT, NL DNNTT| automaticky|
|DXN| Návrhy na smazaná díla| systémem generovaná žádost| všechny stavy| automaticky|

# Délky jednotlivých lhůt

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

# Seznam stavů vázaných k aktualizaci dat ze Souborného katalogu ČR
<!--
Update CSV
Stav,Následnický záznam,Zkratka v SDNNT,Žádost,Význam
Dx,nalezen,SKC_1,DXN,Smazaný záznam - nalezený následník bez licence a bez stavu
Dx,nalezen,SKC_2a,DXN,Smazaný záznam - nalezený následník se stejnou licencí
Dx,nalezen,SKC_2b,DXN,Smazaný záznam - nalezený následník s rozdílnou licencí
Dx,nalezen,SKC_3,DXN,Smazaný záznam - Více následníků
Dx,nenalezen,SKC_4a,DXN,Následnícký záznam se nenašel
Dx,nenalezen,SKC_4b,DXN,Následnícký záznam se nenašel (vznikne později)
-->

|Stav|Následnický záznam|Zkratka v SDNNT|Žádost|Význam|
|---|---|---|---|---|
|Dx|nalezen|SKC_1|DXN|Smazaný záznam - nalezený následník bez licence a bez stavu|
|Dx|nalezen|SKC_2a|DXN|Smazaný záznam - nalezený následník se stejnou licencí|
|Dx|nalezen|SKC_2b|DXN|Smazaný záznam - nalezený následník s rozdílnou licencí|
|Dx|nalezen|SKC_3|DXN|Smazaný záznam - Více následníků|
|Dx|nenalezen|SKC_4a|DXN|Změna místa vydání a změna typu dokumentu|
|Dx|nenalezen|SKC_4b|DXN|Následnícký záznam se nenašel (vznikne později)|