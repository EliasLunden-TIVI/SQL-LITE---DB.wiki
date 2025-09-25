## With-Letter

* Every Word or value with the corresponding `ASCII` charecter can be checked and chosen.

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

## Per-Letter

* A specific `INDEX` of a word can be checked for a specific word or charecter.

```SQL
SELECT word FROM Words WHERE word LIKE '%_A%';
--- Selects all words with the uppercase letter A as their 2 letter 
```

**Example**

```SQL
Words: | Apple | Banana | Melon |

SELECT word FROM Words WHERE word LIKE '%A%';
--- Returns | Banana |
```