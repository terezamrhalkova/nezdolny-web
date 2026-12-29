# Web Nezdolný — jak upravovat akce

Každá akce je jeden krátký soubor ve složce [`_akce`](_akce). Kalendář na úvodní stránce, kalendář u druhu akce i karta akce se z něj vytvoří samy. Změna se na webu objeví zhruba do pár minut po uložení.

## Přidat novou akci

1. Otevřete složku [`_akce`](_akce) → **Add file** → **Create new file**.
2. Soubor pojmenujte podle vzoru `2027-03-20-r-day.md` — bez diakritiky a mezer. Z názvu vznikne adresa karty akce.
3. Vložte a vyplňte:

```
---
nazev: "R-Day — jarní scénář"
druh: r-day
datum: 2027-03-20
cas: "9:00–17:00"
misto: "Střelnice, město"
cena: "1 500 Kč"
prihlaska: "https://forms.gle/odkaz-na-formular"
foto:
---
Sem napište popis akce. Odstavce oddělte prázdným řádkem.

- odrážka
- další odrážka
```

4. Klikněte na **Commit changes**.

| Řádek | Co vyplnit |
|---|---|
| `nazev` | Název akce, nejlépe v uvozovkách |
| `druh` | Přesně `r-day`, `n-mission` nebo `s-ops` |
| `datum` | Vždy ve tvaru `RRRR-MM-DD`, například `2027-03-20` |
| `cas`, `misto`, `cena` | Nepovinné, prázdný řádek se na webu nezobrazí |
| `prihlaska` | Odkaz na přihlašovací formulář. Když je prázdný, místo tlačítka se ukáže „Přihlášky brzy“ |
| `foto` | Nepovinné, název obrázku nahraného do hlavní složky, například `r-day-jaro.jpg` |

Když popis pod druhým `---` nevyplníte, na kartě se ukáže obecný popis druhu akce.

## Upravit nebo smazat akci

Otevřete soubor akce ve složce `_akce`, klikněte na tužku, upravte a dejte **Commit changes**. Smazání: nabídka **⋯** → **Delete file**.

Proběhlé akce mazat nemusíte. Den po konání zmizí z kalendářů samy a jejich karta zůstane dostupná přes přímý odkaz.

## Upravit obecné informace o druhu akce

Soubory [`_druhy/r-day.md`](_druhy/r-day.md), [`_druhy/n-mission.md`](_druhy/n-mission.md) a [`_druhy/s-ops.md`](_druhy/s-ops.md). Text pod druhým `---` je popis na stránce, `dlazdice_text` je krátký text na dlaždici.

Nový druh (například Tréninky) přidáte zkopírováním jednoho z těchto souborů pod novým názvem, třeba `treninky.md`. Do menu i mezi dlaždice se doplní sám a u akcí pak použijete `druh: treninky`.

## Ostatní texty

O klubu, Tým a Kontakt jsou v souboru [`index.html`](index.html).

## Když se změna neprojeví

Nejčastěji je špatně zapsané datum nebo chybí `---`. Chybu najdete v záložce **Actions** a GitHub ji obvykle pošle i e-mailem. Web mezitím dál ukazuje poslední funkční verzi.
