# Matosinhos Real-Estate Dashboard (Voilá, Upload-Only)

**This app does not load from any local default path.**  
You must upload your Excel file at runtime.

## 🚀 Launch with Binder + Voilá
Replace `YOURUSER` and `YOURREPO`:
```
https://mybinder.org/v2/gh/YOURUSER/YOURREPO/HEAD?urlpath=voila/render/dashboard.ipynb
```

## 📂 Files in this repo
- `dashboard.ipynb` — interactive dashboard notebook (upload-only)
- `requirements.txt` — dependencies pinned for Binder/Voilá
- `voila.json` — shows traceback if an error occurs (useful for debugging)

## 📊 Data requirements
- Upload an `.xlsx` file with a sheet named **`Geral`**.
- Columns used (if present): `Preço`, `Preço m²`, `Área Bruta`, `Área Útil`, `Tipologia`, `Localização`, `Moradia`.
