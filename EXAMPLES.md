# vomir examples

Worked examples for vomir: each one shows a small input with a footnote diff problem and the exact report it produces.

## Example 1

```
$ vomir sample1.txt
vomir: file 1: ok (footnote diff)
```

Exit status: 0.

## Example 2

```
$ vomir sample2.txt
vomir: file 2: warn (footnote diff)
```

Exit status: 1.

## Example 3

```
$ vomir sample3.txt
vomir: file 3: ok (footnote diff)
```

Exit status: 0.

