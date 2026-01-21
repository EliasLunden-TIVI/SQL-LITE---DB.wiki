## With-Letter

* Every Word or value with the corresponding `ASCII` charecter can be chosen:

```SQL
SELECT word FROM Words WHERE word LIKE '%A%';
--- Selects all words with the uppercase letter A
```
**Example**

```SQL
Words: | Apple | Banana | Melon |

SELECT word FROM Words WHERE word LIKE '%A%';
--- Returns | Apple | Banana |
```
* You can check for strings of specific charecters:

```SQL
Words: | Apple | Banana | Melon | Pineapple |

SELECT word FROM Words WHERE word LIKE '%le%';
--- Returns | Apple | Pineapple |
```

* You can also check for multiple / repeating charecters:

```SQL
Words: | Apple | Banana | Melon |

SELECT word FROM Words WHERE word LIKE '%a%a%';
--- Returns | Banana |
```

## Per-Letter

* A specific `INDEX` of a word can be checked for a specific word or charecter:

```SQL
SELECT word FROM Words WHERE word LIKE '%_A%';
--- Selects all words with the uppercase letter A as their 2 letter 
```

**Example**

```SQL
Words: | Apple | Banana | Melon |

SELECT word FROM Words WHERE word LIKE '%_A%';
--- Returns | Banana |
```

* You can check a specific `Charecter` (I:E the first charecter in a `Cell`)

```SQL
SELECT word FROM Words WHERE word LIKE 'A%';
--- Selects all words that start with the letter A
--- This logic is the same in getting the last letter but in inverse
```

**Example**

```SQL
Words: | Apple | Banana | Melon |

SELECT word FROM Words WHERE word LIKE 'A%';
--- Returns | Apple |
```

## Arguement

* LIKE can be used as an arguement:

**Example**

```SQL 
SELECT word FROM Words WHERE word LIKE '%a%a%' AND word NOT LIKE '%a%a%a%';
--- Returns Words where there are 2 a letters but not 3 a letters.
```