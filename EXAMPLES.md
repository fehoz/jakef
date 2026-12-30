# nimax examples

Worked examples for nimax: each one shows a small input with a chunk guard problem and the exact report it produces.

## Example 1

```
$ nimax sample1.txt
nimax: digest 1: fix (chunk guard)
```

Exit status: 1.

## Example 2

```
$ nimax sample2.txt
nimax: digest 2: warn (chunk guard)
```

Exit status: 1.

## Example 3

```
$ nimax sample3.txt
nimax: digest 3: warn (chunk guard)
```

Exit status: 1.

