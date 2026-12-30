# xives examples

Worked examples for xives: each one shows a small input with a dotenv score problem and the exact report it produces.

## Example 1

```
$ xives sample1.txt
xives: variable 1: fix (dotenv score)
```

Exit status: 1.

## Example 2

```
$ xives sample2.txt
xives: variable 2: warn (dotenv score)
```

Exit status: 1.

## Example 3

```
$ xives sample3.txt
xives: variable 3: ok (dotenv score)
```

Exit status: 0.

