# Web Nezdolný — jak ho upravovat

| Co chcete udělat | Kam kliknout |
|---|---|
| **Upravit texty O klubu** | [**Otevřít k úpravě**](https://github.com/terezamrhalkova/nezdolny-web/edit/main/_texty/o-klubu.md) ([postup](#upravit-texty-o-klubu)) |
| Přidat nebo upravit akci | složka [`_akce`](_akce) ([postup](#přidat-novou-akci)) |
| Upravit popis druhu akce | složka [`_druhy`](_druhy) ([postup](#upravit-obecné-informace-o-druhu-akce)) |
| Přidat fotku | [postup](#přidat-fotku) |
| **Upravit jména v týmu** | [**Otevřít k úpravě**](https://github.com/terezamrhalkova/nezdolny-web/edit/main/_texty/tym.md) ([postup a společná fotka](#upravit-sekci-tým)) |

## Upravit texty O klubu

1. [Otevřete texty O klubu k úpravě](https://github.com/terezamrhalkova/nezdolny-web/edit/main/_texty/o-klubu.md). Je to soubor [`_texty/o-klubu.md`](_texty/o-klubu.md) a je v něm jen text, žádný kód.
2. Přepište, co potřebujete. V záložce **Preview** uvidíte text přehledně, vzhled webu se doplní až po uložení.
3. Klikněte na **Commit changes**. Za pár minut je změna na webu.

| V souboru | Na webu |
|---|---|
| Text úplně nahoře | Úvod, první odstavec je větším písmem |
| `## Pro koho je klub` a řádky s `- ` | Rámeček se seznamem vpravo |
| Další nadpisy `## `, například `## Co děláme?` | Nadpis a text pod ním |
| Nadpis `### ` a text pod ním | Jedna kartička, kartičky se řadí vedle sebe |

- **Nadpisy** můžete přepsat, jen nechte na začátku řádku `## ` nebo `### ` i s mezerou.
- **Nový odstavec** oddělte prázdným řádkem.
- **Další bod seznamu** napište na nový řádek a začněte ho `- `.
- **Další kartičku** přidáte novým nadpisem `### ` a textem pod ním, odeberete ho smazáním obojího.
- **Tučné písmo** je `**text**`, **odkaz** je `[text](https://adresa.cz)`.

## Akce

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
datum_do:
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
| `datum` | Vždy ve tvaru `RRRR-MM-DD`, například `2027-03-20`. U vícedenní akce je to první den |
| `datum_do` | Jen u vícedenní akce: poslední den ve stejném tvaru, například `2027-03-22`. U jednodenní nechte prázdné |
| `cas`, `misto`, `cena` | Nepovinné, prázdný řádek se na webu nezobrazí |
| `prihlaska` | Odkaz na přihlašovací formulář. Když je prázdný, místo tlačítka se ukáže „Přihlášky brzy“ |
| `foto` | Nepovinné, název nahrané fotky, například `r-day-jaro.jpg` ([postup](#přidat-fotku)) |

Když popis pod druhým `---` nevyplníte, na kartě se ukáže obecný popis druhu akce.

## Upravit nebo smazat akci

Otevřete soubor akce ve složce `_akce`, klikněte na tužku, upravte a dejte **Commit changes**. Smazání: nabídka **⋯** → **Delete file**.

Proběhlé akce mazat nemusíte. Den po konání (u vícedenních po posledním dni) zmizí z kalendářů samy a jejich karta zůstane dostupná přes přímý odkaz.

## Upravit obecné informace o druhu akce

Soubory [`_druhy/r-day.md`](_druhy/r-day.md), [`_druhy/n-mission.md`](_druhy/n-mission.md) a [`_druhy/s-ops.md`](_druhy/s-ops.md). Text pod druhým `---` je popis na stránce, `dlazdice_text` je krátký text na dlaždici, `podnadpis` se ukáže pod názvem na dlaždici i na stránce (nepovinný).

Nový druh (například Tréninky) přidáte zkopírováním jednoho z těchto souborů pod novým názvem, třeba `treninky.md`. Do menu i mezi dlaždice se doplní sám a u akcí pak použijete `druh: treninky`.

## Přidat fotku

Nahráním se fotka jen uloží na GitHub. Aby se na webu ukázala, je potřeba ještě napsat její název tam, kde má být.

1. Fotku pojmenujte bez diakritiky a mezer, například `r-day-jaro.jpg`.
2. Na hlavní stránce repozitáře dejte **Add file** → **Upload files**, přetáhněte fotku a potvrďte **Commit changes**.
3. Otevřete soubor podle tabulky, klikněte na tužku, doplňte název fotky a dejte **Commit changes**.

| Kde má fotka být | Co upravit |
|---|---|
| Karta konkrétní akce | Soubor akce ve složce [`_akce`](_akce), řádek `foto: r-day-jaro.jpg` |
| Stránka druhu akce | Soubor ve složce [`_druhy`](_druhy), řádek `foto: r-day.jpg` |
| Tým | Nic nepřepisujte, jen nahrajte společnou fotku pod názvem `tym-foto.jpg` |
| Velká fotka na úvodní stránce | Nic nepřepisujte, jen nahrajte novou fotku pod stejným názvem `hero-foto.jpg` |

Na co si dát pozor:

- **Název musí sedět přesně**, včetně velkých písmen a přípony. `Foto.JPG` a `foto.jpg` jsou dva různé soubory.
- **Formát JPG nebo PNG.** Fotky z iPhonu ve formátu HEIC nejdřív převeďte na JPG.
- **Velikost:** stačí šířka kolem 1600 px a ideálně do 500 kB.
- **Ořez:** fotky u akcí se na počítači ořezávají na široký pruh. Nejlépe vyjde snímek na šířku s hlavním motivem uprostřed.
- **Soukromí:** repozitář je veřejný, fotku tedy uvidí kdokoli hned po nahrání.

## Upravit sekci Tým

**Jména**

1. [Otevřete seznam jmen k úpravě](https://github.com/terezamrhalkova/nezdolny-web/edit/main/_texty/tym.md). Je to soubor [`_texty/tym.md`](_texty/tym.md).
2. Napište každé jméno na vlastní řádek a začněte ho `- `. Na webu se jména vypíšou za sebou a tečky mezi nimi se doplní samy. Tlačítko „Jak se stát členem“ pod jmény vede na rámeček Členství v sekci O klubu. Pořadí na webu odpovídá pořadí v souboru. Člena odeberete smazáním jeho řádku.
3. Klikněte na **Commit changes**.

**Společná fotka**

1. Fotku pojmenujte `tym-foto.jpg`. Na webu je vidět celá, neořezává se, na počítači vlevo vedle jmen. Nejlépe vyjde na výšku nebo čtvercová, široká kolem 1200 px.
2. [Nahrajte ji](https://github.com/terezamrhalkova/nezdolny-web/upload/main) a dejte **Commit changes**. Na webu se objeví sama, nic dalšího upravovat nemusíte.
3. Novou fotku později nahrajte pod úplně stejným názvem, nahradí tu starou.

Jména a fotku zveřejňujte jen se souhlasem lidí, kterých se týkají.

## Ostatní texty

Kontakt a texty nad úvodní fotkou jsou v souboru [`index.html`](index.html).

## Když se změna neprojeví

Nejčastěji je špatně zapsané datum nebo chybí `---`. Chybu najdete v záložce **Actions** a GitHub ji obvykle pošle i e-mailem. Web mezitím dál ukazuje poslední funkční verzi.
