# Prerekvizity

* JRE verze 11 a vyšší
* SOLR verze 8.8.2 a vyšší
* Aplikační server Apache tomcat 9.0.46 a vyšší

# Příprava serveru SOLR

Po instalaci serveru je potřeba si zkopírovat nastavení z následující adresy:

https://github.com/NLCR/SeznamDNNT/tree/0.8/solr
 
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

# Znovu načtení jádra/jader

Do odpovídající adresářové struktury přehrajte obsah adresáře `solr` z distribučního zipu a v administračním rozhraní serveru SOLR najeďte na položku `Core Admin`, vyberte jádro a zvolte tlačítko `Reload` 
 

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
  * Po importu by měl mít každý nově indexovaný dokument svůj sdnnt indentifikátor.    
- Promazání dokumentů bez sdnnt indetifikátoru  
  * Po importu by měl mít každý nově indexovaný dokument svůj sdnnt indentifikátor. Smazané nebo zrušené záznamy z SKC je nemají a mohou se smazat: 
   `curl "http://<solr_server>:<solr_port>/solr/<core>/update/?commit=true"  -H "Content-Type: text/xml" -d "<delete><query>NOT id_sdnnt:*</query></delete>"`    
- Indexace dat ze setu DNT viz [link](#import-dat).
- Spuštění procesu pro kontrolu děl oproti kramériům.  Viz [Issue 177](https://github.com/NLCR/SeznamDNNT/issues/177#issuecomment-1044594336)
- Generování alternativního linku do SKC pro díla ze DNT setu. 
- Úprava žádostí z důvodu issue [Issue 325](https://github.com/NLCR/SeznamDNNT/issues/325). 

   `curl "http://localhost:<port>/api/account/_update_zadost` 




