# MCP

## Transports


Transport | Execution environment | Deployment | Users | Input | Auth
-- | -- | -- | -- | -- | --
stdio | Local | Cursor manages | Single user | Shell command | Manual
SSE | Local/Remote | Deploy as server | Multiple users | URL to an SSE endpoint | OAuth
Streamable HTTP | Local/Remote | Deploy as server | Multiple users | URL to an HTTP endpoint | OAuth



* MCP uses JSON-RPC to encode messages. JSON-RPC messages MUST be UTF-8 encoded.
The protocol currently defines two standard transport mechanisms for client-server communication:
  - [stdio](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports#stdio), communication over standard in and standard out
  - [Streamable HTTP](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports#streamable-http)

### stdio

In the stdio transport:
* The client launches the MCP server as a subprocess.
* The server reads JSON-RPC messages from its standard input (stdin) and sends messages to its standard output (stdout).
* Messages are individual JSON-RPC requests, notifications, or responses.
* Messages are delimited by newlines, and MUST NOT contain embedded newlines.
* The server MAY write UTF-8 strings to its standard error (stderr) for logging purposes. Clients MAY capture, forward, or ignore this logging.
* The server MUST NOT write anything to its stdout that is not a valid MCP message.
* The client MUST NOT write anything to the server’s stdin that is not a valid MCP message.

<img width="316" height="324" alt="image" src="https://github.com/user-attachments/assets/50fe22bd-2be5-42a2-a08f-830a1b2a9e5d" />

```
client->server: launch subprocess
loop message exchange
client->server: write to stdin
server-->client: write to stdout
server-->client: optional logs on stderr
end
client->server: close stdin, terminate subprocess
```

### HTTP with SSE

* http sse

<img width="243" height="324" alt="image" src="https://github.com/user-attachments/assets/7d92cbce-6afa-42a3-93c2-e09cd0c041d2" />


```
client->server: open sse connection
server-->client: endpoint event
loop message exchange
  client->server: http post message
  server-->client: sse message events
end
client->server: close sse connection
```