# Regions

One line per region, with the spelling each model stores.

Columns of this list and the model column each one filters:

- **Motor**: Motor, `'City'[Region]`
- **Health SME**: Health SME, `'Cities'[Region]`
- **Leasing**: Leasing, `'Cities'[Region]`

Several stored values in one cell are separated by ` ; `. Each one is a separate value: put them all in the same `TREATAS`.
An empty cell means that model does not have it.

| Name | Also called | Motor | Health SME | Leasing |
|---|---|---|---|---|
| Al-Jouf | Jouf, Al Jawf, الجوف | Al-Jouf | Al-Jouf | Al-Jouf |
| Asir | Aseer, عسير | Asir | Asir | Asir |
| Baha | Al Baha, Al Bahah, الباحة | Baha | Baha | Baha |
| Eastern | Eastern Province, Sharqiyah, الشرقية | Eastern | Eastern | Eastern |
| Hail | حائل | Hail | Hail | Hail |
| Jizan | Jazan, جازان | Jizan | Jizan | Jizan |
| Madinah | Medina, المدينة | Madinah | Madinah | Madinah |
| Makkah | Mecca, Makkah region, Western region, مكة | Makkah | Makkah | Makkah |
| Najran | نجران | Najran | Najran | Najran |
| Northern Border | Northern Borders, الحدود الشمالية | Northern Border | Northern Border | Northern Border |
| Qasim | Qassim, Al Qassim, القصيم | Qasim | Qasim | Qasim |
| Riyadh | Riyad, Central region, الرياض | Riyadh | Riyadh | Riyadh  |
| Tabouk | Tabuk, تبوك | Tabouk | Tabouk | Tabouk |

In Leasing, Riyadh appears to be stored with an invisible trailing space. Filter it as the Leasing reference file describes, not with a plain "Riyadh".
