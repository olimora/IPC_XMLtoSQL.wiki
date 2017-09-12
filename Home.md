## Glossary
Pojmy, ktoré budeme používať:

- `branch` - vetva 😄 
- `master` - základná vetva, v ktorej sa vždy nachádza "funkčná" verzia kódu.
- `remote` - vzdialený git repozitár - buď GitHub, alebo repozitár na serveri.
- `origin` - pomenovanie remote repozitáru na GitHube.

## Základný Git workflow

Budem to písať rovno ako command-line príkazy pre git, plus krátky popis.

1. `git pull origin master` - Aktualizujeme si lokálnu verziu `master` branche aby reflektovala aktuálnu verziu na GitHube.
2. `git checkout -b dev-rest-api` - Z aktuálneho stavu mastera odvodíme novú _feature branch_, v ktorej budeme pracovať. __Nikto nikdy necommituje priamo do masteru__. Všetky feature branche majú prefix `dev-`, slová oddeľujeme pomlčkami.
3. `git add [files]` - Povieme Gitu o všetkých nových/zmenených súboroch.
4. `git commit -m 'REST API: Add login support'` Commitujeme často (viď. nižšie). Commit message je vždy po anglicky, stručná a výstižná. Ako prvé obsahuje definovanie oblasti, ktorej sa commit venuje, potom popis, čo je nové. Ak si to situácia vyžaduje, obsahuje commit aj rozšírený popis, ktorý detailnejšie upresňuje, čo sa v commite deje.
5. `git push origin dev-rest-api` - Keď máme "_voľačo hotové_", pushneme našu feature branch na GitHub, kde k nej otvoríme príslušný Pull Request. Na pull request sa odkážeme v príslušnom tasku/user story v Trelle.
6. _pokračujeme v commitovaní, kým nie je feature hotová_.
7. Keď je všetko hotové a kód prešiel cez code review na GitHube, vrámci GitHubu túto pull request mergneme do masteru. Ak nie je možné merge vykonať automaticky, vyriešime konflikty ručne a mergneme branche lokálne, následne ich pushneme na GitHub.


## Pravidlá
- __V žiadnom prípade nepoužívame `force push`__.
- Commitujeme často a po malých kúskoch. Vždy je lepšie väčšie množstvo malých commitov, ako jeden maxi commit, ktorý pri mergovaní vytvorí milión konfliktov.
- Commit message, názvy branches a iné, píšeme vždy v angličitne. Commit message sú stručné a informatívne, ako prefix vždy určujú oblasť, ktorej sa týkajú.
- Pull request otvárame čím skôr (ale už niečo musí byť hotové) a pravidelne ju aktualizujeme (git push), aby mohla prebiehať priebežná code review.
- Po mergnutí feature branche z remote-u vymažeme.
