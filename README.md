# CV - Jean-François Da Silva

Administrateur systèmes et bases de données · Nice / Monaco

Site : https://jfdslv.fr/ (alias : https://bistiti.github.io/cv/)

Site statique, sans build. Pages : `index.html` (CV), `mentions-legales.html` et `404.html` (page introuvable de GitHub Pages).
Polices auto-hébergées (`fonts/`, `fonts.css`), styles dans `styles.css`.
CV PDF téléchargeable : `CV_JFDS.pdf`.

## Régénérer le CV PDF

`CV_JFDS.pdf` est produit à partir de `cv-pdf.html` (A4, une page, mêmes polices et couleurs que le site).
Après modification du HTML, depuis ce dossier :

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --no-pdf-header-footer --virtual-time-budget=5000 --print-to-pdf="$PWD\CV_JFDS.pdf" "file:///$($PWD -replace '\','/')/cv-pdf.html"
```

Ouvrir ensuite le PDF pour vérifier qu'il tient sur une page et qu'il ne s'agit pas d'une page d'erreur.
