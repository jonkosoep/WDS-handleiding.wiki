# Complete WDS handleiding

In deze handleiding leer je hoe je een complete WDS maakt en hoe je het examen makkelijk klaart.

## Hoofdstukken

- [VMWare netwerk instellen](#vmware-netwerk-instellen)
- [Windows Server 2022 VM aanmaken](#windows-server-2022-vm-aanmaken)
- [Basis installatie Windows Server 2022 installeren](#basis-installatie-windows-server-2022-installeren)
- [Tweede schijf aanmaken op de server voor flexibiliteit](#tweede-schijf-aanmaken-op-de-server-voor-flexibiliteit)
- [Windows Server 2022 installeren](#windows-server-2022-installeren)
- [Active Directory configureren](#active-directory-configureren)
- [IPv4 instellingen configureren](#ipv4-instellingen-configureren)
- [DHCP configureren](#dhcp-configureren)
- [Windows Deployment Services configureren](#windows-deployment-services-configureren)
- [Werkstation VM aanmaken](#werkstation-vm-aanmaken)
- [Werkstation aanzetten](#werkstation-aanzetten)

---

### VMWare netwerk instellen

In dit hoofdstuk ga je de juiste instellingen gebruiken voor VMWare.

![](https://i.ibb.co/zxDqgHp/1.png)

Ga hiernaartoe en klik op de knop **Change settings**.

![](https://i.ibb.co/hsDDkLB/2.png)

Zorg ervoor dat **VMnet1** geselecteerd is en dat **Use local DHCP service to distribute IP address to VMs** uit is.

**INFO: Deze instelling is belangrijk, omdat we op de server een eigen DHCP server gaan gebruiken en die dus ook willen hebben. Zonder deze instelling zou onze flaptop het werkstation een IP adres geven en dan werkt het niet.**

---

### Windows Server 2022 VM aanmaken

In dit hoofdstuk ga je de virtuele machine voor de server aanmaken.

![](https://i.ibb.co/ZK2Gjzw/1.png)

Maak een nieuwe virtuele machine aan en gebruik de typical installation.

![](https://i.ibb.co/Xy7cQ7j/2.png)

Kies de Windows Server 2022 ISO.

![](https://i.ibb.co/R08FqGb/3.png)

Stel de instellingen in zoals op de foto met jouw eigen wachtwoord. **Dit is heel belangrijk!**

**TIP: Zorg ervoor dat je een goed wachtwoord hebt omdat je dit vaak nodig zal hebben.**

**INFO: Licentie en Windows type boeit niet. VMWare detecteert niet dat we een Windows Server image gebruiken.**

**INFO: Tijdens het examen kan zijn dat je de VM een ander wachtwoord moet geven.**

![](https://i.ibb.co/chFn2Gh/4.png)

Geef de virtuele machine een naam.

**TIP: Maak het simpel, en niet lang.**

**INFO: Tijdens het examen kan zijn dat je de VM een andere naam moet geven.**

![](https://i.ibb.co/QF5pBWn/5.png)

Stel de bovenstaande instellingen in.

**INFO: We kiezen single file zodat de virtuele machine sneller zichzelf kan laden.**

![](https://i.ibb.co/c6D06x6/6.png)

Klik op de knop **Customize Hardware**.

![](https://i.ibb.co/mCSVx7Q/7.png)

Stel bovenstaande instellingen in. Klik dan op de knop **Finish**.

---

### Basis installatie Windows Server 2022 installeren

In dit hoofdstuk ga je Windows Server 2022's eerste startup installeren.

![](https://i.ibb.co/z85D8YP/1.png)

Start de server op en je krijgt dit scherm.

![](https://i.ibb.co/t89xKLW/2.png)

Kies de 2e optie zodat je een grafische interface hebt. De server gaat nu installeren.

![](https://i.ibb.co/6mFT5cc/3.png)

De server begint nu aan first time startup en zal VMWare tools installeren. Laat dit gebeuren want alles gaat vanzelf en de server zal zichzelf herstarten.

**INFO: Je kan zien dat er rechtsonder een wereldbol staat. Als je dit hebt dan heb je alles goed ingesteld in termen van VMWare netwerken.**

![](https://i.ibb.co/T1zyDnG/4.png)

Log nu in met het wachtwoord dat je hebt gemaakt.

![](https://i.ibb.co/gdH8Pkh/5.png)

Haal deze kutmelding weg.

---

### Tweede schijf aanmaken op de server voor flexibiliteit

In dit hoofdstuk ga je een tweede schijf aanmaken waarop de WDS bestanden komen te staan. Dit is handig zodat je meer overzicht hebt en makkelijker kan werken met de WDS server. Je schijf wordt een soort van database met daarop alle images die je kan uitrollen.

![](https://i.ibb.co/SRhQdmF/1.png)

Zoek naar **Disk Management** en open het.

![](https://i.ibb.co/SBdQBz9/2.png)

Klik met de rechtermuisknop op **(C:)** en klik op **Shrink Volume**.

![](https://i.ibb.co/xjmDvmf/3.png)

Stel amount to shrink in naar **50 000** (50gb dus) en klik op **Shrink**.

![](https://i.ibb.co/nB3MdH9/4.png)

Klik met de rechtermuisknop op dit nieuwe stuk en klik op **New Simple Volume**

![](https://i.ibb.co/q9GBVYp/5.png)

Next.

![](https://i.ibb.co/frVjRxy/6.png)

We willen de gehele ruimte gebruiken. Next.

![](https://i.ibb.co/j6Fw4Qd/7.png)

Zorg ervoor dat de drive letter op **E** staat omdat ik dit gebruik in de handleiding. Next.

![](https://i.ibb.co/NyCCfXw/8.png)

Stel bovenstaande instellingen. Next.

![](https://i.ibb.co/1LLx7fj/9.png)

Finish.

![](https://i.ibb.co/5r15MkK/10.png)

Maak deze 2 mapjes aan op de nieuwe schijf.

![](https://i.ibb.co/YbFZkyR/11.png)

Sleep je Windows mapje met daarin de rauwe Windows bestanden in **Images**. Dit krijg je van de leraar bij het examen.

---

### Windows Server 2022 installeren

![](https://i.ibb.co/SK6SJV6/1.png)

Ga naar de **Server Manager** en installeer bovenstaande rotzooi dat aangevinkt is.

![](https://i.ibb.co/N6c94tL/2.png)

Hier niks. Klik op Next totdat je bij **Confirmation** bent aangekomen dat links in de **Select features** lijst staat van bovenstaande afbeelding. Je kan alle waarschuwingen negeren.

![](https://i.ibb.co/tDzkL8p/3.png)

Nu ben je bij **Confirmation**. Dit zou hetzelfde moeten zijn. Klik op de knop **Install**.

![](https://i.ibb.co/34md12x/4.png)

Laat die rotzooi lekker installeren en klik niks weg.

---

### Active Directory configureren

In dit hoofdstuk ga je Active Directory configureren op je server.

![](https://i.ibb.co/DtgMYxh/5.png)

Op een gegeven moment is de installatie van alle services klaar en wordt er gevraagd of je de server wilt promoten naar een domain controller. Dit wil je, want we moeten Active Directory gebruiken. Je klikt dus op de blauwe tekst **Promote this server to a domain controller**.

**INFO: We doen het configureren van de DHCP later, dit kan altijd nog en blijft een actieve taak in de Server Manager.**

![](https://i.ibb.co/F39zQJ3/6.png)

Zodra je op de promote tekst hebt geklikt komt er een nieuw scherm tevoorschijn waarin je de Active Directory gaat configureren. Stel bovenstaande instellingen in. Next.

**TIP: Gebruik een makkelijke en korte naam voor je domain name.**

![](https://i.ibb.co/xDfK8p0/7.png)

Stel hier hetzelfde wachtwoord in als dat eerdere wachtwoord dat je hebt ingesteld in het hoofdstuk **Windows Server 2022 VM aanmaken**. Verder hoef je niks te doen. Klik Next totdat je bij **Prerequisites Check** bent.

**INFO: Ookal staat er Windows Server 2016, het zal gewoon Windows Server 2022 zijn.**

![](https://i.ibb.co/KjVT35q/8.png)

Nu ben je bij de **Prerequisites Check** waarin Windows Server bekijkt of alles goed is en de server naar een Active Directory gemaakt kan worden. Negeer zoals altijd alle waarschuwingen en klik op Install.

![](https://i.ibb.co/4tp7hgf/9.png)

Alles wordt nu geïnstalleerd.

![](https://i.ibb.co/5vnWTj2/10.png)

Wanneer hij klaar is krijg je bovenstaande melding. Dit is normaal. Verder hoef je niks te doen.

![](https://i.ibb.co/bQjHp29/11.png)

Nu de server opnieuw is opgestart is je gebruikersnaam op het loginscherm aangepast. Dit betekent dat je server nu een Active Directory server is. Log weer in met je normale wachtwoord.

![](https://i.ibb.co/qBb8ySP/12.png)

Alles ziet er goed uit, je kut server is nu een Active Directory server.

---

### IPv4 instellingen configureren

In dit hoofdstuk ga je Active Directory de juiste IPv4 instellingen geven.

![](https://i.ibb.co/Z2TtCKQ/1.png)

Zet IPv6 uit op je netwerkadapter en dubbelklik op IPv4.

![](https://i.ibb.co/xFYTYYN/2.png)

Stel bovenstaande instellingen in.

**INFO: Tijdens het examen krijg je waarschijnlijk IP instellingen. Vul die hier in. DNS maakt niet uit en doet ADDS automatisch zetten.**

**EDIT: Zorg ervoor dat het IP adres van je server hierboven NIET in de range zit van je DHCP scope. Anders kan een werkstation jouw server IP krijgen en dan krijg je fouten.**

---

### DHCP configureren

In dit hoofdstuk ga je een DHCP server configureren.

![](https://i.ibb.co/9tZ5R7y/1.png)

Als het goed is staat je Server Manager nog open en zie je net zoals op bovenstaande afbeelding rechtsboven bij het vlaggetje. Klik op **Complete DHCP configuration**.

![](https://i.ibb.co/CwBpMHV/2.png)

Prima zo, niks veranderen. Klik op de knop **Commit**.

![](https://i.ibb.co/D4cr9Zj/3.png)

Alles is Gucci. Klik op de knop **Close**.

![](https://i.ibb.co/3rRKvwp/1.png)

Ga naar **DHCP**.

![](https://i.ibb.co/pjMHnkY/2.png)

Maak een nieuwe scope aan.

![](https://i.ibb.co/hycPJfb/3.png)

Prima zo. Next.

![](https://i.ibb.co/8DPjVMH/4.png)

Stel bovenstaande instellingen in. Next.

**INFO: Tijdens het examen krijg je waarschijnlijk IP instellingen. Vul die hier in.**

![](https://i.ibb.co/y66ddL3/5.png)

Maak geen exclusions. Next.

**INFO: Tijdens het examen krijg je misschien exclusions. Vul die hier in wanneer nodig.**

![](https://i.ibb.co/Zfk3wnb/6.png)

Prima zo. Next.

**INFO: Tijdens het examen kan misschien zijn dat je de lease duration moet aanpassen. Vul die hier in.**

![](https://i.ibb.co/9Zp6dCb/7.png)

Klik op No, dan Next en dan Finish.

**INFO: Tijdens het examen kan misschien zijn dat je nog andere instellingen moet maken. Klik hier dan op Yes.**

![](https://i.ibb.co/dQvLbH0/8.png)

Activeer de scope zodat hij in werking gaat.

**EDIT: Zorg ervoor dat de server ook geauthorized is.**

---

### Windows Deployment Services configureren

In dit hoofdstuk ga je WDS configureren.

![](https://i.ibb.co/Q8HLjmZ/1.png)

Ga naar **Windows Deployment Services**.

![](https://i.ibb.co/8MS46Gn/2.png)

Klik op **Configure Server** en klik dan op Next totdat je bij **Remote Installation Folder Location** bent.

![](https://i.ibb.co/ysn00t0/3.png)

Stel bovenstaande instelling in, dit mapje staat op je **E** schijf. Klik daarna 2x op Next totdat je bij **PXE Server Initial Settings** bent.

**INFO: Tijdens het examen kan zijn dat je de Image Group een andere naam moet geven.**

![](https://i.ibb.co/Fn2tymt/4.png)

Stel bovenstaande instelling in. Klik op Next dan uiteindelijk Finish.

**INFO: Iedere client mag een image krijgen. Verneuk dit niet.**

![](https://i.ibb.co/NKkfhdd/5.png)

Nu heb je een kale WDS configuratie.

![](https://i.ibb.co/NLbJBMv/6.png)

Klik op **Add Install Image** en klik dan op Next.

![](https://i.ibb.co/2PPtT6J/7.png)

Stel bovenstaande instelling in en klik op Next.

![](https://i.ibb.co/GvhHLdt/8.png)

Kies welke Windows edities clients mogen uitrollen. Ik heb alleen Pro. Next.

![](https://i.ibb.co/RQw2BGf/9.png)

Klik op Next dan uiteindelijk Finish.

![](https://i.ibb.co/wN9tTK3/10.png)

Nu kan een werkstation de image ontvangen.

![](https://i.ibb.co/3rkmvG4/11.png)

Klik op **Add Boot Image**.

![](https://i.ibb.co/YcyWCZP/12.png)

Stel bovenstaande instelling in en klik op Next, Next en dan uiteindelijk Finish.

**INFO: Tijdens het examen kan zijn dat je de Image Name een andere naam moet geven.**

![](https://i.ibb.co/BL5S9jF/13.png)

WDS kan nu een Windows 10 Pro image aanbieden.

![](https://i.ibb.co/cg3JK94/14.png)

Klik op **Properties**.

![](https://i.ibb.co/hKYQGyp/15.png)

Stel bovenstaande instellingen in.

**INFO: Dit is belangrijk, hiermee wordt het imagen makkelijker.**

![](https://i.ibb.co/tKBBXD8/16.png)

Starten dat ding.

---

### Werkstation VM aanmaken

In dit hoofdstuk ga je de virtuele machine voor het werkstation aanmaken.

![](https://i.ibb.co/mhmDHhD/1.png)

Maak een nieuwe virtuele machine aan en gebruik de typical installation.

![](https://i.ibb.co/yq4wL4q/2.png)

Kies dat je het later wilt installeren.

![](https://i.ibb.co/7pLpCWG/3.png)

Laat dit allemaal zo staan. Next.

![](https://i.ibb.co/ZXMpXtb/4.png)

Geef de virtuele machine een naam.

**INFO: Tijdens het examen kan zijn dat je de VM een andere naam moet geven.**

**TIP: Maak het simpel, en niet lang.**

![](https://i.ibb.co/6rccPv3/5.png)

Stel bovenstaande instellingen in. Next.

![](https://i.ibb.co/Wf5ZQgD/6.png)

Bij **Customize Hardware** stel je bovenstaande instellingen in.

![](https://i.ibb.co/cDfP3Gj/7.png)

Klik op **Edit virtual machine settings**.

![](https://i.ibb.co/rcg4zRw/8.png)

Ga naar **Options** en dan **Advanced** en zet de **Firmware Type** op **BIOS**. Klik op OK.

**INFO: Dit is belangrijk, want hiermee gebruik je gelijk PXE om via het netwerk te booten.**

---

### Werkstation aanzetten

![](https://i.ibb.co/Q60YKMj/9.png)

Knal dat ding aan en klik bij deze kut melding op No.

![](https://i.ibb.co/qkvZPYy/10.png)

Even laden maar op het gegeven moment krijg je bovenstaande resultaat. Als je dit krijgt dan betekent het dat je WDS werkt. Hij zal nu de image ophalen en het installeren.

![](https://i.ibb.co/5MBCD7P/11.png)

Je ziet ook dat we een IP adres hebben gekregen.

![](https://i.ibb.co/zhdcyvc/12.png)

Okay let's go.

![](https://i.ibb.co/SxB0pQK/13.png)

Klik Next.

![](https://i.ibb.co/sC2j1bt/14.png)

Gebruik de gegevens die jij hebt aangemaakt. Klik OK en dan Next.

![](https://i.ibb.co/ZTDrbG8/15.png)

Kies welke Windows editie je wilt. Ik heb alleen Pro.

![](https://i.ibb.co/xJmm6t4/16.png)

Nu gaat je werkstation een Windows 10 Pro image installeren.

**TIP: Als je programma’s wilt installeren op het werkstation dan kun je na de installatie de netwerkadapter op NAT binnen VMWare zetten zodat je internet hebt.**
