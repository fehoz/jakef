# metem examples

Worked examples for metem: each one shows a small input with a pragma audit problem and the exact report it produces.

## Example 1

```
$ metem sample1.txt
metem: statement 1: warn (pragma audit)
```

Exit status: 1.

## Example 2

```
$ metem sample2.txt
metem: statement 2: ok (pragma audit)
```

Exit status: 0.

## Example 3

```
$ metem sample3.txt
metem: statement 3: warn (pragma audit)
```

Exit status: 1.

