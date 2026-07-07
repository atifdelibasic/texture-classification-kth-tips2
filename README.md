# Klasifikacija tekstura na skupu KTH-TIPS2-b

Usporedba tri klasična deskriptora teksture (LBP, GLCM/Haralick i Gaborovih filtera) na skupu KTH-TIPS2-b, uz SVM klasifikator i evaluaciju po metrikama accuracy i macro F1-score.

## Metode

- **LBP** (Local Binary Patterns), višeskalni "uniform" histogrami
- **GLCM / Haralick**, značajke iz matrice su-pojavljivanja sivih razina
- **Gabor**, energija odziva banke filtera po skali i orijentaciji
- **Kombinovano**, konkatenacija sva tri deskriptora

Klasifikator: SVM (RBF jezgra) uz `StandardScaler`, stratificirani split 70/30, `random_state=42`.

## Rezultati

Na kompletnom skupu (4752 slike, 11 materijala):

| Metoda | Accuracy | Macro F1 |
|---|---|---|
| LBP | 0.977 | 0.977 |
| GLCM / Haralick | 0.767 | 0.758 |
| Gabor | 0.942 | 0.942 |
| Kombinovano | 0.995 | 0.995 |

## Pokretanje

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m ipykernel install --user --name texture-kth --display-name "Python (texture-kth)"
```

Otvoriti `Texture_Classification_KTH_TIPS2.ipynb`, odabrati kernel `Python (texture-kth)` i pokrenuti sve ćelije. Skup KTH-TIPS2-b (~386 MB) preuzima se automatski u `data/` pri prvom pokretanju.

Parametar `MAX_PER_CLASS` (ćelija s konfiguracijom): `150` za brzi test, `None` za pun skup.

## Podaci

KTH-TIPS2-b: 11 materijala, po 4 fizička uzorka, slike 200×200 px snimane pod različitim osvjetljenjem, pozom i skalom. Izvor: <https://www.csc.kth.se/cvap/databases/kth-tips/>
