# Norway — OpenStreetMap places and cities

The named places and the cities of **Norway** (NO), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 697,957 places in 53 part(s) of this repository
- 218,166 cities, towns, villages and hamlets in 17 file(s) under `cities/`
- 106,117 transport stops and 2,119 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **20 cities**, **132 towns** and 218,014 smaller settlements, 218,166 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Arendal | city | 58.4600 | 8.7653 |
| Bergen | city | 60.3943 | 5.3259 |
| Bodø | city | 67.2844 | 14.3818 |
| Drammen | city | 59.7437 | 10.2044 |
| Fredrikstad | city | 59.2134 | 10.9362 |
| Hamar | city | 60.7947 | 11.0681 |
| Haugesund | city | 59.4138 | 5.2681 |
| Kristiansand | city | 58.1461 | 7.9957 |
| Moss | city | 59.4348 | 10.6620 |
| Oslo | city | 59.9133 | 10.7390 |
| Porsgrunn | city | 59.1408 | 9.6562 |
| Sandefjord | city | 59.1300 | 10.2256 |
| Sandnes | city | 58.8520 | 5.7375 |
| Sarpsborg | city | 59.2839 | 11.1096 |
| Skien | city | 59.2091 | 9.6075 |
| Stavanger | city | 58.9700 | 5.7318 |
| Tromsø | city | 69.6516 | 18.9559 |
| Trondheim | city | 63.4305 | 10.3952 |
| Tønsberg | city | 59.2677 | 10.4081 |
| Ålesund | city | 62.4711 | 6.1552 |
| Alta | town | 69.9666 | 23.2733 |
| Asker | town | 59.8353 | 10.4336 |
| Askim | town | 59.5832 | 11.1642 |
| Bardufoss | town | 69.0656 | 18.5159 |
| Berlevåg | town | 70.8578 | 29.0860 |
| Brekstad | town | 63.6869 | 9.6665 |
| Brevik | town | 59.0529 | 9.7000 |
| Brumunddal | town | 60.8849 | 10.9418 |
| Brumunddal | town | 60.8849 | 10.9425 |
| Bryne | town | 58.7355 | 5.6478 |
| Brønnøysund | town | 65.4749 | 12.2116 |
| Bø | town | 59.4131 | 9.0665 |
| Deanušaldi - Tana bru | town | 70.1986 | 28.1881 |
| Drøbak | town | 59.6633 | 10.6293 |
| Drøbak | town | 59.6708 | 10.6429 |
| Egersund | town | 58.4515 | 6.0008 |
| Eidsvoll | town | 60.3286 | 11.2614 |
| Elverum | town | 60.8815 | 11.5622 |
| Fagernes | town | 60.9861 | 9.2364 |
| Farsund | town | 58.0951 | 6.8048 |
| Fauske | town | 67.2589 | 15.3946 |
| Finnsnes | town | 69.2296 | 17.9813 |
| Flekkefjord | town | 58.2973 | 6.6604 |
| Florø | town | 61.6003 | 5.0350 |
| Fosnavåg | town | 62.3421 | 5.6342 |
| Førde | town | 61.4522 | 5.8572 |
| Gjøvik | town | 60.7966 | 10.6935 |
| Glomfjord | town | 66.8166 | 13.9436 |
| Gol | town | 60.7014 | 8.9455 |
| Gran | town | 60.3591 | 10.5729 |
| Grimstad | town | 58.3413 | 8.5934 |
| Guovdageaidnu - Kautokeino | town | 69.0124 | 23.0413 |
| Halden | town | 59.1246 | 11.3877 |
| Hammerfest | town | 70.6628 | 23.6831 |
| Harstad | town | 68.7999 | 16.5440 |
| Hokksund | town | 59.7712 | 9.9095 |
| Holmestrand | town | 59.4900 | 10.3150 |
| Honningsvåg | town | 70.9803 | 25.9778 |
| Horten | town | 59.4156 | 10.4851 |
| Hønefoss | town | 60.1662 | 10.2555 |
| Jessheim | town | 60.1415 | 11.1752 |
| Jevnaker | town | 60.2410 | 10.3855 |
| Jørpeland | town | 59.0209 | 6.0394 |
| Kirkenes | town | 69.7271 | 30.0449 |
| Kleppestø | town | 60.4084 | 5.2276 |
| Knarvik | town | 60.5461 | 5.2854 |
| Kolvereid | town | 64.8647 | 11.6027 |
| Kongsberg | town | 59.6695 | 9.6509 |
| Kongsvinger | town | 60.1909 | 11.9987 |
| Kopervik | town | 59.2836 | 5.3067 |
| Kragerø | town | 58.8696 | 9.4142 |
| Kristiansund | town | 63.1118 | 7.7324 |
| Kárášjohka - Karasjok | town | 69.4719 | 25.5111 |
| Lakselv | town | 70.0525 | 24.9607 |
| Langesund | town | 59.0007 | 9.7484 |
| Larvik | town | 59.0532 | 10.0272 |
| Leirvik | town | 59.7809 | 5.5006 |
| Leknes | town | 68.1475 | 13.6115 |
| Levanger | town | 63.7463 | 11.3000 |
| Lillehammer | town | 61.1146 | 10.4670 |
| Lillesand | town | 58.2490 | 8.3779 |
| Lillestrøm | town | 59.9559 | 11.0491 |
| Longyearbyen | town | 78.2232 | 15.6464 |
| Lyngdal | town | 58.1380 | 7.0686 |
| Lørenskog | town | 59.9278 | 10.9613 |
| Mandal | town | 58.0268 | 7.4535 |
| Mo i Rana | town | 66.3111 | 14.1387 |
| Moelv | town | 60.9298 | 10.7000 |
| Molde | town | 62.7377 | 7.1590 |
| Mosjøen | town | 65.8375 | 13.1892 |
| Mysen | town | 59.5557 | 11.3260 |
| Måløy | town | 61.9337 | 5.1129 |
| Namsos | town | 64.4663 | 11.4958 |
| Narvik | town | 68.4384 | 17.4272 |
| Nesoddtangen | town | 59.8561 | 10.6616 |
| Nordfjordeid | town | 61.9077 | 5.9891 |
| Notodden | town | 59.5593 | 9.2593 |
| Odda | town | 60.0679 | 6.5469 |
| Oppdal | town | 62.5951 | 9.6896 |
| Orkanger | town | 63.3048 | 9.8497 |
| Osøyro | town | 60.1859 | 5.4700 |
| Otta | town | 61.7712 | 9.5352 |
| Rakkestad | town | 59.4280 | 11.3399 |
| Randaberg | town | 58.9995 | 5.6166 |
| Raufoss | town | 60.7261 | 10.6133 |
| Risør | town | 58.7206 | 9.2343 |
| Rjukan | town | 59.8787 | 8.5942 |
| Rognan | town | 67.1014 | 15.3936 |
| Råholt | town | 60.2839 | 11.1729 |
| Røros | town | 62.5746 | 11.3836 |
| Rørvik | town | 64.8616 | 11.2379 |
| Sandnessjøen | town | 66.0216 | 12.6317 |
| Sandvika | town | 59.8921 | 10.5250 |
| Sauda | town | 59.6506 | 6.3537 |
| Ski | town | 59.7199 | 10.8383 |
| Skudeneshavn | town | 59.1497 | 5.2582 |
| Sogndal | town | 61.2312 | 7.1029 |
| Sola | town | 58.8860 | 5.6479 |
| Sortland | town | 68.6951 | 15.4148 |
| Stange | town | 60.7177 | 11.1924 |
| Stathelle | town | 59.0439 | 9.6953 |
| Stavern | town | 58.9983 | 10.0360 |
| Steinkjer | town | 64.0152 | 11.4957 |
| Stjørdal | town | 63.4684 | 10.9239 |
| Stokmarknes | town | 68.5670 | 14.9133 |
| Storslett | town | 69.7678 | 21.0245 |
| Straume | town | 60.3584 | 5.1235 |
| Sunndalsøra | town | 62.6752 | 8.5633 |
| Svelvik | town | 59.6135 | 10.4091 |
| Svolvær | town | 68.2322 | 14.5646 |
| Tvedestrand | town | 58.6226 | 8.9312 |
| Tynset | town | 62.2743 | 10.7769 |
| Ulsteinvik | town | 62.3427 | 5.8469 |
| Utsjoki | town | 69.9076 | 27.0252 |
| Vadsø | town | 70.0741 | 29.7498 |
| Vardø | town | 70.3702 | 31.1077 |
| Vennesla | town | 58.2694 | 7.9725 |
| Verdalsøra | town | 63.7928 | 11.4820 |
| Vestby | town | 59.6025 | 10.7474 |
| Vikersund | town | 59.9661 | 9.9949 |
| Vinstra | town | 61.5965 | 9.7362 |
| Volda | town | 62.1451 | 6.0668 |
| Vossavangen | town | 60.6287 | 6.4147 |
| Åkrehamn | town | 59.2608 | 5.1860 |
| Ålgård | town | 58.7692 | 5.8472 |
| Åndalsnes | town | 62.5682 | 7.6868 |
| Ås | town | 59.6639 | 10.7909 |
| Åsgårdstrand | town | 59.3491 | 10.4680 |
| Ørland | town | 63.7649 | 9.8086 |
| Ørnes | town | 66.8731 | 13.7061 |
| Ørsta | town | 62.2011 | 6.1239 |
| Баренцбург | town | 78.0654 | 14.2172 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
