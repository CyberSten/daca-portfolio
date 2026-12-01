# Nädal 4 – SQL GROUP BY ja koondfunktsioonid

## Roll C – Inventuuristatistika

Analüüsisin UrbanStyle'i tootekategooriaid, toodete hindu ja müügikoguseid. Kasutasin SQL-i `GROUP BY`, `HAVING` ja aknafunktsiooni `ROW_NUMBER()`.

### 1. Tootekategooriate ülevaade

| Kategooria | Tooteid | Keskmine hind (€) |
|---|---:|---:|
| Meesteriided | 82 | 189,91 |
| Jalanõud | 73 | 214,10 |
| Lasteriided | 70 | 85,30 |
| Naisteriided | 70 | 192,58 |
| Aksessuaarid | 67 | 125,71 |

### 2. Müüdud kogused

| Kategooria | Müüdud ühikuid | Keskmine müük toote kohta |
|---|---:|---:|
| Meesteriided | 4121 | 50,88 |
| Jalanõud | 3737 | 52,63 |
| Lasteriided | 3686 | 54,21 |
| Naisteriided | 3604 | 53,00 |
| Aksessuaarid | 3231 | 52,11 |

### 3. TOP 3 toodete müük kategooriate kaupa

- Aksessuaarid: 47, 44 ja 0 ühikut.
- Jalanõud: 63, 45 ja 49 ühikut.
- Lasteriided: 59, 63 ja 43 ühikut.
- Meesteriided: 52, 49 ja 42 ühikut.
- Naisteriided: 64, 69 ja 71 ühikut.

### Peamised järeldused

- Kõige rohkem müüdi meesteriideid – 4121 ühikut.
- Kõrgeim keskmine müük toote kohta oli lasteriietel – 54,21 ühikut.
- Kõige kõrgem keskmine tootehind oli jalanõudel – 214,10 €.
- Üks kolmest kõige kallimast aksessuaarist ei müünud üldse.

### Soovitused

Keskenduda hästi müüvatele kategooriatele ja uurida nõrgema müügiga tooteid. Kasumlikkuse hindamiseks on vaja lisaks toodete omahindu ja kasumimarginaale.

### Puuduvad andmed

Kampaaniakulud ROI arvutamiseks, toodete omahinnad ja kasumimarginaalid ning kliendirahulolu hinnangud.

### Failid

- `week4_roll_c_aggregation.sql` – SQL-päringud ja analüüs.


