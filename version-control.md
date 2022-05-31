## Commit messages

Het is belangrijk om goede commit messages te hebben, zodat je later elke commit makkelijk kan terug vinden. 

Wat belangrijk is voor messages in deze repo:
* Kort 
* Overzichtelijk
* Inhoudelijk duidelijk wat ik heb gedaan

Tips van FreeCodeCamp & InitialCommit die ook handig zijn:
* Gebruik capitalization
* Specificeer het type commit. Example: Bugfix, Update, Docs
* Maak duidelijk waarom je de commits maakt
* Imperative mood

### Conclusie

Mijn git messages worden duidelijk en overzichtelijk door : kortheid, type commits, waarom en de imperative mood. Het gebruik van de type commits gebeuren vooral met de volgende woorden:
- Style/Styling
- fix
- add
- remove

<br>

## Branching strategie

### Bekende branching strategieën:

**Gitflow strategie**

De gitflow is de populairste workflow van alle. Hier heb je 2 main branches:

* De master (main) -> Hier komt alles uiteindelijk in te staan. 
* Develop -> Hier in doe je alle updates in voordat ze uiteindelijk naar de main gaan.

Dan heb je nog wat kleinere branches voor:
* Nieuwe features
* Hotfix -> Een snelle fix tussendoor
* Release -> deze verzamelt alles voor een nieuwe release naar de main

Een nadeel dat hier wel bij staat is dat je git history moeilijk wordt om te lezen, dus dit is geen goede optie als je vaak de history nodig hebt.

<br>

**Github flow**

De github flow is een simpele manier om te werken op github. Alles verbindt op de main, en wanneer je aan iets nieuws wilt werken maak je hier een nieuwe branch voor. Deze geef je een beschrijvende naam. Pull en commit met deze branch. Gebruik pull requests. 

Deze is vrij simpel en handig in gebruik. 

<br>

**GitLab Flow**

De GitLab Flow werkt met de volgende 11 regels:

1. Use feature branches, no direct commits on master
1. Test all commits, not only ones on master
1. Run all the tests on all commits (if your tests run longer than 5 minutes have them run in parallel).
1. Perform code reviews before merges into master, not afterwards.
1. Deployments are automatic, based on branches or tags.
1. Tags are set by the user, not by CI.
1. Releases are based on tags.
1. Pushed commits are never rebased.
1. Everyone starts from master, and targets master.
1. Fix bugs in master first and release branches second.
1. Commit messages reflect intent.

Deze is vrij ingewikkeld om mee te werken, dus deze is niet geschikt voor beginners in de git strategieën.

<br>

### Conclusie

De beste optie voor beginners is de Github Flow. Deze is simpel en overzichtelijk, en ook niet te moeilijk om alles te onthouden. 

<br>

## Sources

Matthew Forsyth. (2022, March 26). Git commit messages: Best practices &amp; guidelines. Initial Commit. Retrieved May 2, 2022, from https://initialcommit.com/blog/git-commit-messages-best-practices#general-commit-message-guidelines 

Pina, N. (2022, January 4). How to write better git commit messages – a step-by-step guide. freeCodeCamp.org. Retrieved May 2, 2022, from https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/ 

What is the best git branch strategy?: Git best practices. GitKraken. (2021, July 27). Retrieved May 2, 2022, from https://www.gitkraken.com/learn/git/best-practices/git-branch-strategy 