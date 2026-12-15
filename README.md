# Mr. Panini, Jälleenmyyjäksi: wireframe-proto

Klikattava harmaasävyinen wireframe uudistetusta sivusta https://mrpanini.fi/jalleenmyyjaksi/.

| Sivu | Tiedosto |
|---|---|
| Etusivu (hub) | `index.html` |
| Segmenttisivu: Baarit, pubit ja viihdepaikat | `baarit.html` |

Muiden segmenttien sivuja ei ole vielä tehty, joten niiden kortit eivät vie mihinkään.

Sivut toimivat leveyksillä 1440 ja 390 px. Kombo-osion Panini/Pita-valinta vaihtaa kuvan ja kombot. ⚠-merkki tarkoittaa tietoa, joka puuttuu vielä Mr. Paniniltä.

## Lähde

Hyväksytty lähde on Claude Design -canvas. Nämä sivut generoidaan sen artboardeista, eikä niitä muokata käsin:

```
cd canvas && python3 tyokalut/pages.py ../
```

Aiemmat prototyypit (lokakuun v1 ja canvaksen valinnoista koottu v2) on poistettu. Ne löytyvät git-historiasta.
