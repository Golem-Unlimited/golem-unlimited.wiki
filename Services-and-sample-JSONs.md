# gu-provider 

Following REST queries have POST requst type and are on endpoints:

`http://{providerAddr}/m/{operationID}`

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

### Exec (sync)
`Exec` will return `command output`.
```
{
  "session_id" : "6a7ad4ff-1b78-4c6e-9210-72ef3f9a3ff8",
  "commands": [ 
    { "Exec": {
       "executable": "gu-mine",
       "args": ["spec"]
    } }
  ]
}
```

### Start (async)
`Start` will return `child_id`
```
{
  "session_id" : "6a7ad4ff-1b78-4c6e-9210-72ef3f9a3ff8",
  "commands": [ 
    { "Start": {
       "executable": "gu-mine",
       "args": ["mine-cpu"]
    } }
  ]
}
```

### Stop (sync)
will return `Killed`
```
{
  "session_id": "9b4b4356-c73f-4e2d-9a7f-d38dd2aa2550",
  "commands": [
    {"Stop": {"child_id": "78ebe66e-14b4-4ff7-aeba-8c148516e4ae"} }
  ]
}
```
### Add and Del Tags
will return `tags inserted. Current tags are: ["zima", "lato"]`
```
{"session_id" : "441631ad-8f10-427b-ad72-c1da9013b625", "commands": [ 
  {"Add/Del-Tags": ["zima", "lato"]  }
] }
```

## GetSessions - 39
will return `Vec<PeerSessionInfo>`
```
{}
```
empty json body

## DestroySession - 40
will return `Session closed`.
```
{"session_id" : "cc2410e4-b287-43c1-9620-450a9ed200a6"}
```
empty json body
