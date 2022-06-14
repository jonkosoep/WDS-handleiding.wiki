

Wat is het startcommando voor performance monitor?

perfmon
Je hebt het volgende grafiek gemaakt met performance monitor, hoe maak je het leesbaar? geef 2 methoden.

Door het vinkje bij Show aan te kruisen en gebruik te maken van de toetsencombinatie CTRL+H (Highlight)
Er zijn vier objecten die standaard worden gebruikt bij een performance meting geef er drie.

CPU, Disk, Network, Memory
Wat is het doel van een baseline?

Het doel van een baseline is om vast te stellen of een bepaalde actie tot een verbetering leidt of niet
Wat is een data collector set?

Een data collector set organizeert data collectie punten, zoals prestatiemetingen, systeemconfiguratie informatie, en zet dit in een collectie. Deze punten worden dus gelogged.
Wat zijn de beste tijdstippen om een baselinemeting te doen. Hoe kleedt je zoiets in?

Je doet een baselinemeting op het moment dat je een goede analyse hebt laten voeren.
Geef een definitie van een computer “script”?

Binnen computerprogrammering is een script een programma of reeks van instructies dat wordt geïnterpreteerd of uitgevoerd door een ander programma in plaats van de computer processor
Schrijf een kort script wat aan een willekeurige gebruiker een PERSOONLIJKE welkom boodschap op het beeldscherm zet.

Heel belangrijk:
Gebruik random namen in de gebruikers lijst
Gebruik een random greeting, dus niet Welkom op de server,
%username% is een Windows environment variables

      $gebruikers = @("daanv", "jense", "martienvg")
      $willekeurig = Get-Random -InputObject $gebruikers

      "msg $willekeurig Welkom op de server, %username%" | cmd
      
Noem 4 scriptingtalen.

Javascript, Powershell, PHP, Bash