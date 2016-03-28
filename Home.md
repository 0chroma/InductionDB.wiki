Dump of ideas for the project:

- tools for data management
  - versioned schemas of objects that can be filled in with data from the document on-disk for backwards compatibility
  - alternatively "upgrade on read" when schema version differs
  - computed properties / tools for managing denormalized data
- some way to use directly from the outside via websockets
  - alternatively, make it easy to integrate into a server stack
    - Browsers have limited number of HTTP connections per server so this might be better
  - need to think through security implications
  - middleware for access control
    - query validation
    - read/write permissions
- API for tagging ops related to user action so you can implement undo functionality (transactions) 
- Should it be postgres style, or riak style?
  - could use ops as a mechanism for efficient sync if distributed between nodes
  - if riak style: how to query data globally? Maybe central elasticsearch index? Is that a robust solution?
  - if riak style: How would subscriptions work? Would it be too chattery if a node had to publish things to other subscribed nodes that are handling clients?
- Handle object replacement merge issue in a more systematic way
  - what can objects represent at a high level? Can we differentiate between these representations in the data type?