# xumav examples

Worked examples for xumav: each one shows a small input with a wal audit problem and the exact report it produces.

## Example 1

```
$ xumav sample1.txt
xumav: statement 1: ok (wal audit)
```

Exit status: 0.

## Example 2

```
$ xumav sample2.txt
xumav: statement 2: ok (wal audit)
```

Exit status: 0.

## Example 3

```
$ xumav sample3.txt
xumav: statement 3: warn (wal audit)
```

Exit status: 1.

