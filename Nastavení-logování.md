## Apache Tomcat
Logování se nastavuje v souboru: `$TOMCAT_HOME/conf/logging.properties`

### Popis konfigurace
Přidání handlaru
```
handlers = ...,<číslo><název_handleru>.org.apache.juli.AsyncFileHandler
```

Konfigurace logovacího souboru 
``` 
<číslo><název_handleru>.org.apache.juli.AsyncFileHandler.directory = <místo_uložení_souboru>
<číslo><název_handleru>.org.apache.juli.AsyncFileHandler.prefix = <název_souboru>.
<číslo><název_handleru>.org.apache.juli.AsyncFileHandler.maxDays = 10
<číslo><název_handleru>.org.apache.juli.AsyncFileHandler.encoding = UTF-8
```

Přiřazení loggeru proceduře
```
<název_loggeru>.level=<SEVERE | WARNING | INFO | CONFIG | FINE | FINER | FINEST>
<název_loggeru>.handlers=<číslo><název_handleru>.org.apache.juli.AsyncFileHandler
<název_loggeru>.useParentHandlers=true
```

Příklad: 
```properties
# Přidání handlaru
handlers = ...,7pxkram.org.apache.juli.AsyncFileHandler

# Nastavení handlaru
7pxkram.org.apache.juli.AsyncFileHandler.level = FINE
7pxkram.org.apache.juli.AsyncFileHandler.directory = ${catalina.base}/logs
7pxkram.org.apache.juli.AsyncFileHandler.prefix = kontextcheck.
7pxkram.org.apache.juli.AsyncFileHandler.maxDays = 10
7pxkram.org.apache.juli.AsyncFileHandler.encoding = UTF-8

# Přiřazení loggeru handler
krameriove_kontext_px_check.level=FINE
krameriove_kontext_px_check.handlers=7pxkram.org.apache.juli.AsyncFileHandler
krameriove_kontext_px_check.useParentHandlers=true
```

## SDNNT
Pro přiřazení loggeru proceduře je nutné přidat konfiguraci do souboru: `$TOMCAT_HOME/.sdnnt/config.json`
