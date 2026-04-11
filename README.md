# www.divadlotremosna.cz

Staticky web pripraveny pro nasazeni na GitHub Pages.

## Nasazeni

Repozitar obsahuje workflow [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml), ktere pri pushi do vetve `main` publikuje obsah repozitare jako GitHub Pages artifact bez build kroku.

Po prvnim pushi do GitHubu v nastaveni repozitare zapnete:

1. `Settings -> Pages`
2. `Source: GitHub Actions`

Potom se web nasadi automaticky po kazde zmene v `main`.

## Poznamky

- `.nojekyll` zajisti, ze GitHub Pages bude servirovat staticke soubory bez Jekyll zpracovani.
- Pokud chcete web publikovat na vlastni domene `www.divadlotremosna.cz`, doplnte v GitHub Pages nastaveni custom domain a nastavte odpovidajici DNS zaznamy u domeny.
