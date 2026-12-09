# RoadRunner – pracovní verze bakalářské práce

Hlavní soubor je `main.tex`. V Overleafu zvol **pdfLaTeX** a jako hlavní dokument `main.tex`. Lokálně lze použít `latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex`.

- `chapters/dynamika.tex`: odvození fyzikálního modelu, schéma, počátek pádu a odezva na moment kol.
- `literatura.bib`: zdroje, které návrh už cituje.
- Ostatní kapitoly jsou pracovní osnova, ne hotová práce. Název práce, vedoucí, zadání a formální prohlášení jsou pracovní údaje nebo záměrně nedoplněné.

## Sazba v šabloně ČVUT

Nastavení pro FEL (`faculty = F3`, `doctype = B`) je v `main.tex`. Pokud je vedle něj dostupná třída `ctuthesis`, použije se; veřejná verze bez ní se sestaví pomocí základní třídy `book`.

Původní [ctuthesis](https://github.com/tohecz/ctuthesis) je [popsaná na webu ČVUT](https://www.ciirc.cvut.cz/cs/research-education/our-software/free-software/latex-ctuthesis/). Její distribuční soubory nejsou součástí tohoto veřejného repozitáře. Pro sazbu se šablonou použij soubory z ČVUT v samostatné místní nebo neveřejné kopii projektu. K hlavnímu souboru patří `ctuthesis.cls`, `ctuth-core.tex`, `ctuth-names.tex`, `ctuth-pkg.tex`, `ctuth-templates.tex` a dodané soubory loga. U oddělené neveřejné kopie je neodesílej do veřejného repozitáře.

Nejbližší experiment: pevná poloha nohou, malý náklon bez řízení a krátká shodná změna momentu na obou kolech. Nejprve ověřit znaménka počátečních reakcí, pak pomocí parametrů z CAD jejich velikost.
