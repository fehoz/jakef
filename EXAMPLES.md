# lowaf examples

Worked examples for lowaf: each one shows a small input with a ini audit problem and the exact report it produces.

## Example 1

```
$ lowaf sample1.txt
lowaf: variable 1: fix (ini audit)
```

Exit status: 1.

## Example 2

```
$ lowaf sample2.txt
lowaf: variable 2: ok (ini audit)
```

Exit status: 0.

## Example 3

```
$ lowaf sample3.txt
lowaf: variable 3: warn (ini audit)
```

Exit status: 1.

