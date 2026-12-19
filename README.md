# Maestro – generátor jídelníčků (online verze)

Tady je jen **program** (kód). Žádná data restaurace – ta jsou ve složce `data` vedle programu (na OneDrive u majitele). Složka `data` je v `.gitignore`, takže se na GitHub nenahraje.

## Jak to funguje
- Program běží v prohlížeči (Chrome nebo Edge na počítači).
- Při prvním otevření se vybere datová složka (`data`). Prohlížeč si ji pamatuje; po restartu občas zeptá na povolení.
- Ve složce jsou dva soubory:
  - `historie.json` – historie jídelníčků 2017+,
  - `maestro-data.json` – uložené jídelníčky, oblíbená/smazaná/sloučená jídla, nastavení (zapisuje se automaticky při každé změně),
  - `jidelnicky\` – hotové jídelníčky (JSON) k případnému načtení.

## Soubory programu
`index.html`, `denni-menu.html`, `jidelnicky.html`, `tisk-jidelnicku.html`, `kod.js`, `tisk.js`, `boot.js`.

## Zveřejnění přes GitHub Pages
Repozitář → Settings → Pages → větev `main`, složka `/ (root)`. Pozor: GitHub Pages jsou veřejné, ale v repozitáři nejsou žádná data jídelníčků (složka `data` se nenahrává).
