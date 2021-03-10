## Wat is Git?
Git is een versiebeheersoftware die het mogelijk maakt om je projecten te beheren. Zo kan je oudere versies inzien en bekijken wat er is gewijzigd of verwijderd is. Het is erg handig om in teamverband hiermee aan de slag te gaan. Verschillende mensen kunnen tegelijkertijd aan hetzelfde project werken, zonder dat andermans code stuk gaat of niet meer werkt. Je kan ook gemakkelijk terug naar oudere versies van je code wanneer het huidige plan toch niet zo goed heeft uitgepakt.

## Belangrijke Git terminologie
- **Repository:** Een repository is een soort map waar alles wat je doet word opgelagen, van je huidige code tot oudere versie en van projectdata tot je Wiki.
- **Commit:** Deze term betekent dat je het gemodificeerde stukje code klaarmaakt om opgeslagen te worden.
- **Push:** Pushen hoort enigszins bij commiten, nadat je een commit hebt gemaakt kan je deze pushen. Hierdoor word jou bewerkte stuk code opgeslagen in jou branch/repo.
- **Pull:** Wanneer je in een team werkt zal je pull vaak gebruiken. Met pull haal je de code op uit een branch die nog niet up-to-date is met jouw stuk code.
- **Branch:** Een branch betekent letterlijk vertakking, het is een soort kopie van de master-repo. Een branch word vaak gebruikt als tussenstap/testfase om code te testen.


## Hoe installeer je Git?
### Stap 1
Allereerst moet je je apt package updaten
```
sudo apt update
```

### Stap 2
Installeer Git met apt install
```
sudo apt install git
```

### Stap 3
Controleer of Git goed is geïnstalleerd
```
sudo --version
```

```
Output

git version 2.25.1
```

## Git configureren
### Stap 1
Configureer je Git/Github gebruikersnaam
```
git config --global user.name "JOUW_NAAM"
```

### Stap 2
Configureer je Git/Github email
```
git config --global user.email "JOUW_EMAIL"
```

### Stap 3
Controleer je Git configuratie
```
git config --list
```
```
Output

user.name=JOUW_NAAM
user.email=JOUW_EMAIL
```

## Bronnen
**Lisa Tagliaferri.** How To Install Git on Ubuntu 20.04. (2020, 29 mei). Digitalocean.
https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-20-04
<br>
**Javatpoint.** Git Terminology. (z.d.). Javatpoint.
https://www.javatpoint.com/git-terminology
<br>
**Git** 1.3 Aan de slag - Wat is Git? (z.d.). Git-scm.
https://git-scm.com/book/nl/v2/Aan-de-slag-Wat-is-Git%3F#:~:text=Working%20tree%2C%20staging%20area%20en,objectdatabase%20van%20je%20project%20opslaat.&text=Je%20maakt%20een%20commit%2C%20hierbij,in%20je%20Git%20directory%20bewaard.