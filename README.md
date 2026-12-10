# olnerova.sk – ako si web upravíš

Web je obyčajné HTML a CSS. Nič sa nekompiluje, nič sa neinštaluje. Zmeníš súbor, nahráš ho na GitHub a o minútu-dve je zmena na webe.

## Čo je kde

| Súbor | Čo v ňom je |
|---|---|
| `index.html` | slovenská stránka – všetky texty |
| `en/index.html` | anglická stránka (skrátená) |
| `assets/css/styl.css` | farby, písmo, vzhľad (farby sú hore v bloku `:root`) |
| `assets/js/web.js` | menu na mobile, prechody, prehrávač – netreba meniť |
| `assets/img/` | fotky a obrázky |
| `404.html` | stránka „nenájdené“ |

V `index.html` sú sekcie oddelené komentármi `<!-- ===== POČÚVAJ ===== -->`, `<!-- ===== TVORBA ===== -->` a pod. Pri každej je návod, čo skopírovať.

## Zmeniť text
Otvor `index.html`, nájdi vetu (Ctrl + F) a prepíš ju. Značky v `< >` nechaj tak. Rovnako v `en/index.html`.

## Pridať skladbu alebo video z YouTube
1. Na YouTube otvor video, adresa vyzerá `https://www.youtube.com/watch?v=5MbJrqLC4mw`. Kód videa je za `v=`.
2. Hlavný prehrávač: v `index.html` v sekcii POČÚVAJ zmeň `data-video="5MbJrqLC4mw"` na nový kód, náhľadový obrázok daj do `assets/img/` a zmeň `src` obrázka a odkaz „Pozrieť na YouTube“.
3. Ďalšia položka v zozname vedľa: skopíruj jeden riadok `<li><a href="…">…</a></li>`, zmeň odkaz, názov a popis.
4. Miesta označené „čoskoro“ (`<div class="slot">`) nahraď odkazom, keď nahrávku zverejníš.

## Vymeniť fotku
Novú fotku (JPG, najlepšie do 400 kB) nahraj do `assets/img/`. Buď ju pomenuj rovnako ako starú (prepíše sa), alebo v `index.html` zmeň `src="assets/img/…"` a popis v `alt="…"`.

## Pridať dielo alebo článok
- Dielo: v sekcii TVORBA skopíruj celý blok `<article class="dielo reveal">…</article>` a vlož ho na správne miesto (najnovšie hore).
- Článok: v sekcii VÝSKUM A TEXTY skopíruj blok `<div class="karta">…</div>`.

## Nahrať zmenu (bez príkazového riadku)
Na github.com otvor svoj repozitár → klikni na súbor → ikonka ceruzky → uprav → **Commit changes**. Obrázky: **Add file → Upload files** do priečinka `assets/img`. Po 1 – 2 minútach je zmena na webe (obnov stránku s Ctrl + F5).

## Nasadenie a doména
Podrobný postup (vlastný GitHub, GitHub Pages, doména olnerova.sk na Exohostingu) je v súbore `OLNEROVA_WEB_PRE_EMU.md`.

Zásada: na web nedávaj telefón ani adresu – kontakt je e-mail.
