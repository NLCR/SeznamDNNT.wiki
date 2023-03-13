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

Zapojené knihovny lze řídít následující konfigurací: 

```javascript
"check_kramerius":{
	"buffersize": 98,
	"urls":{

		"https?://ndk.cz/.*":{
			"description":"Narodni digitalni knihovna NKP",
			"api":"https://kramerius5.nkp.cz/search",
			"client":"https://ndk.cz/uuid/{0}",
			"acronym":"nkp",
			"sigla":"ABA000",
			"skip": false
		},"https?://kramerius.*.nkp.cz.*":{
			"description":"Narodni knihovna praha NKP",
			"api":"https://kramerius5.nkp.cz/search",
			"client":"https://ndk.cz/uuid/{0}",
			"acronym":"nkp",
			"sigla":"ABA000",
			"skip": false
		},
		

		"https?://kramerius.*.mzk.cz.*": {
			"description":"Moravska zemska knihovna MZK",
			"api":"https://kramerius.mzk.cz/search/",
			"client":"https://www.digitalniknihovna.cz/mzk/uuid/{0}",
			"domain":"mzk.cz",
			"acronym":"mzk",
			"sigla":"BOA001",
			"skip": false
		},"https?://www.digitalniknihovna.cz/mzk.*": {
			"description":"Digitalni knihovna/Moravska zemska knihovna MZK",
			"api":"https://kramerius.mzk.cz/search/",
			"client":"https://www.digitalniknihovna.cz/mzk/uuid/{0}",
			"domain":"mzk.cz",
			"acronym":"mzk",
			"sigla":"BOA001",
			"skip": false
		},


		"https?://kramerius.lib.cas.cz.*" :{
			"description":"Knihovna akamedie ved KNAV",
			"api":"https://kramerius.lib.cas.cz/search/",
			"client":"https://kramerius.lib.cas.cz/uuid/{0}",
			"acronym":"knav",
			"sigla":"ABA007",
			"skip": false
		},"https?://www.digitalniknihovna.cz/knav.*":{
			"description":"Digitalni knihovna  Knihovna akamedie ved KNAV",
			"api":"https://kramerius.lib.cas.cz/search/",
			"client":"https://kramerius.lib.cas.cz/uuid/{0}",
			"acronym":"knav",
			"sigla":"ABA007",
			"skip": false
		},
		
		"https?://kramerius.lf1.cuni.cz/search.*":{
			"description":"Univerzita Karlova - 1. lékařská fakulta",
			"api":"https://kramerius.lf1.cuni.cz/search/",
			"client":"https://kramerius.lf1.cuni.cz/search/handle/{0}",
			"acronym":"cuni_lf1",
			"sigla":"ABD134",
			"skip": true
		},

		"https?://kramerius.kkvysociny.cz.*": {
			"description":"Krajská knihovna Vysočiny KKVHB",
			"api":"https://kramerius.kkvysociny.cz/search/",
			"client":"https://kramerius.kkvysociny.cz/uuid/{0}",
			"acronym":"kkvhb",
			"sigla":"HBG001",
			"skip": true
		},

		"https?://kramerius.svkhk.cz.*": {
			"description":"Studijní a vědecká knihovna v Hradci Králové SVKHK",
			"api":"https://kramerius.svkhk.cz/search",
			"client":"https://kramerius.svkhk.cz/uuid/{0}",
			"acronym":"svkhk",
			"sigla":"HKA001",
			"skip": false
		},

		"https?://kramerius.techlib.cz.*" :{
			"description":"Národní technická knihovna",		
			"api":"https://kramerius.techlib.cz/search",
			"client":"https://kramerius.techlib.cz/kramerius-web-client/uuid/{0}",
			"acronym":"ntk",
			"sigla":"HKA001",
			"skip": true
		},

		"https?://.*.jewishmuseum.cz.*":{
			"description":"Židovské muzeum v Praze",
			"api": "https://kramerius.*.jewishmuseum.cz/search",
			"client":"https://kramerius.jewishmuseum.cz/uuid/{0}",
			"acronym":"zmp",
			"sigla":"ABE323",
			"skip": true
		},
		
		"https?://.*.svkos.cz.*": {
			"description":"Moravskoslezská vědecká knihovna v Ostravě",
			"api":"https://kramerius.svkos.cz/search",
			"client":"https://kramerius.svkos.cz/uuid/{0}",
			"acronym":"svkos",
			"sigla":"OSA001",
			"skip": true
		},

		"https?://www.digitalniknihovna.cz/mlp.*" :{
			"description":"Městská knihovna v Praze",
			"api":"https://kramerius4.mlp.cz/search/",
			"client":"https://www.digitalniknihovna.cz/mlp/uuid/{0}",
			"domain":"mlp.cz",
			"acronym":"mlp",
			"sigla":"ABG001",
			"skip": true
		},"https?://.*.mlp.cz.*":{
			"description":"Městská knihovna v Praze",
			"api":"https://kramerius4.mlp.cz/search/",
			"client":"https://www.digitalniknihovna.cz/mlp/uuid/{0}",
			"domain":"mlp.cz",
			"acronym":"mlp",
			"sigla":"ABG001",
			"skip": true
		},

		"https?://kramerius.svkkl.cz.*" :{
			"description":"Středočeská vědecká knihovna v Kladně",
			"api":"https://kramerius.svkkl.cz/search/",
			"client":"https://kramerius.svkkl.cz/search/handle/{0}",
			"acronym":"svkkl",
			"sigla":"KLG001",
			"skip": true
		},

		
		"https?://kramerius.kfbz.cz.*": {
			"description":"Krajská knihovna Františka Bartoše ve Zlíně",
			"api":"http://dlib.kfbz.cz/search",
			"client":"http://kramerius.kfbz.cz/uuid/{0}",
			"acronym":"kfbz",
			"sigla":"ZLG001",
			"skip": true
		},"https?://www.digitalniknihovna.cz/kfbz.*":{
			"description":"Krajská knihovna Františka Bartoše ve Zlíně",
			"api":"http://dlib.kfbz.cz/search",
			"client":"http://kramerius.kfbz.cz/uuid/{0}",
			"acronym":"kfbz",
			"sigla":"ZLG001",
			"skip": true
		},
		
		"https?://kramerius.vse.cz.*" : {
			"description":"Vysoká škola ekonomická v Praze",
			"api":"https://kramerius.vse.cz/search/",
			"client":"https://kramerius.vse.cz/search/handle/{0}",
			"acronym":"vse",
			"sigla":"ABA006",
			"skip": true
		},

		"https?://kramerius.medvik.cz.*": {
			"description":"Národní lékařská knihovna",
			"api":"https://kramerius.medvik.cz/search",
			"client":"https://kramerius.medvik.cz/search/handle/{0}",
			"acronym":"nlk",
			"sigla":"ABA008",
			"skip": true
		},

		"https?://.*.uzei.cz.*" :{
			"description":"Knihovna Antonína Švehly",
			"api":"https://kramerius.uzei.cz/search",
			"client":"https://dk.uzei.cz/uzei/uuid/{0}",
			"acronym":"uzei",
			"sigla":"ABA009",
			"skip": true
		},

		"https?://kramerius.kr-olomoucky.cz.*": {
			"description":"Vědecká knihovna v Olomouci",
			"api":"http://kramerius.kr-olomoucky.cz/search",
			"client":"http://kramerius.kr-olomoucky.cz/search/handle/{0}",
			"acronym":"vkol",
			"sigla":"OLA001",
			"skip": true
		},"https?://www.digitalniknihovna.cz/vkol.*": {
			"description":"Vědecká knihovna v Olomouci",
			"api":"http://kramerius.kr-olomoucky.cz/search",
			"client":"http://kramerius.kr-olomoucky.cz/search/handle/{0}",
			"acronym":"vkol",
			"sigla":"OLA001",
			"skip": true
		},
		
		
		"https?://kramerius.svkul.cz.*": {
			"description":"Knihovna Ústeckého kraje",
			"api": "https://kramerius.svkul.cz/search",
			"client":"https://kramerius.svkul.cz/search/handle/{0}",
			"acronym":"svkul",
			"sigla":"ULG001",
			"skip": true
		},"https?://www.digitalniknihovna.cz/svkul.*": {
			"description":"Knihovna Ústeckého kraje",
			"api": "https://kramerius.svkul.cz/search",
			"client":"https://kramerius.svkul.cz/search/handle/{0}",
			"acronym":"svkul",
			"sigla":"ULG001",
			"skip": true
		},

		"http?://kramerius.cbvk.cz.*": {
			"description":"Jihočeská vědecká knihovna v Českých Budějovicích",
			"api":"https://kramerius.cbvk.cz/search/",
			"client":"https://kramerius.cbvk.cz/search/handle/{0}",
			"acronym":"cbvk",
			"sigla":"CBA001",
			"skip": true
		},
		
		
		"https?://kramerius.vsup.cz.*":{
			"description":"Vysoká škola uměleckoprůmyslová v Praze",
			"api": "https://kramerius.vsup.cz/search",
			"client":"https://kramerius.vsup.cz/search/handle/{0}",
			"acronym":"vsup",
			"sigla":"ABD024",
			"skip": true
		},"https?://www.digitalniknihovna.cz/vsup.*":{
			"description":"Vysoká škola uměleckoprůmyslová v Praze",
			"api": "https://kramerius.vsup.cz/search",
			"client":"https://kramerius.vsup.cz/search/handle/{0}",
			"acronym":"vsup",
			"sigla":"ABD024",
			"skip": true
		},

		"https?://kramerius.npmk.cz.*" : {
			"description":"Národní pedagogické muzeum J. A. Komenského",
			"api":"https://kramerius.npmk.cz/search/",
			"client":"https://kramerius.npmk.cz/uuid/{0}",
			"acronym":"npmk",
			"sigla":"ABA012",
			"skip": true
		},

		"https?://kramerius.fsv.cuni.cz.*" :{
			"description":"Univerzita Karlova - Fakulta sociálních věd",
			"api":"https://kramerius.fsv.cuni.cz/search",
			"client":"https://kramerius.fsv.cuni.cz/uuid/{0}",
			"acronym":"cuni_fsv",
			"sigla":"ABD103",
			"skip": true
		},

		"https?://kramerius.knihovna-pardubice.cz.*" :{
			"description":"Krajská knihovna v Pardubicích",
			"api":"http://kramerius.knihovna-pardubice.cz/search/",
			"client":"http://kramerius.knihovna-pardubice.cz/uuid/{0}",
			"acronym":"kkp",
			"sigla":"PAG001",
			"skip": true
		},

		"https?://kramerius.nm.cz.*": {
			"description":"Národní muzeum",
			"api": "https://kramerius.nm.cz/search",
			"client":"https://kramerius.nm.cz/uuid/{0}",
			"acronym":"nm",
			"sigla":"ABA010",
			"skip": true
		},

		"https?://kramerius.cuni.cz.*":{
			"description":"Univerzita Karlova",
			"api": "https://kramerius.cuni.cz/search",
			"client":"https://kramerius.cuni.cz/uuid/{0}",
			"acronym":"cuni",
			"sigla":"ABC013",
			"skip": true
		},

		"https?://k4.kr-karlovarsky.cz.*" :{
			"description":"Krajská knihovna Karlovy Vary",
			"api":"https://k4.kr-karlovarsky.cz/search/",
			"client":"https://k4.kr-karlovarsky.cz/search/handle/{0}",
			"acronym":"kkkv",
			"sigla":"KVG001",
			"skip": true
		},

		"https?://library.nfa.cz.*" :{
			"description":"Národní filmový archiv",
			"api":"https://library.nfa.cz/search/",
			"client":"https://library.nfa.cz/uuid/{0}",
			"acronym":"nfa",
			"sigla":"ABC135",
			"skip": true
		},

		"https?://.*.upm.cz.*":{
			"description":"Uměleckoprůmyslové museum v Praze",
			"api": "https://kramerius.upm.cz/search",
			"client":"https://kramerius.upm.cz/uuid/{0}",
			"acronym":"upm",
			"sigla":"ABE310",
			"skip": true
		},

		"https?://.*.svkp.?.cz.*": {
			"description":"Studijní a vědecká knihovna Plzeňského kraje",
			"api":"http://k4.svkpl.cz/search/",
			"client":"http://k4.svkpl.cz/uuid/handle/{0}",
			"acronym":"svkpk",
			"sigla":"PNA001",
			"skip": true
		},
		
		"https?://kramerius.kvkli.cz.*":{
			"description":"Krajská vědecká knihovna v Liberci",
			"api": "https://kramerius.kvkli.cz/search",
			"client": "https://kramerius.kvkli.cz/uuid/{0}",
			"acronym":"kvkli",
			"sigla":"LIA001",
			"skip": true
		},

		"https?://kramerius.nacr.cz.*":{
			"description":"Národní archiv",
			"api":"https://kramerius.nacr.cz/search",
			"client":"https://kramerius.nacr.cz/search/handle/{0}",
			"acronym":"nacr",
			"sigla":"ABE343",
			"skip": true
		},

		"https?://.*.silvarium.cz.*" :{
			"description":"Lesnický a myslivecký digitální archiv",
			"api":"https://lmda.silvarium.cz/search",
			"client":"https://lmda.silvarium.cz/uuid/{0}",
			"acronym":"lmda",
			"skip": true
		},
		
		"https?://.*.army.cz.*" :{
			"description":"Digitální studovna Ministerstva obrany ČR",
			"api":"https://kramerius.army.cz/search/",
			"client":"https://kramerius.army.cz/uuid/{0}",
			"acronym":"dsmo",
			"skip": true
		},
		
		"https?://knihovna.vugtk.cz.*":{
			"description":"Výzkumný ústav geodetický, topografický a kartografický",
			"api": "https://kramerius.vugtk.cz/search",
			"client": "https://kramerius.vugtk.cz/search/handle/{0}",
			"acronym":"vugtk",
			"skip": true
		},
		
		"https?://www.difmoe.eu/.*":{
			"description":"DiFMOE",
			"api": "https://kramerius.difmoe.eu/search",
			"client": "https://www.difmoe.eu/uuid/{0}",
			"acronym":"d",
			"skip": true
		}
	}
 },

```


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





 