### Datamodell

**Kilde:** [JSON Schema](inputs/bunnsedimenter-dannelse-detaljert/bunnsedimenter-dannelse-detaljert.feature_types.json)





<a href="bunnsedimenter-dannelse-detaljert_feature_catalogue.png" title="Klikk for stor visning"><img src="bunnsedimenter-dannelse-detaljert_feature_catalogue.png" alt="Datamodell Bunnsedimenter dannelse detaljert" style="max-width: 100%; height: auto;" /></a>

#### Dataavgrensning

Generell avgrensningslinje, f.eks. mellom datasett med ulik kvalitet, innhold eller detaljering

Geometri:<br />Elementtype: feature<br />Type: geometry-linestring<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4258"><http://www.opengis.net/def/crs/EPSG/0/4258></a><br />Koordinatreferansesystem (crs):<br />• #/crs<br />• <a href="http://www.opengis.net/def/crs/OGC/1.3/CRS84"><http://www.opengis.net/def/crs/OGC/1.3/CRS84></a>

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry-linestring</td>
      <td></td>
    </tr>
    <tr>
      <td>lokalid</td>
      <td>Lokal identifikator for objektet, tildelt av dataleverandør/dataforvalter, og unik innenfor datasettet<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>første<wbr />Digitaliseringsdato</td>
      <td>Dato når en representasjon av objektet i digital form første gang ble etablert<br />Merknad:<br />FørsteDigitaliseringsdato kan skille seg fra førsteDatafangstdato ved at den første datafangsten skjedde analogt og gjort om til digital form senere i en produksjonsprosess.<br />Eventuelt at innlegging i databasen skjedde på et senere tidspunkt enn registreringen /observasjonen / målingen av objektet.<br />OGC-rolle: primary-instant</td>
      <td>date (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>Dato for siste endring på objektetdataene<br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>date (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>Dato for uttak fra en database<br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>date (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>temakvalitet</td>
      <td>Kvaliteten på registrering/kartlegging av tema sett i forhold til faktiske forhold i naturen. Ulik tematisk oppløsning/generaliseringsgrad kan være styrt av temaets samfunnsmessige betydning, områdets arealmessige betydning eller prosjektets økonomi. Med nøyaktighet i denne sammenheng menes hvor korrekt registreringen avspeiler objektets posisjon i naturen og presisjonen i valg av tematisk innhold i forhold til generalisering<br /><br />Merknad: Tematisk oppløsning/generaliseringsgrad kan være styrt av temaets samfunnsmessige betydning, områdets arealmessige betydning eller prosjektets målsetning</td>
      <td><a href="#kodeliste-temakvalitet">Temakvalitet</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>geol<wbr />Pavisningstype</td>
      <td>Hvor sikkert et geologisk objekt er påvist i terrenget, eller hvilken metode som ligger til grunn for å påvisningen/registreringen.</td>
      <td><a href="#kodeliste-geolpavisningstype">Geol<wbr />Pavisningstype</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>geol<wbr />Pavisningstype<wbr />Navn</td>
      <td>Hvor sikkert et geologisk objekt er påvist i terrenget, eller hvilken metode som ligger til grunn for å påvisningen/registreringen.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>Beskrivelse av kvaliteten på stedfestingen<br />Merknad: Denne er identisk med ..KVALITET i tidligere versjoner av SOSI.</td>
      <td>Posisjonskvalitet<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>Kode på metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Navn</td>
      <td>Navn på metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>Punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i cm</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>medium</td>
      <td>Objektets beliggenhet i forhold til jordoverflaten<br />Eksempel:<br />På bro, i tunnel, inne i et bygningsmessig anlegg, etc.</td>
      <td><a href="#kodeliste-medium">Medium</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>medium<wbr />Navn</td>
      <td>Objektets beliggenhet i forhold til jordoverflaten<br />Eksempel:<br />På bro, i tunnel, inne i et bygningsmessig anlegg, etc.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>Referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### FiktivDelelinje

Linje for å dele opp store flateobjekter<br />Merknad:<br />En del produktspesifikasjoner benytter spesifikke fiktive delelinjer.

Geometri:<br />Elementtype: feature<br />Type: geometry-linestring<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4258"><http://www.opengis.net/def/crs/EPSG/0/4258></a><br />Koordinatreferansesystem (crs):<br />• #/crs

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry-linestring</td>
      <td></td>
    </tr>
    <tr>
      <td>lokalid</td>
      <td>Lokal identifikator for objektet, tildelt av dataleverandør/dataforvalter, og unik innenfor datasettet<br />OGC-rolle: id</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### GeolAvgrLinje

Generell avgrensning av geologisk objekt<br />-- Definition --<br />General delimitation of geological object

Geometri:<br />Elementtype: feature<br />Type: geometry-linestring<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4258"><http://www.opengis.net/def/crs/EPSG/0/4258></a><br />Koordinatreferansesystem (crs):<br />• #/crs

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry-linestring</td>
      <td></td>
    </tr>
    <tr>
      <td>lokalid</td>
      <td>Lokal identifikator for objektet, tildelt av dataleverandør/dataforvalter, og unik innenfor datasettet<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>første<wbr />Digitaliseringsdato</td>
      <td>Dato når en representasjon av objektet i digital form første gang ble etablert<br />Merknad:<br />FørsteDigitaliseringsdato kan skille seg fra førsteDatafangstdato ved at den første datafangsten skjedde analogt og gjort om til digital form senere i en produksjonsprosess.<br />Eventuelt at innlegging i databasen skjedde på et senere tidspunkt enn registreringen /observasjonen / målingen av objektet.<br />OGC-rolle: primary-instant</td>
      <td>date (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>Dato for siste endring på objektetdataene<br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>date (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>Dato for uttak fra en database<br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>date (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>temakvalitet</td>
      <td>Kvaliteten på registrering/kartlegging av tema sett i forhold til faktiske forhold i naturen. Ulik tematisk oppløsning/generaliseringsgrad kan være styrt av temaets samfunnsmessige betydning, områdets arealmessige betydning eller prosjektets økonomi. Med nøyaktighet i denne sammenheng menes hvor korrekt registreringen avspeiler objektets posisjon i naturen og presisjonen i valg av tematisk innhold i forhold til generalisering<br /><br />Merknad: Tematisk oppløsning/generaliseringsgrad kan være styrt av temaets samfunnsmessige betydning, områdets arealmessige betydning eller prosjektets målsetning</td>
      <td><a href="#kodeliste-temakvalitet">Temakvalitet</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>geol<wbr />Pavisningstype</td>
      <td>Hvor sikkert et geologisk objekt er påvist i terrenget, eller hvilken metode som ligger til grunn for å påvisningen/registreringen.</td>
      <td><a href="#kodeliste-geolpavisningstype">Geol<wbr />Pavisningstype</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>geol<wbr />Pavisningstype<wbr />Navn</td>
      <td>Hvor sikkert et geologisk objekt er påvist i terrenget, eller hvilken metode som ligger til grunn for å påvisningen/registreringen.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>Beskrivelse av kvaliteten på stedfestingen<br />Merknad: Denne er identisk med ..KVALITET i tidligere versjoner av SOSI.</td>
      <td>Posisjonskvalitet<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>Kode på metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Navn</td>
      <td>Navn på metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>Punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i cm</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>medium</td>
      <td>Objektets beliggenhet i forhold til jordoverflaten<br />Eksempel:<br />På bro, i tunnel, inne i et bygningsmessig anlegg, etc.</td>
      <td><a href="#kodeliste-medium">Medium</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>medium<wbr />Navn</td>
      <td>Objektets beliggenhet i forhold til jordoverflaten<br />Eksempel:<br />På bro, i tunnel, inne i et bygningsmessig anlegg, etc.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>Referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### LosmasseFlate

Areal hvor løsmasser/sedimenter har samme kornstørrelse<br />Merknad:<br />Kornstørrelseflate må ha enten sedKornstorrelse eller losmKornstorrelse, sedKornstorrelse gjelder for kartlegging marint/i sjø - mens losmKornstorrelse gjelder for kartlegging på land.

Geometri:<br />Elementtype: feature<br />Type: geometry-polygon<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4258"><http://www.opengis.net/def/crs/EPSG/0/4258></a><br />Koordinatreferansesystem (crs):<br />• #/crs<br />• <a href="http://www.opengis.net/def/crs/OGC/1.3/CRS84"><http://www.opengis.net/def/crs/OGC/1.3/CRS84></a>

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry-polygon</td>
      <td></td>
    </tr>
    <tr>
      <td>lokalid</td>
      <td>Lokal identifikator for objektet, tildelt av dataleverandør/dataforvalter, og unik innenfor datasettet<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>Dato for uttak fra en database<br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.<br />OGC-rolle: primary-instant</td>
      <td>date (string)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>første<wbr />Digitaliseringsdato</td>
      <td>Dato når en representasjon av objektet i digital form første gang ble etablert<br />Merknad:<br />FørsteDigitaliseringsdato kan skille seg fra førsteDatafangstdato ved at den første datafangsten skjedde analogt og gjort om til digital form senere i en produksjonsprosess.<br />Eventuelt at innlegging i databasen skjedde på et senere tidspunkt enn registreringen /observasjonen / målingen av objektet.</td>
      <td>date (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>losmassetype</td>
      <td>Kvartærgeologiske løsmassetyper (jordartstyper)</td>
      <td><a href="#kodeliste-losmassetype">Losmassetype</a><br />(enumerering)</td>
      <td>1..1</td>
    </tr>
    <tr>
      <td>losmassetype<wbr />Navn</td>
      <td>Kvartærgeologiske løsmassetyper (jordartstyper)</td>
      <td>string</td>
      <td>1..1</td>
    </tr>
  </tbody>
</table>

#### LosmasseGrense

Avgrensning av ulike typer løsmasser (jordarter)

Geometri:<br />Elementtype: feature<br />Type: geometry-linestring<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4258"><http://www.opengis.net/def/crs/EPSG/0/4258></a><br />Koordinatreferansesystem (crs):<br />• #/crs<br />• <a href="http://www.opengis.net/def/crs/OGC/1.3/CRS84"><http://www.opengis.net/def/crs/OGC/1.3/CRS84></a>

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry-linestring</td>
      <td></td>
    </tr>
    <tr>
      <td>lokalid</td>
      <td>Lokal identifikator for objektet, tildelt av dataleverandør/dataforvalter, og unik innenfor datasettet<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>Lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>Navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br />Eksempel: NO for Norge.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>Identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>første<wbr />Digitaliseringsdato</td>
      <td>Dato når en representasjon av objektet i digital form første gang ble etablert<br />Merknad:<br />FørsteDigitaliseringsdato kan skille seg fra førsteDatafangstdato ved at den første datafangsten skjedde analogt og gjort om til digital form senere i en produksjonsprosess.<br />Eventuelt at innlegging i databasen skjedde på et senere tidspunkt enn registreringen /observasjonen / målingen av objektet.<br />OGC-rolle: primary-instant</td>
      <td>date (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>Dato for siste endring på objektetdataene<br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>date (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>Dato for uttak fra en database<br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>date (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>temakvalitet</td>
      <td>Kvaliteten på registrering/kartlegging av tema sett i forhold til faktiske forhold i naturen. Ulik tematisk oppløsning/generaliseringsgrad kan være styrt av temaets samfunnsmessige betydning, områdets arealmessige betydning eller prosjektets økonomi. Med nøyaktighet i denne sammenheng menes hvor korrekt registreringen avspeiler objektets posisjon i naturen og presisjonen i valg av tematisk innhold i forhold til generalisering<br /><br />Merknad: Tematisk oppløsning/generaliseringsgrad kan være styrt av temaets samfunnsmessige betydning, områdets arealmessige betydning eller prosjektets målsetning</td>
      <td><a href="#kodeliste-temakvalitet">Temakvalitet</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>geol<wbr />Pavisningstype</td>
      <td>Hvor sikkert et geologisk objekt er påvist i terrenget, eller hvilken metode som ligger til grunn for å påvisningen/registreringen.</td>
      <td><a href="#kodeliste-geolpavisningstype">Geol<wbr />Pavisningstype</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>geol<wbr />Pavisningstype<wbr />Navn</td>
      <td>Hvor sikkert et geologisk objekt er påvist i terrenget, eller hvilken metode som ligger til grunn for å påvisningen/registreringen.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>Beskrivelse av kvaliteten på stedfestingen<br />Merknad: Denne er identisk med ..KVALITET i tidligere versjoner av SOSI.</td>
      <td>Posisjonskvalitet<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>Kode på metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode<wbr />Navn</td>
      <td>Navn på metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>Punktstandardavviket i grunnriss for punkter samt tverravvik for linjer<br />Merknad:<br />Oppgitt i cm</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>medium</td>
      <td>Objektets beliggenhet i forhold til jordoverflaten<br />Eksempel:<br />På bro, i tunnel, inne i et bygningsmessig anlegg, etc.</td>
      <td><a href="#kodeliste-medium">Medium</a><br />(enumerering)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>medium<wbr />Navn</td>
      <td>Objektets beliggenhet i forhold til jordoverflaten<br />Eksempel:<br />På bro, i tunnel, inne i et bygningsmessig anlegg, etc.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>Referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

### Kodelister

#### <a id="kodeliste-temakvalitet"></a>«Enumeration» Temakvalitet

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>dårlig</td>
      <td>Dårlig</td>
      <td></td>
    </tr>
    <tr>
      <td>god</td>
      <td>God</td>
      <td></td>
    </tr>
    <tr>
      <td>megetGod</td>
      <td>Meget god</td>
      <td></td>
    </tr>
    <tr>
      <td>noeDårlig</td>
      <td>Noe dårlig</td>
      <td></td>
    </tr>
    <tr>
      <td>noksåGod</td>
      <td>Nokså god</td>
      <td></td>
    </tr>
    <tr>
      <td>særdelesGod</td>
      <td>Særdeles god</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-geolpavisningstype"></a>«Enumeration» GeolPavisningstype

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td></td>
      <td>Ikke spesifisert</td>
      <td>0</td>
    </tr>
    <tr>
      <td></td>
      <td>Sikker påvisning/observasjon</td>
      <td>1</td>
    </tr>
    <tr>
      <td></td>
      <td>Avgrensning ikke basert på geologi</td>
      <td>10</td>
    </tr>
    <tr>
      <td></td>
      <td>Avgrensning basert på geofysiske data/metoder verifisert ved prøvetaking</td>
      <td>11</td>
    </tr>
    <tr>
      <td></td>
      <td>Avgrensning basert på tolkning av tilgjengelige geologiske/geofysiske data av varierende oppløsning, litteratur og kart</td>
      <td>12</td>
    </tr>
    <tr>
      <td></td>
      <td>Avgrensning basert på geologisk observasjon i felt, prøvetaking og analyser</td>
      <td>13</td>
    </tr>
    <tr>
      <td></td>
      <td>Tolket avgrensning basert på tilgjengelig geologisk kartlegging</td>
      <td>14</td>
    </tr>
    <tr>
      <td></td>
      <td>Usikker påvisning/observasjon</td>
      <td>2</td>
    </tr>
    <tr>
      <td></td>
      <td>Avgrensning basert på prøvetaking</td>
      <td>21</td>
    </tr>
    <tr>
      <td></td>
      <td>Avgrensning basert på seismikk</td>
      <td>22</td>
    </tr>
    <tr>
      <td></td>
      <td>Avgrensning basert på detaljerte dybdedata</td>
      <td>23</td>
    </tr>
    <tr>
      <td></td>
      <td>Avgrensning basert på backscatter data/sidescan sonar</td>
      <td>24</td>
    </tr>
    <tr>
      <td></td>
      <td>Avgrensning basert på prøvetaking og akustiske data/metoder</td>
      <td>25</td>
    </tr>
    <tr>
      <td></td>
      <td>Avgrensning basert på akustiske data/metoder</td>
      <td>26</td>
    </tr>
    <tr>
      <td></td>
      <td>Avgrensning basert på flere metoder/datatyper</td>
      <td>27</td>
    </tr>
    <tr>
      <td></td>
      <td>Avgrensning basert på undervannsfoto og/eller -video</td>
      <td>28</td>
    </tr>
    <tr>
      <td></td>
      <td>Avgrensning basert på akustiske data/metoder verifisert ved prøvetaking, foto o.l.</td>
      <td>29</td>
    </tr>
    <tr>
      <td></td>
      <td>Konstruert avgrensning</td>
      <td>3</td>
    </tr>
    <tr>
      <td></td>
      <td>Avgrensning basert på tolkning av tilgjengelige batymetriske data, litteratur og kart</td>
      <td>30</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>31</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>32</td>
    </tr>
    <tr>
      <td></td>
      <td>Geofysisk tolket grense</td>
      <td>4</td>
    </tr>
    <tr>
      <td></td>
      <td>Dårlig synlig avgrensning i terrenget</td>
      <td>5</td>
    </tr>
    <tr>
      <td></td>
      <td>Overgangsmessig grense</td>
      <td>6</td>
    </tr>
    <tr>
      <td></td>
      <td>Tolket avgrensning/registrering</td>
      <td>7</td>
    </tr>
    <tr>
      <td></td>
      <td>Flyfototolket objekt eller delobjekt</td>
      <td>8</td>
    </tr>
    <tr>
      <td></td>
      <td>Observasjon med usikker geografisk beliggenhet</td>
      <td>9</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-målemetode"></a>«Enumeration» Målemetode

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td></td>
      <td>Terrengmålt</td>
      <td>10</td>
    </tr>
    <tr>
      <td></td>
      <td>Totalstasjon</td>
      <td>11</td>
    </tr>
    <tr>
      <td></td>
      <td>Teodolitt med elektronisk avstandsmåler</td>
      <td>12</td>
    </tr>
    <tr>
      <td></td>
      <td>Teodolitt med målebånd</td>
      <td>13</td>
    </tr>
    <tr>
      <td></td>
      <td>Ortogonalmetoden</td>
      <td>14</td>
    </tr>
    <tr>
      <td></td>
      <td>Utmål</td>
      <td>15</td>
    </tr>
    <tr>
      <td></td>
      <td>Tatt fra plan</td>
      <td>18</td>
    </tr>
    <tr>
      <td></td>
      <td>Annet</td>
      <td>19</td>
    </tr>
    <tr>
      <td></td>
      <td>Stereoinstrument</td>
      <td>20</td>
    </tr>
    <tr>
      <td></td>
      <td>Aerotriangulert</td>
      <td>21</td>
    </tr>
    <tr>
      <td></td>
      <td>Analytisk plotter</td>
      <td>22</td>
    </tr>
    <tr>
      <td></td>
      <td>Autograf - vanlig registrering</td>
      <td>23</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalt stereoinstrument</td>
      <td>24</td>
    </tr>
    <tr>
      <td></td>
      <td>Scannet fra kart</td>
      <td>30</td>
    </tr>
    <tr>
      <td></td>
      <td>Scannet fra blyantoriginal</td>
      <td>31</td>
    </tr>
    <tr>
      <td></td>
      <td>Scannet fra rissefolie</td>
      <td>32</td>
    </tr>
    <tr>
      <td></td>
      <td>Scannet fra transparent folie - god kvalitet</td>
      <td>33</td>
    </tr>
    <tr>
      <td></td>
      <td>Scannet fra transparent folie - mindre god kvalitet</td>
      <td>34</td>
    </tr>
    <tr>
      <td></td>
      <td>Scannet fra papirkopi</td>
      <td>35</td>
    </tr>
    <tr>
      <td></td>
      <td>Flybåren laserscanner</td>
      <td>36</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>37</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>38</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert på dig.bord fra ortofoto/flybilde</td>
      <td>40</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert fra ortofoto - film</td>
      <td>41</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert fra ortofoto - fotokopi</td>
      <td>42</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert fra flybilde - monodigitalisert fra film</td>
      <td>43</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert fra flybilde - monodigitalisert fra fotokopi</td>
      <td>44</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert fra ortofoto</td>
      <td>45</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert på skjerm fra satellittbilde</td>
      <td>46</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert på skjerm fra andre digitale rasterdata</td>
      <td>47</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>48</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>49</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert på dig.bord fra strek-kart</td>
      <td>50</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert på dig.bord fra blyantoriginal</td>
      <td>51</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert på dig.bord fra rissefolie</td>
      <td>52</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert på dig.bord fra transparent film - god kvalitet</td>
      <td>53</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert på dig.bord fra transparent film - mindre god kvalitet</td>
      <td>54</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert på dig.bord fra papirkopi</td>
      <td>55</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert på skjerm fra scannet samkopi (Raster)</td>
      <td>56</td>
    </tr>
    <tr>
      <td></td>
      <td>Genererte data (interpolasjon)</td>
      <td>60</td>
    </tr>
    <tr>
      <td></td>
      <td>Generert i terrengmodell</td>
      <td>61</td>
    </tr>
    <tr>
      <td></td>
      <td>Vektet middel</td>
      <td>62</td>
    </tr>
    <tr>
      <td></td>
      <td>Generert sirkelgeometri</td>
      <td>63</td>
    </tr>
    <tr>
      <td></td>
      <td>Generalisert</td>
      <td>64</td>
    </tr>
    <tr>
      <td></td>
      <td>Generert sentralpunkt</td>
      <td>65</td>
    </tr>
    <tr>
      <td></td>
      <td>Sammenknytningspunkt/randpunkt</td>
      <td>66</td>
    </tr>
    <tr>
      <td></td>
      <td>Koordinater hentet fra GAB</td>
      <td>67</td>
    </tr>
    <tr>
      <td></td>
      <td>Koordinater hentet fra JREG</td>
      <td>68</td>
    </tr>
    <tr>
      <td></td>
      <td>Beregnet</td>
      <td>69</td>
    </tr>
    <tr>
      <td></td>
      <td>Spesielle metoder</td>
      <td>70</td>
    </tr>
    <tr>
      <td></td>
      <td>Målt med stikkstang</td>
      <td>71</td>
    </tr>
    <tr>
      <td></td>
      <td>Målt med waterstang</td>
      <td>72</td>
    </tr>
    <tr>
      <td></td>
      <td>Målt med målehjul</td>
      <td>73</td>
    </tr>
    <tr>
      <td></td>
      <td>Målt med stigningsmåler</td>
      <td>74</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>77</td>
    </tr>
    <tr>
      <td></td>
      <td>Fastsatt ved dom eller kongelig resolusjon</td>
      <td>78</td>
    </tr>
    <tr>
      <td></td>
      <td>Annen spesiell metode (spesifiseres i filhode)</td>
      <td>79</td>
    </tr>
    <tr>
      <td></td>
      <td>Frihåndstegning</td>
      <td>80</td>
    </tr>
    <tr>
      <td></td>
      <td>Digitalisert fra krokering på kart</td>
      <td>81</td>
    </tr>
    <tr>
      <td></td>
      <td>Direkte innlagt på skjerm</td>
      <td>82</td>
    </tr>
    <tr>
      <td></td>
      <td>Treghetsstedfesting</td>
      <td>90</td>
    </tr>
    <tr>
      <td></td>
      <td>GPS Kodemåling, relative målinger</td>
      <td>91</td>
    </tr>
    <tr>
      <td></td>
      <td>GPS Kodemåling, enkeltmålinger</td>
      <td>92</td>
    </tr>
    <tr>
      <td></td>
      <td>GPS Fasemåling, statisk måling</td>
      <td>93</td>
    </tr>
    <tr>
      <td></td>
      <td>GPS Fasemåling, andre metoder (utenom RTK)</td>
      <td>94</td>
    </tr>
    <tr>
      <td></td>
      <td>Kombinasjon av GPS/Treghet</td>
      <td>95</td>
    </tr>
    <tr>
      <td></td>
      <td>GPS Fasemåling RTK (Realtids kinematisk måling)</td>
      <td>96</td>
    </tr>
    <tr>
      <td></td>
      <td>GPS Fasemåling, float-løsning</td>
      <td>97</td>
    </tr>
    <tr>
      <td></td>
      <td>Ukjent målemetode</td>
      <td>99</td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-medium"></a>«Enumeration» Medium

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>B</td>
      <td>I bygning/bygningsmessig anlegg</td>
      <td></td>
    </tr>
    <tr>
      <td>D</td>
      <td>Tidvis under vann</td>
      <td></td>
    </tr>
    <tr>
      <td>I</td>
      <td>På isbre</td>
      <td></td>
    </tr>
    <tr>
      <td>J</td>
      <td>Under isbre</td>
      <td></td>
    </tr>
    <tr>
      <td>L</td>
      <td>I luft</td>
      <td></td>
    </tr>
    <tr>
      <td>O</td>
      <td>På vannoverflaten</td>
      <td></td>
    </tr>
    <tr>
      <td>S</td>
      <td>På sjøbunnen</td>
      <td></td>
    </tr>
    <tr>
      <td>T</td>
      <td>På terrenget/på bakkenivå</td>
      <td></td>
    </tr>
    <tr>
      <td>U</td>
      <td>Under terrenget</td>
      <td></td>
    </tr>
    <tr>
      <td>V</td>
      <td>Alltid i vann</td>
      <td></td>
    </tr>
    <tr>
      <td>W</td>
      <td>Under sjøbunnen</td>
      <td></td>
    </tr>
    <tr>
      <td>X</td>
      <td>Ukjent</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-losmassetype"></a>«Enumeration» Losmassetype

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td></td>
      <td>Løsmasser/berggrunn under vann, uspesifisert</td>
      <td>1</td>
    </tr>
    <tr>
      <td></td>
      <td>Morenemateriale, uspesifisert</td>
      <td>10</td>
    </tr>
    <tr>
      <td></td>
      <td>Tynt dekke av organisk materiale over berggrunn</td>
      <td>100</td>
    </tr>
    <tr>
      <td></td>
      <td>Usammenhengende eller tynt løsmassedekke over berggrunnen, flere løsmassetyper, uspesifisert</td>
      <td>101</td>
    </tr>
    <tr>
      <td></td>
      <td>Sammenhengende løsmassedekke av flere jordarter</td>
      <td>102</td>
    </tr>
    <tr>
      <td></td>
      <td>Morenemateriale, sammenhengende dekke, stedvis med stor mektighet</td>
      <td>11</td>
    </tr>
    <tr>
      <td></td>
      <td>Bart fjell/fjell med tynt torvdekke, uspesifisert</td>
      <td>110</td>
    </tr>
    <tr>
      <td></td>
      <td>Morenemateriale, usammenhengende eller tynt dekke over berggrunnen</td>
      <td>12</td>
    </tr>
    <tr>
      <td></td>
      <td>Fyllmasse (antropogent materiale)</td>
      <td>120</td>
    </tr>
    <tr>
      <td></td>
      <td>Steintipp</td>
      <td>121</td>
    </tr>
    <tr>
      <td></td>
      <td>Menneskepåvirket materiale, ikke nærmere spesifisert</td>
      <td>122</td>
    </tr>
    <tr>
      <td></td>
      <td>Moreneleire</td>
      <td>13</td>
    </tr>
    <tr>
      <td></td>
      <td>Bart fjell</td>
      <td>130</td>
    </tr>
    <tr>
      <td></td>
      <td>Avsmeltningsmorene (Ablasjonsmorene)</td>
      <td>14</td>
    </tr>
    <tr>
      <td></td>
      <td>Bart fjell/fjell med usammenhengende eller tynt løsmassedekke</td>
      <td>140</td>
    </tr>
    <tr>
      <td></td>
      <td>Randmorene/randmorenesone</td>
      <td>15</td>
    </tr>
    <tr>
      <td></td>
      <td>Harde sedimenter eller sedimentære bergarter (maringeologi)</td>
      <td>150</td>
    </tr>
    <tr>
      <td></td>
      <td>Drumlin</td>
      <td>16</td>
    </tr>
    <tr>
      <td></td>
      <td>Rogenmorene</td>
      <td>17</td>
    </tr>
    <tr>
      <td></td>
      <td>Breelvavsetning (Glasifluvial avsetning)</td>
      <td>20</td>
    </tr>
    <tr>
      <td></td>
      <td>Marin suspensjonsavsetning (maringeologi)</td>
      <td>200</td>
    </tr>
    <tr>
      <td></td>
      <td>Marin bunnstrømavsetning (maringeologi)</td>
      <td>201</td>
    </tr>
    <tr>
      <td></td>
      <td>Glasimarin avsetning (maringeologi)</td>
      <td>202</td>
    </tr>
    <tr>
      <td></td>
      <td>Iskontaktavsetning (maringeologi)</td>
      <td>203</td>
    </tr>
    <tr>
      <td></td>
      <td>Utvaskingslag (maringeologi)</td>
      <td>204</td>
    </tr>
    <tr>
      <td></td>
      <td>Glasifluvial deltaavsetning (maringeologi)</td>
      <td>205</td>
    </tr>
    <tr>
      <td></td>
      <td>Fluvial deltaavsetning (maringeologi)</td>
      <td>206</td>
    </tr>
    <tr>
      <td></td>
      <td>Tidevannsavsetning (maringeologi)</td>
      <td>207</td>
    </tr>
    <tr>
      <td></td>
      <td>Estuarin avsetning (maringeologi)</td>
      <td>208</td>
    </tr>
    <tr>
      <td></td>
      <td>Levé avsetning (maringeologi)</td>
      <td>209</td>
    </tr>
    <tr>
      <td></td>
      <td>Breelv- og elveavsetning</td>
      <td>21</td>
    </tr>
    <tr>
      <td></td>
      <td>Grunnmarin avsetning (maringeologi)</td>
      <td>210</td>
    </tr>
    <tr>
      <td></td>
      <td>Konturittavsetning (maringeologi)</td>
      <td>211</td>
    </tr>
    <tr>
      <td></td>
      <td>Turbidittavsetning (maringeologi)</td>
      <td>212</td>
    </tr>
    <tr>
      <td></td>
      <td>Debrisstrømavsetning (maringeologi)</td>
      <td>213</td>
    </tr>
    <tr>
      <td></td>
      <td>Undersjøisk vifteavsetning (maringeologi)</td>
      <td>214</td>
    </tr>
    <tr>
      <td></td>
      <td>Kanalsavsetning (maringeologi)</td>
      <td>215</td>
    </tr>
    <tr>
      <td></td>
      <td>Dypmarin avsetning (maringeologi)</td>
      <td>216</td>
    </tr>
    <tr>
      <td></td>
      <td>Bioklastisk avsetning (maringeologi)</td>
      <td>217</td>
    </tr>
    <tr>
      <td></td>
      <td>Vulkanosedimentær avsetning (maringeologi)</td>
      <td>218</td>
    </tr>
    <tr>
      <td></td>
      <td>Lagdelte sedimenter (&gt;1 m) over debrisstrøm (maringeologi)</td>
      <td>219</td>
    </tr>
    <tr>
      <td></td>
      <td>Ryggformet breelvavsetning (Esker)</td>
      <td>22</td>
    </tr>
    <tr>
      <td></td>
      <td>Karbonatskorpe (maringeologi)</td>
      <td>220</td>
    </tr>
    <tr>
      <td></td>
      <td>Haugformet breelvavsetning (Kame)</td>
      <td>23</td>
    </tr>
    <tr>
      <td></td>
      <td>Morene med tynt dekke av glasimarine sedimenter (maringeologi)</td>
      <td>230</td>
    </tr>
    <tr>
      <td></td>
      <td>Morene med tynt dekke av finkornige sedimenter (maringeologi)</td>
      <td>231</td>
    </tr>
    <tr>
      <td></td>
      <td>Skredmateriale, dekket av yngre sedimenter (maringeologi)</td>
      <td>240</td>
    </tr>
    <tr>
      <td></td>
      <td>Skredmateriale, delvis dekket av yngre sedimenter (maringeologi)</td>
      <td>241</td>
    </tr>
    <tr>
      <td></td>
      <td>Skredmateriale og hemipelagiske avsetninger (maringeologi)</td>
      <td>242</td>
    </tr>
    <tr>
      <td></td>
      <td>Uspesifisert marin avsetning (maringeologi)</td>
      <td>250</td>
    </tr>
    <tr>
      <td></td>
      <td>Bresjø- eller brekammeravsetning (Glasilakustrin avsetning)</td>
      <td>30</td>
    </tr>
    <tr>
      <td></td>
      <td>Jord- og flomskredavsetning</td>
      <td>301</td>
    </tr>
    <tr>
      <td></td>
      <td>Jord- og flomskredavsetning, usammenhengende eller tynt dekke</td>
      <td>302</td>
    </tr>
    <tr>
      <td></td>
      <td>Leirskredavsetning, stedvis med stor mektighet</td>
      <td>303</td>
    </tr>
    <tr>
      <td></td>
      <td>Leirskredavsetning, usammenhengende eller tynt dekke over berggrunnen</td>
      <td>304</td>
    </tr>
    <tr>
      <td></td>
      <td>Fjellskredavsetning, stedvis med stor mektighet</td>
      <td>305</td>
    </tr>
    <tr>
      <td></td>
      <td>Fjellskredavsetning, usammenhengende eller tynt dekke</td>
      <td>306</td>
    </tr>
    <tr>
      <td></td>
      <td>Steinsprangavsetning, stedvis med stor mektighet</td>
      <td>307</td>
    </tr>
    <tr>
      <td></td>
      <td>Steinsprangavsetning, usammenhengende eller tynt dekke</td>
      <td>308</td>
    </tr>
    <tr>
      <td></td>
      <td>Snøskredavsetning, stedvis med stor mektighet</td>
      <td>309</td>
    </tr>
    <tr>
      <td></td>
      <td>Breelv- og bresjø-/brekammeravsetning (Glasifluvial og glasilakustrin avsetning)</td>
      <td>31</td>
    </tr>
    <tr>
      <td></td>
      <td>Snøskredavsetning, usammenhengende eller tynt dekke</td>
      <td>310</td>
    </tr>
    <tr>
      <td></td>
      <td>Steinskredavsetning, stedvis med stor mektighet</td>
      <td>311</td>
    </tr>
    <tr>
      <td></td>
      <td>Steinskredavsetning, usammenhengende eller tynt dekke</td>
      <td>312</td>
    </tr>
    <tr>
      <td></td>
      <td>Snø- og jordskredavsetning, stedvis med stor mektighet</td>
      <td>313</td>
    </tr>
    <tr>
      <td></td>
      <td>Snø- og jordskredavsetning, usammenhengende eller tynt dekke</td>
      <td>314</td>
    </tr>
    <tr>
      <td></td>
      <td>Jordskred- og steinsprangavsetning, stedvis med stor mektighet</td>
      <td>315</td>
    </tr>
    <tr>
      <td></td>
      <td>Jordskred- og steinsprangavsetning, usammenhengende eller tynt dekke</td>
      <td>316</td>
    </tr>
    <tr>
      <td></td>
      <td>Snø- og steinsprangavsetning, stedvis med stor mektighet</td>
      <td>317</td>
    </tr>
    <tr>
      <td></td>
      <td>Snø- og steinsprangavsetning, usammenhengende eller tynt dekke</td>
      <td>318</td>
    </tr>
    <tr>
      <td></td>
      <td>Sigejord med høyt organisk innhold</td>
      <td>320</td>
    </tr>
    <tr>
      <td></td>
      <td>Steinrikt, sigende skråningsmateriale</td>
      <td>321</td>
    </tr>
    <tr>
      <td></td>
      <td>Innsjøavsetning (Lakustrin avsetning)</td>
      <td>35</td>
    </tr>
    <tr>
      <td></td>
      <td>Bresjø-/brekammer- og innsjøavsetning (Glasilakustrin og lakustrin avsetning)</td>
      <td>36</td>
    </tr>
    <tr>
      <td></td>
      <td>Strandavsetning innsjø og/eller bresjø</td>
      <td>37</td>
    </tr>
    <tr>
      <td></td>
      <td>Hav- og fjordavsetning, uspesifisert</td>
      <td>40</td>
    </tr>
    <tr>
      <td></td>
      <td>Hav- og fjordavsetning, sammenhengende dekke, stedvis med stor mektighet</td>
      <td>41</td>
    </tr>
    <tr>
      <td></td>
      <td>Marin strandavsetning, sammenhengende dekke</td>
      <td>42</td>
    </tr>
    <tr>
      <td></td>
      <td>Hav-, fjord- og strandavsetning, usammenhengende eller tynt dekke over berggrunnen</td>
      <td>43</td>
    </tr>
    <tr>
      <td></td>
      <td>Skjellsand (maringeologi)</td>
      <td>44</td>
    </tr>
    <tr>
      <td></td>
      <td>Marin gytje</td>
      <td>45</td>
    </tr>
    <tr>
      <td></td>
      <td>Elve- og bekkeavsetning (Fluvial avsetning)</td>
      <td>50</td>
    </tr>
    <tr>
      <td></td>
      <td>Elveavsetning, sammenhengende dekke</td>
      <td>51</td>
    </tr>
    <tr>
      <td></td>
      <td>Elve- og bekkeavsetning, usammenhengende eller tynt dekke</td>
      <td>52</td>
    </tr>
    <tr>
      <td></td>
      <td>Flomavsetning fra bresjøtapping, uspesifisert</td>
      <td>53</td>
    </tr>
    <tr>
      <td></td>
      <td>Flomavsetning fra bresjøtapping, sammenhengende</td>
      <td>54</td>
    </tr>
    <tr>
      <td></td>
      <td>Flomavsetning fra bresjøtapping, usammenhengende eller tynt dekke over berggrunnen</td>
      <td>55</td>
    </tr>
    <tr>
      <td></td>
      <td>Flomavsetning</td>
      <td>56</td>
    </tr>
    <tr>
      <td></td>
      <td>Flomavsetning, usammenhengende eller tynt dekke</td>
      <td>57</td>
    </tr>
    <tr>
      <td></td>
      <td>Vindavsetning (Eolisk avsetning)</td>
      <td>60</td>
    </tr>
    <tr>
      <td></td>
      <td>Forvitringsmateriale, ikke inndelt etter mektighet</td>
      <td>70</td>
    </tr>
    <tr>
      <td></td>
      <td>Forvitringsmateriale</td>
      <td>71</td>
    </tr>
    <tr>
      <td></td>
      <td>Forvitringsmateriale, usammenhengende eller tynt dekke over berggrunnen</td>
      <td>72</td>
    </tr>
    <tr>
      <td></td>
      <td>Forvitringsmateriale, stein- og blokkrikt (blokkhav)</td>
      <td>73</td>
    </tr>
    <tr>
      <td></td>
      <td>Skredmateriale, ikke inndelt etter mektighet</td>
      <td>80</td>
    </tr>
    <tr>
      <td></td>
      <td>Skredmateriale, sammenhengende dekke</td>
      <td>81</td>
    </tr>
    <tr>
      <td></td>
      <td>Skredmateriale, usammenhengende eller tynt dekke</td>
      <td>82</td>
    </tr>
    <tr>
      <td></td>
      <td>Steinbreavsetning</td>
      <td>88</td>
    </tr>
    <tr>
      <td></td>
      <td>Torv og myr</td>
      <td>90</td>
    </tr>
  </tbody>
</table>
