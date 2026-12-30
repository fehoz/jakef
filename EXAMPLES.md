# jilom examples

Worked examples for jilom: each one shows a small input with a dup fix problem and the exact report it produces.

## Example 1

```
$ jilom sample1.txt
jilom: row 1: ok (dup fix)
```

Exit status: 0.

## Example 2

```
$ jilom sample2.txt
jilom: row 2: warn (dup fix)
```

Exit status: 1.

## Example 3

```
$ jilom sample3.txt
jilom: row 3: warn (dup fix)
```

Exit status: 1.

