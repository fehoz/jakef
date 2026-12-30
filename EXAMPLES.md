# wefit examples

Worked examples for wefit: each one shows a small input with a width audit problem and the exact report it produces.

## Example 1

```
$ wefit sample1.txt
wefit: row 1: ok (width audit)
```

Exit status: 0.

## Example 2

```
$ wefit sample2.txt
wefit: row 2: warn (width audit)
```

Exit status: 1.

## Example 3

```
$ wefit sample3.txt
wefit: row 3: warn (width audit)
```

Exit status: 1.

