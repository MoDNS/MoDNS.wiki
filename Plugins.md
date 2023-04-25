## Plugins

Plugins handle the DNS process by implementing atleast one of the following modules: - Listeners: control how
incomining packets are parsed into a DNS Requeset - Interceptors: respond to or drops a DNS request before it is
resolved - Resolvers: control how outbound DNS requests are handled - Validators: can drop a response - Inspectors:
sees the DNS response These plugins will form the foundation of the DNS server and allow administrators to develop
their own plugins for their DNS server.


## Modules



## Creating Plugins

### Listener

### Interceptor

### Resolver

### Validator

### Inspector
