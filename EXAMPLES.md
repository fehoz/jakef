# pavox examples

Worked examples for pavox: each one shows a small input with a dedup sort problem and the exact report it produces.

## Example 1

```
$ pavox sample1.txt
pavox: line 1: ok (dedup sort)
```

Exit status: 0.

## Example 2

```
$ pavox sample2.txt
pavox: line 2: fix (dedup sort)
```

Exit status: 1.

## Example 3

```
$ pavox sample3.txt
pavox: line 3: fix (dedup sort)
```

Exit status: 1.

