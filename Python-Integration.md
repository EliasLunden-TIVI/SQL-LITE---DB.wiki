* SQLlite intregrates well with Python.

**Example:**

``` Python SQL 
nimi = input("Tuotteen nimi: ")

hinta = db.execute("""
                   SELECT hinta FROM Tuotteet WHERE nimi = ?
                   """, [nimi]).fetchone()

if hinta:
    print("Hinta on", hinta[0])
else:
    print("Ei löytynyt") 

```

> [!NOTE]
> This page contains information for Database handling with VS code.
Explanation:

* DB.Execute runs the inputted SQLite code. The output of the operation can be saved to a variable like Hinta.
* You can use user inputted variables in SQLite. I:E 


```PY
nimi = input("Tuotteen nimi: ")
/// I:E Input = Fish
```

For example its used here to replace the `?`

``` SQL

SELECT hinta FROM Tuotteet WHERE nimi = ? 

```

Ending basically like this:

``` SQL

SELECT hinta FROM Tuotteet WHERE nimi = Fish 

```