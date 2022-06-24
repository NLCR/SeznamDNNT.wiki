# Prerekvizity

* JRE verze 11 a vyšší
* SOLR verze 8.8.2 a vyšší
* Aplikační server Apache tomcat 9.0.46 a vyšší

# Příprava serveru SOLR

Po instalaci serveru je potřeba si zkopírovat nastavení z následující adresy:

https://github.com/NLCR/SeznamDNNT/tree/main/solr
 
do adresáře <solr_home>/server/solr 

Po spuštění serveru by měly být vidět v administrátorském rozhraní následující kolekce/jádra: 

* autority
* catalog
* history
* imports
* imports_documents
* notifications
* sdnnt
* users
* shibusers
* zadost

# Příprava administrátorského účtu 

Pro vytvoření default admin účtu si stáhněte soubor [defaultadmin.json](https://github.com/NLCR/SeznamDNNT/blob/main/installation/defaultadmin.json) a spustěte následující příkaz:

`curl http://localhost:8983/solr/users/update -H "Content-Type: application/json" --data-binary @defaultadmin.json`, 

Výsledek by měl vypadat následovně

```javascript
{
  "responseHeader":{
    "status":0,
    "QTime":123}}
```
Takto vytvořený uživatel má uživatelské jméno `admin`, roli `admin` a heslo `admin`. Doporučujeme hned po startu aplikace heslo změnit.

# Spuštění aplikace

Aplikace se dodává ve formě war souboru, stačí tedy do aplikačního serveru tomcat do podadresáře `webapps` nakopírovat soubor `sdnnt.war`
 

# Konfigurační soubor

V home adresáři uživatele pod kterým bude běžet aplikační server tomcat vytvořte podsložku `~/.sdnnt`. V ní by měl ležet konfigurační soubor. příklad konfiguračního souboru je vidět zde: [deafultconfig](https://github.com/NLCR/SeznamDNNT/blob/main/installation/config.json)

# Nastavení logování
U některých procesů a služeb je pohodlnější, když se logují do samostatných souborů. Toho lze docílit změnou konfigurace pro server tomcat, konkrétně úpravou konfiguračního soboru `<tomcat_home>/conf/logging.properties`.  Většinou se jedná  o definici nového handleru a ůpravu logerů, tak aby využívaly nový handler využívaly.


## Změny logování harvestů

1. Do řádku handlers přidat nový handler pro harvest procesy. Například: 

<pre>
handlers = 1catalina.org.apache.juli.AsyncFileHandler, 2localhost.., 4host-manager...,<b>5harvest.org.apache.juli.AsyncFileHandler</b>
</pre>

2. Konfigurace handleru

```
5harvest.org.apache.juli.AsyncFileHandler.level = FINE
5harvest.org.apache.juli.AsyncFileHandler.directory = ${catalina.base}/logs
5harvest.org.apache.juli.AsyncFileHandler.prefix = harvest.
5harvest.org.apache.juli.AsyncFileHandler.maxDays = 90
5harvest.org.apache.juli.AsyncFileHandler.encoding = UTF-8
```

3. Konfigurace loggerů

Na konec konfiguračního souboru přidat následující:

```
cz.inovatika.sdnnt.index.OAIHarvester.handlers=5harvest.org.apache.juli.AsyncFileHandler
cz.inovatika.sdnnt.index.OAIHarvester.useParentHandlers=true
cz.inovatika.sdnnt.index.DntAlephImporter.handlers=5harvest.org.apache.juli.AsyncFileHandler
cz.inovatika.sdnnt.index.DntAlephImporter.useParentHandlers=true
cz.inovatika.sdnnt.index.utils.handlers=5harvest.org.apache.juli.AsyncFileHandler
cz.inovatika.sdnnt.index.utils.useParentHandlers=true
```
 
## Logování procesu vyřazování a kontrola proti krameriům

1. Přidat handlery 
<pre>
handlers = ...,<b>7pxkram.org.apache.juli.AsyncFileHandler,8pxyear.org.apache.juli.AsyncFileHandler</b>
</pre>


2. Konfigurace handlerů

```
7pxkram.org.apache.juli.AsyncFileHandler.level = FINE
7pxkram.org.apache.juli.AsyncFileHandler.directory = ${catalina.base}/logs
7pxkram.org.apache.juli.AsyncFileHandler.prefix = pxkram.
7pxkram.org.apache.juli.AsyncFileHandler.maxDays = 10
7pxkram.org.apache.juli.AsyncFileHandler.encoding = UTF-8

8pxyear.org.apache.juli.AsyncFileHandler.level = FINE
8pxyear.org.apache.juli.AsyncFileHandler.directory = ${catalina.base}/logs
8pxyear.org.apache.juli.AsyncFileHandler.prefix = pxyear.
8pxyear.org.apache.juli.AsyncFileHandler.maxDays = 10
8pxyear.org.apache.juli.AsyncFileHandler.encoding = UTF-8
```

3. Konfigurace loggerů

```
cz.inovatika.sdnnt.services.impl.AbstractPXService.handlers=8pxyear.org.apache.juli.AsyncFileHandler
cz.inovatika.sdnnt.services.impl.AbstractPXService.useParentHandlers=true

cz.inovatika.sdnnt.services.PXYearService.handlers=8pxyear.org.apache.juli.AsyncFileHandler
cz.inovatika.sdnnt.services.PXYearService.useParentHandlers=true

cz.inovatika.sdnnt.services.PXKrameriusService.handlers=7pxkram.org.apache.juli.AsyncFileHandler
cz.inovatika.sdnnt.services.PXKrameriusService.useParentHandlers=true
```

## Logování notifikací
1. Handler & konfigurace

<pre>
handlers = ...,<b>9notifications.org.apache.juli.AsyncFileHandler</b>
</pre>

```

9notifications.org.apache.juli.AsyncFileHandler.directory = ${catalina.base}/logs
9notifications.org.apache.juli.AsyncFileHandler.prefix = notifications.
9notifications.org.apache.juli.AsyncFileHandler.maxDays = 10
9notifications.org.apache.juli.AsyncFileHandler.encoding = UTF-8

```
2. Loggery

```
cz.inovatika.sdnnt.services.impl.NotificationServiceImpl.handlers=9notifications.org.apache.juli.AsyncFileHandler
cz.inovatika.sdnnt.services.impl.NotificationServiceImpl.useParentHandlers=true
```






## Stručný popis jednotlivých sekcí 

Soubor je rozdělen do dvou částí client a server. V serverové části je třeba nadefinovat následující: 
* Položka `mail` - Slouží k nastavení přístupu na smtp sever aby aplikace mohla posílat maily při registraci, notifikacích atd..
* Položky `registration`,`passwordreset`,`resetlink`,`notificationemail`  - Položky slouží k nastavení předmětu při posílání emailů. Vlastnost `content.html` pak říká, zda se má poslat email s možností html či čistě textový. 
* Položka  `jobs`  - Slouží k nastavení scheduleru pro automatické akce (Například změna stavu nebo posílání notifikací)  
* Položka  `institutions`  - Poslední položka institutions umožňuje mít předdefinované instituce. Tyto instituce slouží v aplikaci ke scénáři "pověřená osoba", tedy uživatel může podávat žádosti ne svým jménem ale ve jménu organizace ke které je připojený.  Kurátoři vidí pak obě dvě informace. I uživatele i instituci. 

# Šablony pro posílání emailů/registovaní uživatelů/

Pro každou situaci je definována šablona, kterou systém načte, doplní proměnné (používané v šabloně) a zkonstruuje z toho email.  
Používané proměnné jsou 
* `{{user}}`  - Uživatelské jméno a příjmení
* `{{username}}`  - Uživatelské přihlašovací jmnéno
* `{{token}}`  - Token pro resetování hesla

U rozesílání notifikací pak ještě:
* `{{nazev}}`  - Název díla
* `{{identifier}}`  - Identifikátor díla
* `{{dntstav}}`  - Stav díla
* `{{license}}`  - Stav díla

Příklady šablon jsou vidět [zde](https://github.com/NLCR/SeznamDNNT/tree/main/installation/texts)

# Import dat. 

Indexace dat do serveru SOLR probíhá ve dvou krocích. První se přes OAI stáhne obsah souborného katalogu. Pro to je potřeba spustit na stroji kde je nainstalovaná aplikace následující příkaz: 

`curl http://localhost:<tomcat_port>/sdnnt/api/index/full`

Import trvá delší dobu (v řádu desítek hodin) a po jeho skončení se v logu objeví záznam podobný tomuto:

`cz.inovatika.sdnnt.index.DntAlephImporter.getRecords FINISHED: 8,542,308. reqTime: 16:05:58.633. procTime: 0:16:39.927. solrTime: 1:27:54.444`


Další krok je import setu DNT, který je v katalogu již přítomen.  Ten se spustí následujícím příkazem: 

`curl http://localhost:<tomcat_port>/sdnnt/api/index/import_dntset`. Import končí stejným typem hlášky: 

`cz.inovatika.sdnnt.index.DntAlephImporter.getRecords FINISHED: 542,308. reqTime: 1:05:58.633. procTime: 0:01:39.927. solrTime: 0:27:54.444`


_Poznámka: Importy dat se mohou spouštět pouze na localhostu. Vzdálený přístup není povolený _


# Update dat. 

Pro update SKC katalogu je definován proces update. Předpokládá se, že se bude pouštět v pravidelných intervalech systémovým časovačem - crontab.  
Volání vypadá následovně: 

`curl http://localhost:<tomcat_port>/sdnnt/api/index/update`
# Smazání dat v solru catalog/zadosti/ atd.. 

V solru jsou definované následující jádra: 

- autority
- catalog
- history
- imports
- notifications
- sdnnt
- users
- zadost

Z každého z nich je možno smazat data následujícím způsobem 

`curl "http://<solr_server>:<solr_port>/solr/<core>/update/?commit=true"  -H "Content-Type: text/xml" -d "<delete><query>*:*</query></delete>"`

Přičemž proměnná core musí být nahrazena odpovídajícím názvem jádra


# Párování  SDNNT a SKC záznamů

Proces umožní napárovat DNT záznamy na SKC záznamy.  Typ procesu je `dnt_skc_pair`. Ukázka konfigurace: 

```
 "nazev_jobu": {
                   "type":"skc_type_check",
                   "cron":"quartz_cron_pattern"
  }

```


# Kontrola typů

Proces umožní kontrolovat tituly a pokud se změní typ nebo místo vydání titul vyřadit nebo uložit jako žádost pro vyřazení.  Typ procesu je `skc_type_check`. Ukázka konfigurace: 

```
 "nazev_jobu": {
                   "type":"skc_type_check",
                   "cron":"quartz_cron_pattern"
  }

```





# Znovu načtení jádra/jader

Do odpovídající adresářové struktury přehrajte obsah adresáře `solr` z distribučního zipu a v administračním rozhraní serveru SOLR najeďte na položku `Core Admin`, vyberte jádro a zvolte tlačítko `Reload` 
 
# Záloha solr jader

Po čisté instalaci se doporučuje vytvořit export solr indexů. Pokud máme k dispozici čistou instalaci, resp. tu na které nejsou žádné provozní 
data pouze provedeny harvesty z OAI setů  **SKC** a **DNT** pak je postup následující. 

1) Připravit adresářovou složku pro backup (Musí být na stejné úrovni jako složka catalog, například backup_catalog)
2) Pomocí [https://solr.apache.org/guide/8_11/making-and-restoring-backups.html](BackupAPI) zavolat příkaz na backup http://localhost:8983/solr/<core>/replication?command=backup&location=<backup_folder> 
 * Příkaz vytvoří podsložku s následujícím názvem `snapshot.<yyyyMMddHHmmssSSS>` a s kopií indexu 
2) Restore je pomocí operace restore http://localhost:8983/solr/<core>/replication?command=restore&location=<backup_folder> 

# Kontrola proti distributorum

 - Aplikace umoznuje kontrolovat zaznamy pomoci importu katalogu distributoru. 
 Aktualne podporuje xml formaty:
   distri.cz
   kosmas
   palmknihy.cz

  XML format zaznamu: 

`<ITEM>`
    `<NAME>Tintin 8 - Žezlo krále Ottokara</NAME>`
    `<EAN>9788000046518</EAN>`
    `<VAT>10%</VAT>`
    `<PRICEVAT>169,00</PRICEVAT>`
    `<AVAILABILITY>1</AVAILABILITY>`
    `<AVAILABILITY_DETAIL>77</AVAILABILITY_DETAIL>`
    `<AMOUNT_CENTRAL_AVAILABLE>0</AMOUNT_CENTRAL_AVAILABLE>`
    `<DATEEXP>2017-08-31</DATEEXP>`
    `<REPRINTING_DATE p3:nil="true" xmlns:p3="http://www.w3.org/2001/XMLSchema-instance" />`
    `<TYPE>Kniha</TYPE>`
    `<SUBTITLE p3:nil="true" xmlns:p3="http://www.w3.org/2001/XMLSchema-instance" />`
    `<AUTHOR>Hergé</AUTHOR>`
    `<ANNOTATION>Neohrožený reportér se s pejskem Filutou tentokrát vydává do Syldávie, aby tam doprovázel podivného profesora a znalce starých pečetí. Přitom narazí na spiknutí proti syldavskému králi a v krkolomné honičce pronásleduje lupiče starého žezla, bez něhož prý žádný syldavský král nemůže vládnout.</ANNOTATION>`
    `<PUBLISHING>ALBATROS</PUBLISHING>`
    `<IMAGE>https://cdn.albatrosmedia.cz/Images/Product/38272824/?width=300&amp;height=450&amp;ts=636575456798130000</IMAGE>`
    `<IMAGE_LARGE>https://cdn.albatrosmedia.cz/Images/Product/38272824/?ts=636575456798130000</IMAGE_LARGE>`
    `<PAGES>64</PAGES>`
    `<BOOKBINDING>brožovaná lepená</BOOKBINDING>`
    `<DIMENSION>220 x 290 mm</DIMENSION>`
    `<RELEASE>0</RELEASE>`
    `<EDITION p3:nil="true" xmlns:p3="http://www.w3.org/2001/XMLSchema-instance" />`
    `<LANGUAGE>čeština</LANGUAGE>`
    `<GENRE>komiks</GENRE>`
    `<CATEGORY>Komiks</CATEGORY>`
    `<AGE>8</AGE>`
    `<SERIES>Tintinova dobrodružství</SERIES>`
    `<TRANSLATOR>Kateřina Vinšová</TRANSLATOR>`
    `<INTERPRETER />`
  `</ITEM>  `

# Aktualizace dat

## Verze 1.0.3

- Úprava všech schémat v solr indexu viz [link](#znovu-načtení-jádrajader).
- Promazání dat z indexu `history`  viz [link](#smazání-dat-v-solru-catalogzadosti-atd).
- Indexace dat ze setu DNT viz [link](#import-dat).
- Spuštění procesu pro kontrolu děl oproti kramériům.  Viz [Issue 177](https://github.com/NLCR/SeznamDNNT/issues/177#issuecomment-1044594336)
- Generování alternativního linku do SKC pro díla ze DNT setu. 
   - Pro díla provázána přes čČNB existuje proces, pro procházení a generování linku do odpovídajícího objektu
   - Proces má následující konfiguraci

```                        
{
"update_aleph_link":{
   "type": "alternative_links_update",
    "cron": <cron_pattern>
}
```



## Verze 1.0.4.5

- Úprava všech schémat v solr indexu viz [link](#znovu-načtení-jádrajader).
- Spuštění importu dat  viz [link](#import-dat).
- Promazání dokumentů bez sdnnt indetifikátoru  
  * Po importu by měl mít každý nově indexovaný dokument svůj sdnnt indentifikátor. Smazané nebo zrušené záznamy z SKC je nemají a mohou se smazat: 
   `curl "http://<solr_server>:<solr_port>/solr/<core>/update/?commit=true"  -H "Content-Type: text/xml" -d "<delete><query>NOT id_sdnnt:*</query></delete>"`    
- Indexace dat ze setu DNT viz [link](#import-dat).
- Spuštění procesu pro kontrolu děl oproti kramériům.  Viz [Issue 177](https://github.com/NLCR/SeznamDNNT/issues/177#issuecomment-1044594336)
- Generování alternativního linku do SKC pro díla ze DNT setu. 
- Úprava žádostí z důvodu issue [Issue 325](https://github.com/NLCR/SeznamDNNT/issues/325). 
   `curl "http://localhost:<port>/api/account/_update_zadost` 




