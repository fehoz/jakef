# kogep examples

Worked examples for kogep: each one shows a small input with a json score problem and the exact report it produces.

## Example 1

```
$ kogep sample1.txt
kogep: line 1: warn (json score)
```

Exit status: 1.

## Example 2

```
$ kogep sample2.txt
kogep: line 2: fix (json score)
```

Exit status: 1.

## Example 3

```
$ kogep sample3.txt
kogep: line 3: ok (json score)
```

Exit status: 0.

