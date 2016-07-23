## Verificare differenze di numero di corse della stessa rotta in due direzioni in un giorno feriale

Query:

```SQL
SELECT route_id AS "rotta",quantita_direzione0,quantita_direzione1, ("quantita_direzione0"-"quantita_direzione1") 
AS differenza
FROM (SELECT * FROM (SELECT count(*)AS quantita_direzione0,"route_id"
FROM "trips"
where service_id="FR" AND direction_id=0
GROUP BY route_id) 
JOIN (SELECT count(*)AS quantita_direzione1,"route_id"
FROM "trips"
where service_id="FR" AND direction_id=1
GROUP BY route_id
) using (route_id))
where differenza != 0
```

Esempio output:

| rotta | quantita_direzione0 | quantita_direzione1 | differenza | 
|-------|---------------------|---------------------|------------| 
| 101   | 192                 | 193                 | -1         | 
| 210   | 38                  | 39                  | -1         | 
| 309   | 55                  | 54                  | 1          | 
| 389   | 2                   | 1                   | 1          | 
| 462   | 34                  | 32                  | 2          | 
| 616   | 46                  | 48                  | -2         | 
| 628   | 54                  | 47                  | 7          | 
| 628P  | 13                  | 12                  | 1          | 
| 704   | 45                  | 47                  | -2         | 
| 731   | 45                  | 48                  | -3         | 
