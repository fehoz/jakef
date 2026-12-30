# kamef examples

Worked examples for kamef: each one shows a small input with a smart diff problem and the exact report it produces.

## Example 1

```
$ kamef sample1.txt
kamef: string 1: ok (smart diff)
```

Exit status: 0.

## Example 2

```
$ kamef sample2.txt
kamef: string 2: fix (smart diff)
```

Exit status: 1.

## Example 3

```
$ kamef sample3.txt
kamef: string 3: warn (smart diff)
```

Exit status: 1.

