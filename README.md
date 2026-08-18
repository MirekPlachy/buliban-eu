# buliban.eu → buliban.cz

Jediný úkol tohohle repozitáře: doména **buliban.eu** má poslat návštěvníka
na **buliban.cz**, kde web doopravdy běží.

Web samotný je jinde — [MirekPlachy/buliban](https://github.com/MirekPlachy/buliban).
Sem se nesahá, pokud se nemění samotné domény.

## Jak to funguje

GitHub Pages umí jedné doméně přiřadit jeden repozitář. Hlavní repozitář si
drží `buliban.cz`, takže `buliban.eu` potřebuje vlastní — a ten obsahuje
jedinou stránku, která přesměrovává.

- [`index.html`](index.html) — přesměrování. JavaScript zachová cestu i kotvu
  (`/zazehy/`, `#nauka`), `meta refresh` je pojistka, když JS neběží.
- [`404.html`](404.html) — kopie téhož. GitHub ji servíruje na každou adresu,
  která tu neexistuje, takže se přesměruje i `buliban.eu/cokoli`.
- [`CNAME`](CNAME) — říká GitHubu, že tenhle repozitář obsluhuje `buliban.eu`.

Nasazuje se přímo z větve `main` (Settings → Pages → Deploy from a branch),
ne přes Actions. U nasazení z větve soubor `CNAME` doménu opravdu nastaví —
u nasazení přes Actions by nestačil.

## DNS

Záznamy pro `buliban.eu` jsou u Regzone/CZECHIA.COM a míří na GitHub:
čtyři A na `@` (`185.199.108–111.153`), čtyři AAAA
(`2606:50c0:800{0,1,2,3}::153`) a CNAME `www` na `mirekplachy.github.io.`.
Doména nemá MX záznamy, pošta na ní neběží.
