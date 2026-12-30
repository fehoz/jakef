# tolax examples

Worked examples for tolax: each one shows a small input with a bogon guard problem and the exact report it produces.

## Example 1

```
$ tolax sample1.txt
tolax: record 1: ok (bogon guard)
```

Exit status: 0.

## Example 2

```
$ tolax sample2.txt
tolax: record 2: ok (bogon guard)
```

Exit status: 0.

## Example 3

```
$ tolax sample3.txt
tolax: record 3: warn (bogon guard)
```

Exit status: 1.

