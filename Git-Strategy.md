## Wat is Git?
Git is een versiebeheersoftware die het mogelijk maakt om je projecten te beheren. Zo kan je oudere versies inzien en bekijken wat er is gewijzigd of verwijderd is. Het is erg handig om in teamverband hiermee aan de slag te gaan. Verschillende mensen kunnen tegelijkertijd aan hetzelfde project werken, zonder dat andermans code stuk gaat of niet meer werkt. Je kan ook gemakkelijk terug naar oudere versies van je code wanneer het huidige plan toch niet zo goed heeft uitgepakt.

## Belangrijke Git terminologie
- Commiten: 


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
