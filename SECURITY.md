# Bezpečnost – qr-text-public

## Model důvěrnosti

Tento repozitář a GitHub Pages (`/docs`) jsou **veřejné**. Obsah nahraný pro QR sdílení
je dostupný komukoli s URL nebo přístupem ke gitu. QR kód není přístupová kontrola.

## Generování HTML

Šablona `docs/template.html` vyžaduje HTML-escapování všech uživatelských polí
(`PAGE_TITLE`, `TEXT_CONTENT`, `TIMESTAMP`). Nevkládejte syrové HTML ani skripty.
Stránky mají Content-Security-Policy zakazující skripty (`script` přes `default-src 'none'`).

## Credentials

GitHub Personal Access Token (nebo obdobné tajemství) **nesmí** být v klientské aplikaci
ani v tomto repozitáři. Upload má jít přes backend s minimálními oprávněními.
Při podezření na únik token ihned zneplatněte v nastavení GitHubu.

## Hlášení

Bezpečnostní problémy hlaste vlastníkovi repozitáře soukromě (ne veřejným issue s detaily exploitů).
