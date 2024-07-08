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
lhůta 0, termín 1.3 nebo 1.9 (podle toho co je blíž)
lhůta 1, 6 měsíců
lhůta 2, 15 dní
lhůta 3, 5 pracovních dní
lhůta 4, 18 měsíců
lhůta 5, 5 pracovních dní
 -->
|Lhůta| Délka lhůty|
|---|---|
|lhůta 0| termín 1.3 nebo 1.9 (podle toho co je blíž)|
|lhůta 1| 6 měsíců|
|lhůta 2| 15 dní|
|lhůta 3| 5 pracovních dní|
|lhůta 4| 18 měsíců|
|lhůta 5| 5 pracovních dní|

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
|Dx|nenalezen|SKC_4a|DXN|Změna místa vydání nebo typu dokumentu|
|Dx|nenalezen|SKC_4b|DXN|Následnícký záznam se nenašel (vznikne později)|

# Workflow 

## Návrhy na zařazení na seznam (NZN)
![SDNNT_stavy-Sběr návrhů drawio](https://user-images.githubusercontent.com/78028909/186858814-fac5fa2c-7e53-4ce8-a071-74b595c02dba.svg)

## Opětovné zařazení na seznam
![SDNNT_stavy-Opětovné zařazení drawio](https://user-images.githubusercontent.com/78028909/186859352-d49441c0-0d58-4e56-ba65-0da639c0cfeb.svg)

## Výzvy k vyřazení ze seznamu (VN, VNL, VNZ)
![SDNNT_stavy-Vyřazení ze seznamu drawio](https://user-images.githubusercontent.com/78028909/186859015-7f3bf1dc-4a3c-4cfa-b593-6545c2c4d65a.svg)

## Volná díla
![SDNNT_stavy-Volná díla drawio](https://user-images.githubusercontent.com/78028909/186859186-47dad4ac-52be-47ad-b5c9-d4f14ea9ce55.svg)

## `PX`
- vzniká na základě procedury
```js
"jobs": {
	"automaticke_vyrazovani": {
			"type":"date_px_check",
			"logger": "auto_vyrazeni_dle_data",
			"cron": "quartz cron",
			"iteration":{
					"date_range":"[* TO 1912]",
					"states":["A","PA","NL"],
					"fmt":"BK"
			},
			"results":{
					"state":"PX"
			}
	}
}
```