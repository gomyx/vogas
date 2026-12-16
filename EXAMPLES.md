# vogas examples

Worked examples for vogas: each one shows a small input with a dmarc policy problem and the exact report it produces.

## Example 1

```
$ vogas sample1.txt
vogas: record 1: ok (dmarc policy)
```

Exit status: 0.

## Example 2

```
$ vogas sample2.txt
vogas: record 2: ok (dmarc policy)
```

Exit status: 0.

## Example 3

```
$ vogas sample3.txt
vogas: record 3: fix (dmarc policy)
```

Exit status: 1.

