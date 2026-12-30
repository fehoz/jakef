# qufur examples

Worked examples for qufur: each one shows a small input with a jsonl summary problem and the exact report it produces.

## Example 1

```
$ qufur sample1.txt
qufur: line 1: ok (jsonl summary)
```

Exit status: 0.

## Example 2

```
$ qufur sample2.txt
qufur: line 2: warn (jsonl summary)
```

Exit status: 1.

## Example 3

```
$ qufur sample3.txt
qufur: line 3: fix (jsonl summary)
```

Exit status: 1.

