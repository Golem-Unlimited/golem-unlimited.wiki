# gu-provider 

## CreateSession - 37
will return `session_id`
```
{
  "image": {
    "cache_file": "xmr-stak.tgz",
    "url": "https://github-production-release-asset-2e65be.s3.amazonaws.com/148301913/44f42780-b5c0-11e8-9758-6d85b9dc1485?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20180920%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20180920T154956Z&X-Amz-Expires=300&X-Amz-Signature=90b6dbbcf8c406bb9ee24bbcffa865f4d2807229a580c92f512b6d7b22f9d849&X-Amz-SignedHeaders=host&actor_id=0&response-content-disposition=attachment%3B%20filename%3Dxmr-stak-MacOS.tgz&response-content-type=application%2Foctet-stream"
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
    {"Start":{ "executable": "/bin/sleep", "args": ["177"] } },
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

