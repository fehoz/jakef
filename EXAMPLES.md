# puran examples

Worked examples for puran: each one shows a small input with a asn audit problem and the exact report it produces.

## Example 1

```
$ puran sample1.txt
puran: record 1: ok (asn audit)
```

Exit status: 0.

## Example 2

```
$ puran sample2.txt
puran: record 2: warn (asn audit)
```

Exit status: 1.

## Example 3

```
$ puran sample3.txt
puran: record 3: fix (asn audit)
```

Exit status: 1.

