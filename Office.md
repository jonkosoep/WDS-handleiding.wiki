### Office sjabloon instructie
https://support.microsoft.com/nl-nl/office/sjablonen-bewerken-b2cb7adb-aec2-429f-81fd-3d5bd33cf264



### Wat doet elke applicatie precies (niet alleen office troep) 

Mocht je het gebruiken doe dan wel goed bewerken.
 
Microsoft Teams 

Met Teams kun je online vergaderen. Teams brengt vrijwel geen veiligheidsrisico met zich mee, updates dat gebeurt allemaal vanzelf. Teams is dus een erg makkelijke applicatie om te onderhouden. Hier hoeft dus eigenlijk niks mee te gebeuren 

***Microsoft Office ***

Met behulp van Office heb je verschillende applicaties (Word, PowerPoint, Excel etc.) om bijvoorbeeld administratie te doen , presentaties te geven, of tabellen te creëren. 

Het office pakket brengt een risico met zich mee dat er bestanden kunnen worden uitgevoerd bij het openen van een document. Dit heet een macro. Het kan worden verholpen door dit standaard uit te zetten. Voor de rest krijgt Office automatisch updates en is het dus veilig om mee te werken. 

**Acrobat reader **

Met Acrobat Reader kun je pdf’s openen en bewerken. 

Acrobat Reader is ten alle opzichten veilig om te gebruiken. De Software wordt automatisch geüpdate door de verplichte software Adobe Creative Cloud. Hierin kunnen gebruikers hun licenties bekijken en updates installeren. 

**Google Chrome **

Chrome is een web browser. 

Google Chrome is een veilige browser bij normaal gebruik. De veiligheid van de applicatie is intussen stukken verbeterd en Chrome is tegen veel virussen bestemd. Het is misschien wel slim om een aantal bekende kwaadaardige websites te blokkeren om de kans op malware te verminderen. 

**Outlook **

Outlook is een email applicatie. Deze applicatie zit overigens ook in het Office pakket 

Outlook is niet goed beschermd tegen spam mailtjes, je kunt echter wel een spam filter instellen/aanmaken. Dit is noodzakelijk om een veilige werkomgeving te creëren. Outlook wordt ook automatisch geüpdatet. 

**WinRAR **

Met WinRAR kun je zip, RAR, z7 en nog veel meer bestanden openen. 

Aan WinRAR zit geen enkel risico verbonden. Het enige nadeel is dat je de applicatie handmatig moet updaten. 

**OneDrive **

Je kunt via OneDrive bestanden in de cloud zetten, dit zodat je ze overal kunt gebruiken. Er zijn geen risico’s aan verbonden en het wordt automatisch geüpdatet. 

### Batch script tutorial
https://www.tutorialspoint.com/batch_script/index.htm

### XML tutorial
https://www.tutorialspoint.com/xml/index.htm

### Office installatie voor aangepaste xml config
[start-officebedrijf.txt](https://github.com/jonkosoep/WDS-handleiding/files/8464821/start-officebedrijf.txt)


### xml configuratie voorbeeld
Dit is een voorbeeld waarbij duitse spellingscontrole aan is gezet, de bedrijfsnaam is aangepast en **ALLEEN** Word en Excel worden geïnstalleerd.
``` <Configuration ID="c56fdf48-9d74-4eec-9091-5582345c581c">
  <Info Description="Mooi bedrijf" />
  <Add OfficeClientEdition="64" Channel="PerpetualVL2019">
    <Product ID="ProPlus2019Volume" PIDKEY="NMMKJ-6RK4F-KMJVX-8D9MJ-6MWKP">
      <Language ID="nl-nl" />
      <ExcludeApp ID="Access" />
      <ExcludeApp ID="Groove" />
      <ExcludeApp ID="Lync" />
      <ExcludeApp ID="OneDrive" />
      <ExcludeApp ID="OneNote" />
      <ExcludeApp ID="Outlook" />
      <ExcludeApp ID="PowerPoint" />
      <ExcludeApp ID="Publisher" />
    </Product>
    <Product ID="ProofingTools">
      <Language ID="de-de" />
    </Product>
  </Add>
  <Property Name="SharedComputerLicensing" Value="0" />
  <Property Name="FORCEAPPSHUTDOWN" Value="FALSE" />
  <Property Name="DeviceBasedLicensing" Value="0" />
  <Property Name="SCLCacheOverride" Value="0" />
  <Property Name="AUTOACTIVATE" Value="1" />
  <Updates Enabled="TRUE" />
  <RemoveMSI />
  <AppSettings>
    <Setup Name="Company" Value="FalconOwl" />
  </AppSettings>
  <Display Level="Full" AcceptEULA="TRUE" />
</Configuration>
```
