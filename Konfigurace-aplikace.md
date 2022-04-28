# Konfigurace

Pro aplikaci existuje jeden konfigurační soubor umístěný v adresáři `~.sdnnt/config.json`. Struktura souboru je následující. 

1. Blok pro klienta  - řídí chování klientské aplikace
2. Blok určený pro stranu serveru - řídí chování serverovské části aplikace
 
```JavaScript
{
  "client": {}
  "server": {} 
}
```


## Klientská část

Řídí zobrazení / nezobrazení částí aplikace. Jednotlivé položky jsou následující: 

```JavaScript
{
  "client": {
     // Řídí zobrazení přihlašovacího menu. Buď pouze jednoduché přihlášení nebo možnost výběru (jednoduché nebo EduID) 
     "simplelogin": true | false
     // Počet položek v žádosti, po tomto limitu se objeví uživateli hláška 
     "maximumItemInRequest":60,
     // Konfigurace záložek
     "homeTabs": ["about", "news", "readers", "authors",  "libraries", "api"],
     // Zobrazení odkazu do báze DNT
     "dntSetAlpehLinks": true |  false,
     // Maximální počet záznamů v rule notifikaci 
     "numberOfItemsInRulenotification": 11000,
     // Maximální počet rule notifikací
     "numberOfRuleBasedNotifications": 10,
     // zobrazované identifikátory v tabulce indentifikátorů 
     "identifiers": ["015a", "020a", "022a"],
     // povolené třídění 
     "sorts":{
       // výsledky hledání  
       "sort": [
         {"field": "score", "dir": "desc"},
         {"field": "title_sort", "dir": "asc"},
         {"field": "title_sort", "dir": "desc"},
         {"field": "date1_int", "dir": "asc"},
         {"field": "date1_int", "dir": "desc"},
         {"field": "datestamp", "dir": "asc"},
         {"field": "datestamp", "dir": "desc"}
       ],
       // možnosti tříděni u kurátora a hlavního kurátora
      "sort_account": [
         {"field": "deadline", "dir": "asc"},
         {"field": "deadline", "dir": "desc"},
         {"field": "priority", "dir": "asc"},
         {"field": "priority", "dir": "desc"},
         {"field": "datum_zadani", "dir": "asc"},
         {"field": "datum_zadani", "dir": "desc"},
         {"field": "datum_vyrizeni", "dir": "asc"},
         {"field": "datum_vyrizeni", "dir": "desc"}
      ],
      // možnosti třídění u běžného uživatele
      "user_sort_account": [
         {"field": "datum_zadani", "dir": "asc"},
         {"field": "datum_zadani", "dir": "desc"},
         {"field": "datum_vyrizeni", "dir": "asc"},
         {"field": "datum_vyrizeni", "dir": "desc"}
      ]
    },
    // Nastavení karet na úvodní obrazovce
    "homeCards": [
       {"field": "A", "type": "stav", "visible": true},
       {"field": "N", "type": "stav", "visible": true},
       {"field": "PA", "type": "stav", "visible": true},
       {"field": "NL", "type": "stav", "visible": false},
       {"field": "dnnto", "type": "licence", "visible": true},
       {"field": "dnntt", "type": "licence", "visible": true}
    ]
  }
}
```
## Serverová část

```JavaScript
{
  // Adresa na solr
  "solr.host": "solr.host.address",
  // Externí konfigurace pro řízení pro cookies - Použitá komponenta https://github.com/orestbida/cookieconsent
  "cookieconsent-init_cs": "/<path_to_config>/cookie.js",
  "cookieconsent-init_en": "/<path_to_config>/cookie.js",
  // Řízení harvestovacích procedur
  "OAIHavest": {
       // Adresa OAI  
       "url": "http://aleph.nkp.cz/OAI",
        // Pocet opakovani
	"numrepeat": 15,
	// Cekani mezi opakováními
        "seconds" : 10
   },
   // Přihlašovací link na shibboleth nebo wayf
   "shibiplink":"shib_login_callback?shib=default",
   // Logout link  
   "shiblogoutlink":"shiblogoutlink":"https://sp./Shibboleth.sso/Logout?return=https://sdnnt.nkp.cz",
   // Konfigurace institucí
   "institutions":[
	{ 
          // Akronym instituce
	  "acronym":"MZK",
          // Plne jmeno
	  "name":"Moravska zemska knihovna"
	}
    ]


}
```
