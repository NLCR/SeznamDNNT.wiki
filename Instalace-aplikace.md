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
* notifications
* sdnnt
* user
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
 










