# gu-provider 

## CreateSession - 37
will return `session_id`
```
{
  "image": {
    "cache_file": "xmr-stak.tgz",
    "url": "https://github.com/tworec/xmr-stak/releases/download/2.4.7-binaries/xmr-stak-MacOS.tgz"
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
    {"Exec":{ "executable": "/bin/pwd", "args": [] } },
    {"Exec":{ "executable": "/bin/echo", "args": ["lol"] } },
    {"Start":{ "executable": "xmr-stak-MacOS/xmr-stak", "args": ["-C", "/Users/tworec/xmr-all-backends/pools.txt", "--noAMD"] } },
    {"Exec":{ "executable": "/bin/echo", "args": ["pol"] } }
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

