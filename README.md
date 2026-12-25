# Hearthstone Ekrāna Tulkotājs (EN → LV)

Šis ir gatavs Android (Kotlin) projekts ar **Google ML Kit OCR**, **ML Kit tulkošanu** un **Hearthstone terminu vārdnīcu**.

## Kā iegūt gatavu `.apk` ar GitHub (bez Android Studio)

1. Izpako šo `.zip` arhīvu.
2. Ieiet [GitHub](https://github.com/new) un izveido jaunu repozitoriju (piem., `hearthstone-translator`).
3. Uzspied **uploading an existing file** un ievelc visus izpakotos failus (pārliecinies, ka iekļauta arī `.github/workflows/build.yml` mape!).
4. Saglabā (`Commit changes`).
5. Atver cilni **Actions** — GitHub automātiski nokompilēs projektu.
6. Kad būve ir zaļa (1–2 minūtes), uzspied uz tās un sadaļā **Artifacts** lejupielādē `app-debug`.
7. Izpako `app-debug.zip` un uzinstalē `app-debug.apk` savā telefonā.

## Lietošana
1. Atver lietotni un pagaidi, kamēr lejupielādējas EN→LV modelis.
2. Nospied **1. Atļaut zīmēšanu virs lietotnēm**.
3. Nospied **2. Palaist tulkotāju**.
4. Atver **Hearthstone** — nospied peldošo pogu **Tulkot**, lai pārtulkotu ekrānā redzamo karti.
