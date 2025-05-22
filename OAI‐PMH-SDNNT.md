- Endpoint: `https://sdnnt.nkp.cz/sdnnt/oai?`
- [Aktuální seznam poskytovaných setů](https://sdnnt.nkp.cz/sdnnt/oai?verb=ListSets)
- [Podporované formáty](https://sdnnt.nkp.cz/sdnnt/oai?verb=ListMetadataFormats): MARC21 (XML), Dilia
- [Aktuální verze OAI protokolu](https://sdnnt.nkp.cz/sdnnt/oai?verb=Identify): 2.0
- [Dokumentace k protokolu OAI-PMH](http://www.openarchives.org/OAI/openarchivesprotocol.html)
- [Významy vybraných polí v záznamu: monografie, seriály (MARC21)](https://ipk.nkp.cz/odborne-cinnosti/katalogizacni-politika/minimalni-doporucene-zaznamy-rda-marc-21-1)
<!-- nefunkční odkaz nový web https://text.nkp.cz/o-knihovne/odborne-cinnosti/zpracovani-fondu/katalogizacni-politika/minimalni-doporucene-zaznamy-rda-marc-21 -->

## Data v záznamu
### Odkazy na digitální dokumenty
- [Pole `856`](https://www.caslin.cz/caslin/spoluprace/jak-prispivat-do-sk-cr/dodavani-dat/informace-k-polim-856-a-956)
  - jsou zde zpravidla umístěny všechny odkazy na zdigitalizované dokumenty v digitálních knihovnách (bez ohledu zdali je dílo seriál nebo monografie)
```xml
<marc:datafield tag="856" ind1="4" ind2="1">
  <marc:subfield code="u">
    http://krameriusndk.nkp.cz/search/handle/uuid:1fed93e0-95e1-11e2-9a08-005056827e52
  </marc:subfield>
  <marc:subfield code="y">Digitalizovaný dokument</marc:subfield>
</marc:datafield>
```

- [Pole `911`](https://www.caslin.cz/caslin/spoluprace/jak-prispivat-do-sk-cr/standardy/spravny-zapis-udaju-v-poli-910-a-v-poli-911)
  - jsou zde umístěny odkazy, pokud je známa instituce, která dokument zdigitalizovala
  - standardně jsou zde umístěny všechny monografie (včetně vícesvazkových)
  - seriály se v tomto poli vyskytují výjimečně

```xml
<marc:datafield tag="911" ind1=" " ind2=" ">
  <marc:subfield code="a">BOA001</marc:subfield>
  <marc:subfield code="d">zdigitalizováno</marc:subfield>
  <marc:subfield code="u">
    http://krameriusndk.mzk.cz/search/handle/uuid:0fc50790-cc10-11e2-b6da-005056827e52
  </marc:subfield>
</marc:datafield>
```
- Pole `956`
  - jsou zde umístěny odkazy na jednotlivá čísla periodik nebo na jednotlivé svazky monografií

```xml
<marc:datafield tag="956" ind1=" " ind2=" ">
  <marc:subfield code="u">
    https://www.digitalniknihovna.cz/mzk/uuid/uuid:58e870e0-cf12-11e9-b075-5ef3fc9bb22f
  </marc:subfield>
  <marc:subfield code="9">["A"]</marc:subfield>
  <marc:subfield code="x">20</marc:subfield>
  <marc:subfield code="y">1969-1970</marc:subfield>
</marc:datafield>
```

### Historie stavu díla (pole `992`)

```xml
<marc:datafield tag="992" ind1=" " ind2=" ">
  <marc:subfield code="s">PA</marc:subfield>
  <marc:subfield code="a">20220901</marc:subfield>
  <marc:subfield code="b">uzivatel1</marc:subfield>
  <marc:subfield code="k"/>
  <marc:subfield code="l">dnnto</marc:subfield>
</marc:datafield>
<marc:datafield tag="992" ind1=" " ind2=" ">
  <marc:subfield code="s">N</marc:subfield>
  <marc:subfield code="a">20220905</marc:subfield>
  <marc:subfield code="b">Kurator-DC</marc:subfield>
  <marc:subfield code="k">Dostupné</marc:subfield>
</marc:datafield>
```


## Příklady dotazů 
- Vypsání jednoho záznamu: `https://sdnnt.nkp.cz/sdnnt/oai?verb=GetRecord&identifier=sdnnt.nkp.cz:63dde7f32dfb09e310b6304a08005ff2&metadataPrefix=marc21`
- Vypsání záznamů v setu: `https://sdnnt.nkp.cz/sdnnt/oai?verb=ListRecords&metadataPrefix=marc21&set=DK-DNNTT`
- Procházení setu (záznamy jsou stránkovány a jednotlivé stránky se prochází pomocí tokenu): `https://sdnnt.nkp.cz/sdnnt/oai?verb=ListRecords&metadataPrefix=marc21&set=SDNNT-ALL&resumptionToken=AoJ99Nn6hYIDPwFvYWk6YWxlcGgtbmtwLmN6OlNLQzAxLTAwMTAxOTAzOA`
  - token je k nalezení vždy na konci jedné odpovědi v tagu `<resumptionToken></resumptionToken>`
