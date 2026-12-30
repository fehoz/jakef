# raxes examples

Worked examples for raxes: each one shows a small input with a dedup summary problem and the exact report it produces.

## Example 1

```
$ raxes sample1.txt
raxes: line 1: ok (dedup summary)
```

Exit status: 0.

## Example 2

```
$ raxes sample2.txt
raxes: line 2: fix (dedup summary)
```

Exit status: 1.

## Example 3

```
$ raxes sample3.txt
raxes: line 3: ok (dedup summary)
```

Exit status: 0.

