# gu-provider 

## CreateSession - 37
will return `session_id`
```
{
  "image": {
    "cache_file": "xmr-stak.tgz",
    "url": "http://10.30.8.179:61622/app/images/monero-linux.tar.gz"
  },
  "name": "monero mining",
  "tags": [],
  "note": "None"
}
```

## SessionUpdate - 38
Will return `Vec<String>` with consecutive commands output. In case of error will stop processing further commands, and return shorter vec with failed command last.

### Start (async) and Exec (sync)
`Start` will return `child_id` and `Exec` will return `command output`.
```
{
  "session_id" : "9b4b4356-c73f-4e2d-9a7f-d38dd2aa2550",
  "commands": [ 
    { "Start": {
       "executable": "xmr-stak-MacOS/xmr-stak",
       "args": ["-C", "/Users/tworec/xmr-all-backends/pools.txt", "--noAMD"]
    } }
  ]
}
```

### Stop (sync)
```
{
  "session_id": "9b4b4356-c73f-4e2d-9a7f-d38dd2aa2550",
  "commands": [
    {"Stop": {"child_id": "78ebe66e-14b4-4ff7-aeba-8c148516e4ae"} }
  ]
}
```

## GetSessions - 39
will return `Vec<PeerSessionInfo>`
```
{}
```
empty json body

## DestroySession - 40
will return _Session closed_.
```
{"session_id" : "cc2410e4-b287-43c1-9620-450a9ed200a6"}
```
empty json body
