# Implementace Cookie lišty

 - nakopírujte složku *cookieToolbar* do hlavního adresáře webu
 - vytvořte konfigurační soubor:
	 - upravením vzorového souboru
	 - vygenerováním pomocí PHP třídy
- vložte kód do HTML stránky (např. do index.html):
```
<link rel='stylesheet' href='/cookieToolbar/bundle.css'>  
<script defer src='/cookieToolbar/bundle.js'></script>
<script src='/cookieToolbar/cookies.js'></script>
```
- pokud konfiguračnímu souboru nastavíte jiný název nebo ho uložíte do podreasáře - je potřeba to nastavit v HTML tagu:
  `<html lang="cs" data-cookieToolbar="/cookieToolbarConfig.php">`

Hotovo :)

