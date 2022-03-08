# Aplikace SDNNT verze 0.9, 1.0, 1.0.1, 1.0.2, 1.0.3

Cílem aplikace je umožnit knihovnám, institucím, uživatelům, nositelům autorských práv :

 1) Nahlížet do aktuálního seznamu děl nedostupných na trhu 
 2) Podávat návrhy na zařazení a výzvy k vyřezení ze seznamu (Pouze registrovaní uživatelé, případně instituce) 
 3) Poskytnout programátorské rozhraní - API směrem ke třetím stranám (Digitální knihovny, atd..) 

Dokument vychází z následujících dokumentů:  

 1) Analýza řešení
 2) Poznatky, které vyplynuly z implmentace. 

Databáze bibliografických dat na kterých je aplikace postavena je získávána ze souboroného katalogu národní kníhovhny, 
viz: http://skc.nkp.cz/

_Vzhledem k tomu, že data jsou neúplná, očekává se v příštích verzích práce na integrací s registrem digitalizace._  


## Role v aplikaci 
Ve stávající verzi systém rozeznává 4 role a to: 

* **neregistrovaný uživatel** - může jenom prohlížet záznamy zařazené nebo vyřazené z DNNT

* **registrovaný uživatel** - Může vyhledávat a prohlížet záznamy, které jsou nebo byly na seznamu SDNNT.  Může vytvářet výzvy k vyřazení, návrhy na zařazení díla. Může si nechat posílat notifikace o změně stavu díla. Pro nahlížení do katalogu a podávání hromadných výzev a návrhů může administrátora požádat o přidělení k přístupu přes API, přidělení klíče a využít API.  Uživatel se rovněž může přihlásit k jedné nebo více správcovsky předdefinovaných institucí a provádět všechny operace ve jménu této instituce. 

* **knihovna** - Podobná role jako registrovaný uživatel. Rozdíl je v tom, že může prohlížet celý katalog. 

* **kurátor** - Role kurátor umožňuje kurátorskou činnost. (Posuzování a schvalování žádostí dle workflow) 

* **hlavní kurátor** - Stejná jako kurátor s tím rozdílem, že může delegovat výzvy na jiné kurátory





