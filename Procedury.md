- odkud se data berou (endpointy)
- jaké data se berou
- logika zpracování dat


# Aktualizace dat

Aktualizace dat probíhá pomocí protokolu OAI-PHM. Sklízí se databáze SKC přičemž se reflektují následující události.  

1) **Update**
   1. Pokud je záznam mimo seznam DNNT, dojde k úplnému přepisu.
   2. Pokud je záznam na sezanmu DNNT, přeberou se všechny SDNNT vlastnosti ze stávajícího záznamu (stav, kurátorský stav, granularita, historie) a aplikují se na nově updatovaný. Pak se zapíše. 

2) **Delete**
   1. Pokud je záznam mimo seznam DNNT, smaže se bez náhrady
   2. Pokud je záznam na seznamu DNNT dohledává se pro něj následník dle polí ČČNB a pole MARC 910 $a, $x.
 

# Granularita

## Načtení granularity ze zapojených DK 

Procesy pracující s DK procházejí záznamy linky v MARC polích **856u** a **911u** a pokud je link vedoucí do DK kramerius (obsahuje pid), pak pro něj dohledává potomky.  U typu `PERIODICAL` dohledává potomky typu `PERIODICALVOLUME` u typu `MONOGRAPH` dohledává potomky typu `MONOGRAPHUNIT`. 

Definince procesu:

```javascript
  "check_granularity": {
     "type": "refresh_granularities",
     "logger":"refresh_granularities",
     "cron": "0 09 19 * * ? *"
 },
```

Při načítání je možno rovněž získávat informace o tom, zda je titul vedený pod příznakem **public**. Akceptace příznaků je možno konfigurovat následovně:

```javascript

  "granularity":{
	"x_state":{
	     "nkp":true,  //prebirani priznaku z nkp
	     "mzk":true,
	     "svkhk":true,
	     "knav":false
	} 
}
```

Zapojené knihovny lze řídít následující standardní konfigurací pro zapojené knihovny. Definice je vidět zde: 
 

## Nastavení stavů v granularitě

Definice procesu: 
```javacript
   "change_state_granularity": {
	"type": "setstates_granularities",
        "logger":"refresh_granularities",
	"cron": "0 00 20 * * ? *"
   },
```


Proces volně navazuje na předchozí řešení, prochází jednotlivé položky granularity a přiděluje stavy a licence. Při přidělování stavů a licencí se řídí následujícími pravidly: 

***
Procedura prochazi zaznamy serialu a vicesvazkoych monografii, které obsahuji odkaz na digitalni kopii,
pro každý odkaz dohleda všechny podrizene svazky ("monographunit" resp. "periodicalvolume") a kazdemu svazku priradi vlastní stav a licenci:

* pokud je svazek verejne dostupny (tj. "policy":"public"), je pridelen stav „X“, bez ohledu na stav a licenci zaznamu a rok vydani

v opacnem pripade (tj. "policy":"private")

* pokud je stav zaznamu „N“, je pridelen stav „N“ bez ohledu na rok vydani

* pokud je stav zaznamu „A“ a licence „DNNTO“
  - svazkum vydanym do r. 2002 vcetne je pridelen stav „A“ a licence „DNNTO“
  - svazkum vydanym od r. 2003 vcetne je pridelen status „A“ a licence „DNNTT“
  - svazkum vydanym od r. 2008 (monografie) resp. 2013 (serialy) vcetne je pridelen stav „N“
* pokud je stav zaznamu „A“ a licence „DNNTT“
  - svazkum vydanym do r. 2007 (monografie) resp. 2012 (serialy) vcetne je pridelen status „A“ a licence „DNNTT“
  - svazkum vydanym od r. 2008 (monografie) resp. 2013 (serialy) vcetne je pridelen stav „N“
* pokud je stav zaznamu „PA“ a licence „DNNTO“
  - svazkum vydanym do r. 2002 vcetne je pridelen stav „PA“ a licence „DNNTO“
  - svazkum vydanym od r. 2003 vcetne je pridelen stav „PA“ a licence „DNNTT“
  - svazkum vydanym od r. 2008 (monografie) resp. 2013 (serialy) vcetne je pridelen stav „N“
* pokud je stav zaznamu „PA“ a licence „DNNTT“
  - svazkum vydanym do r. 2007 (monografie) resp. 2012 (serialy) vcetne je pridelen stav „PA“ a licence „DNNTT“
  - svazkum vydanym od r. 2008 (monografie) resp. 2013 (serialy) vcetne je pridelen stav „N“

Rok vydani 2007 pro monografie je pevny, je dan smlouvou s Dillia, rok 2012 pro serialy je klouzavy -  pouze svazky starsi nez 10 let. Hranice
pro licenci „DNNTO“ je také klouzava – dokumenty starsi nez 20 let

Toto plati pouze pro vicesvazkove monografie a serialy, s vyjimkou periodik, která vychazeji 2x rocne a casteji. Pro takova
periodika se licence „DNNTT“ vůbec nepouziva – ani na urovni celeho titulu, ani na urovni jednotlivych svazku.  






 