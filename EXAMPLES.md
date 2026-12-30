# lazit examples

Worked examples for lazit: each one shows a small input with a dedup lint problem and the exact report it produces.

## Example 1

```
$ lazit sample1.txt
lazit: line 1: fix (dedup lint)
```

Exit status: 1.

## Example 2

```
$ lazit sample2.txt
lazit: line 2: warn (dedup lint)
```

Exit status: 1.

## Example 3

```
$ lazit sample3.txt
lazit: line 3: ok (dedup lint)
```

Exit status: 0.

