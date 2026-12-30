# potev examples

Worked examples for potev: each one shows a small input with a merkle lint problem and the exact report it produces.

## Example 1

```
$ potev sample1.txt
potev: digest 1: ok (merkle lint)
```

Exit status: 0.

## Example 2

```
$ potev sample2.txt
potev: digest 2: fix (merkle lint)
```

Exit status: 1.

## Example 3

```
$ potev sample3.txt
potev: digest 3: warn (merkle lint)
```

Exit status: 1.

