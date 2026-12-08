# Azerbaijan — OpenStreetMap places and cities

The named places and the cities of **Azerbaijan** (AZ), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 37,880 places in 4 part(s) of this repository
- 9,554 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **44 cities**, **146 towns** and 9,364 smaller settlements, 9,554 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Bakı | city | 40.3756 | 49.8328 |
| Biləsuvar | city | 39.4556 | 48.5485 |
| Biləsuvar | city | 39.4561 | 48.5466 |
| Bərdə | city | 40.3724 | 47.1310 |
| Bərdə | city | 40.3813 | 47.1246 |
| Cəlilabad | city | 39.2055 | 48.5093 |
| Cəlilabad | city | 39.2104 | 48.5051 |
| Gəncə | city | 40.6656 | 46.3372 |
| Gəncə | city | 40.6798 | 46.3597 |
| İmişli | city | 39.8700 | 48.0616 |
| İmişli | city | 39.8716 | 48.0595 |
| Laçın | city | 39.6406 | 46.5479 |
| Lənkəran | city | 38.7537 | 48.8539 |
| Lənkəran | city | 38.7621 | 48.8362 |
| Mingəçevir | city | 40.7647 | 47.0524 |
| Mingəçevir | city | 40.7718 | 47.0321 |
| Naxçıvan | city | 39.2153 | 45.4070 |
| Naxçıvan | city | 39.2175 | 45.4070 |
| Neftçala | city | 39.3790 | 49.2486 |
| Neftçala | city | 39.3864 | 49.2433 |
| Qubadlı | city | 39.3448 | 46.5815 |
| Sabirabad | city | 39.9988 | 48.4732 |
| Sabirabad | city | 40.0080 | 48.4750 |
| Sumqayıt | city | 40.5962 | 49.6697 |
| Tovuz | city | 40.9914 | 45.6153 |
| Tovuz | city | 40.9925 | 45.6159 |
| Xankəndi | city | 39.8182 | 46.7511 |
| Xaçmaz | city | 41.4603 | 48.8054 |
| Xaçmaz | city | 41.4655 | 48.8012 |
| Xocalı | city | 39.9106 | 46.7922 |
| Xırdalan | city | 40.4520 | 49.7450 |
| Xırdalan | city | 40.4532 | 49.7455 |
| Yardımlı | city | 38.9071 | 48.2423 |
| Yardımlı | city | 38.9082 | 48.2523 |
| Yevlax | city | 40.6109 | 47.1574 |
| Yevlax | city | 40.6116 | 47.1467 |
| Zəngilan | city | 39.0856 | 46.6533 |
| Şabran | city | 41.2067 | 48.9922 |
| Şabran | city | 41.2084 | 48.9947 |
| Şuşa | city | 39.7590 | 46.7450 |
| Şəki | city | 41.2002 | 47.1833 |
| Şəki | city | 41.2032 | 47.1803 |
| Şəmkir | city | 40.8231 | 46.0154 |
| Şəmkir | city | 40.8358 | 46.0246 |
| Astara | town | 38.4530 | 48.8747 |
| Astara | town | 38.4780 | 48.8725 |
| Ağcabədi | town | 40.0483 | 47.4519 |
| Ağcabədi | town | 40.0505 | 47.4607 |
| Ağdam | town | 39.9867 | 46.9239 |
| Ağdam | town | 39.9932 | 46.9305 |
| Ağdaş | town | 40.6440 | 47.4727 |
| Ağdaş | town | 40.6449 | 47.4746 |
| Ağdərə | town | 40.2097 | 46.8225 |
| Ağdərə | town | 40.2111 | 46.8143 |
| Ağstafa | town | 41.1138 | 45.4462 |
| Ağstafa | town | 41.1147 | 45.4490 |
| Ağsu | town | 40.5680 | 48.3944 |
| Ağsu | town | 40.5722 | 48.3974 |
| Babək | town | 39.1581 | 45.4428 |
| Babək | town | 39.1601 | 45.4449 |

The other 130 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
