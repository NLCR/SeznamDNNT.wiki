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

Proces prochází jednotlivé položky granularity a nastavuje stavy a licence. Pravidla pro přidělování stavů a licencí jsou zde:





 