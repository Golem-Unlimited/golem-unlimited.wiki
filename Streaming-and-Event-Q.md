
### Create Queue

```
POST /sessions/{sessionId}/queues
```

```
201 Created
Location: /sessions/{sessionId}/queues/{queueId}
content-type: application/json

{queueId : u64}
```

### Reading event from Queue

```
GET /sessions/{sessionId}/queues/{queueId}?ack=..&timeout=..&ws=..
```

### on Exec, Start 

 on_events: Map<EventType, (Option<String>, QueueId)>

EventType {
   Stdout,
   Stderr,
   ProcessExit,
}

```rust
struct Event<Data> {
   tag : Option<String>,
   event_type : EventType,
   data : Data
}
```


  




