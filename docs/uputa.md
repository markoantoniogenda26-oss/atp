# Kako Pandocom pretvoriti Markdown datoteku u HTML

## Cilj
Ova uputa objašnjava kako pomoću alata Pandoc pretvoriti postojeću Markdown datoteku u HTML dokument.

## Preduvjeti
* Instaliran alat **Pandoc** na računalu
* Instaliran **VS Code** (ili drugi uređivač teksta i terminal)
* Postojeća izvorna Markdown datoteka (npr. `biljeske.md`)

## Koraci
1. Otvorite projekt u VS Codeu.
2. Otvorite integrirani terminal u VS Codeu (`Ctrl + ~` ili putem izbornika **Terminal**).
3. Provjerite da se nalazite u mapi u kojoj se nalazi vaša Markdown datoteka.
4. Pokrenite Pandoc naredbu za pretvorbu datoteke u HTML.
5. Provjerite je li nova `.html` datoteka stvorena u odredišnoj mapi.

```bash
pandoc -s pas.html -o pas.pdf
