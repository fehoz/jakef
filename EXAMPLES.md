# vuhud examples

Worked examples for vuhud: each one shows a small input with a lock summary problem and the exact report it produces.

## Example 1

```
$ vuhud sample1.txt
vuhud: statement 1: ok (lock summary)
```

Exit status: 0.

## Example 2

```
$ vuhud sample2.txt
vuhud: statement 2: fix (lock summary)
```

Exit status: 1.

## Example 3

```
$ vuhud sample3.txt
vuhud: statement 3: warn (lock summary)
```

Exit status: 1.

