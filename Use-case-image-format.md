# Mining

```
+[/]
  + gu-mine 
  + app/ ...
```

## gu-mine cli spec

```
$ ./gu-mine spec
  { "currency": 'XMR', "modes": ["CPU", "GPU"], "benchmark": {"CPU": 90, "GPU": 90} }
```

```
$ ./gu-mine set-addr "0x979db95461652299c34e15df09441b8dfc4edf7a"
{"Ok": null}
```

```
$ ./gu-mine bench-cpu
{"hashrate": 60}
```

```
$ ./gu-mine bench-gpu
{"hashrate": 60}
```

```
$ ./gu-mine mine-cpu
....
```

```
$ ./gu-mine mine-gpu
....
```

