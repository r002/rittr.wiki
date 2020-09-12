```
rittr_dev=> select * from users;
 id |      name      | sovereignty |        email        |   avatar    |         created_on         | last_login
----+----------------+-------------+---------------------+-------------+----------------------------+------------
  1 | Robert         | Robertland  | robert@ilope.org    | olaf.png    | 2020-09-12 14:28:59.018256 |
  2 | Bernie         | Berntopia   | bernie@example.com  | bernie.png  | 2020-09-12 14:28:59.021901 |
  3 | Joe            | Joeville    | joe@example.com     | biden.jpg   | 2020-09-12 14:28:59.022846 |
  4 | Obama          | Obamatown   | obama@example.com   | obama.jpg   | 2020-09-12 14:28:59.023714 |
  5 | Trump          | Trumplandia | trump@example.com   | trump.jpg   | 2020-09-12 14:28:59.024612 |
  6 | Anna           | Arendelle   | Anna@example.com    | anna.png    | 2020-09-12 14:28:59.025581 |
  7 | Taylor Swift   | Taylortown  | taylor@example.com  | taylor.png  | 2020-09-12 14:28:59.026274 |
  8 | Dwayne Johnson | Rockworld   | TheRock@example.com | therock.png | 2020-09-12 14:28:59.026939 |
(8 rows)
```

```
rittr_dev=> select * from edict_categories;
 id | category |         created_on
----+----------+----------------------------
  1 | Politics | 2020-09-09 18:15:01.834844
  2 | Music    | 2020-09-09 18:15:01.837662
  3 | Movies   | 2020-09-09 18:15:01.838618
  4 | Sports   | 2020-09-09 18:15:01.839512
(4 rows)
```

```
rittr_dev=> select * from edict_mediums;
 id | medium |         created_on
----+--------+----------------------------
  1 | text   | 2020-09-09 18:15:01.849269
  2 | media  | 2020-09-09 18:15:01.853207
  3 | image  | 2020-09-09 18:15:01.854282
(3 rows)
```