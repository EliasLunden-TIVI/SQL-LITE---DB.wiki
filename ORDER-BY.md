## ORDER BY

``` SQL SELECT word
FROM Words
ORDER BY word ASC
LIMIT 1 OFFSET 1;
```

## LIMIT

* Dictates how many cells are chosen at max. Overwrites other rules.

``` SQL SELECT word
FROM Words
ORDER BY word ASC
LIMIT 1

--- [1, 2, 3]

--- COUNTS ONLY 1

``` 

## OFFSET

* Dictates where the choosing process starts.

``` SQL SELECT word
FROM Words
ORDER BY word ASC
LIMIT 1 OFFSET 1;

--- [1, 2, 3]

--- COUNTING STARTS AT 2

``` 