# qanoh examples

Worked examples for qanoh: each one shows a small input with a crc diff problem and the exact report it produces.

## Example 1

```
$ qanoh sample1.txt
qanoh: digest 1: ok (crc diff)
```

Exit status: 0.

## Example 2

```
$ qanoh sample2.txt
qanoh: digest 2: warn (crc diff)
```

Exit status: 1.

## Example 3

```
$ qanoh sample3.txt
qanoh: digest 3: warn (crc diff)
```

Exit status: 1.

