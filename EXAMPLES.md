# giqax examples

Worked examples for giqax: each one shows a small input with a latency stats problem and the exact report it produces.

## Example 1

```
$ giqax sample1.txt
giqax: line 1: warn (latency stats)
```

Exit status: 1.

## Example 2

```
$ giqax sample2.txt
giqax: line 2: ok (latency stats)
```

Exit status: 0.

## Example 3

```
$ giqax sample3.txt
giqax: line 3: fix (latency stats)
```

Exit status: 1.

