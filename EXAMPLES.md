# lepuj examples

Worked examples for lepuj: each one shows a small input with a pragma sort problem and the exact report it produces.

## Example 1

```
$ lepuj sample1.txt
lepuj: statement 1: warn (pragma sort)
```

Exit status: 1.

## Example 2

```
$ lepuj sample2.txt
lepuj: statement 2: ok (pragma sort)
```

Exit status: 0.

## Example 3

```
$ lepuj sample3.txt
lepuj: statement 3: fix (pragma sort)
```

Exit status: 1.

