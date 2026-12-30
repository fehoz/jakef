# gurip examples

Worked examples for gurip: each one shows a small input with a ttl lint problem and the exact report it produces.

## Example 1

```
$ gurip sample1.txt
gurip: record 1: warn (ttl lint)
```

Exit status: 1.

## Example 2

```
$ gurip sample2.txt
gurip: record 2: ok (ttl lint)
```

Exit status: 0.

## Example 3

```
$ gurip sample3.txt
gurip: record 3: fix (ttl lint)
```

Exit status: 1.

