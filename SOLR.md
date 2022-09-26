## Seznam všech jader v SOLR
* [autority](https://github.com/NLCR/SeznamDNNT/blob/main/solr/autority/conf/managed-schema):
* [catalog](https://github.com/NLCR/SeznamDNNT/blob/main/solr/catalog/conf/managed-schema):
* [history](https://github.com/NLCR/SeznamDNNT/blob/main/solr/history/conf/managed-schema):
* [imports](https://github.com/NLCR/SeznamDNNT/blob/main/solr/imports/conf/managed-schema):
* [imports_documents](https://github.com/NLCR/SeznamDNNT/blob/main/solr/imports_documents/conf/managed-schema):
* [notifications](https://github.com/NLCR/SeznamDNNT/blob/main/solr/notifications/conf/managed-schema):
* [users](https://github.com/NLCR/SeznamDNNT/blob/main/solr/users/conf/managed-schema):
* [shibusers](https://github.com/NLCR/SeznamDNNT/blob/main/solr/shibusers/conf/managed-schema):
* [zadost](https://github.com/NLCR/SeznamDNNT/blob/main/solr/zadost/conf/managed-schema):
* sdnnt: verze SDNNT 1.0.6 a výšší už jádro nepoužívá

## Nastavení zálohování

1. v `$SOLR_HOME/solr.xml` je nutné nastavit umístění (bez tohoto nastavení se musí použít složka data v jádru např. `$SOLR_HOME/catalog/data/my_backup`, jiná cesta není funkční)

```xml
<backup>
	<repository name="folder_name" class="org.apache.solr.core.backup.repository.LocalFileSystemRepository">
		<str name="location">path_to_repo_folder</str>
	</repository>
</backup>
```
2. zálohu spustíme příkazem: `curl http://localhost:<SOLR_PORT_výchozí_8983>/solr/<core_name>/replication?command=backup`
- Pro podrobnější informace viz [SOLR 8.11 dokumentace](https://solr.apache.org/guide/8_11/making-and-restoring-backups.html)

## Obnova zálohy 

