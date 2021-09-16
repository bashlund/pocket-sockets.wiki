# Module: types

## Type aliases

### ClientOptions

Ƭ **ClientOptions**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `bufferData?` | `boolean` | Set to true (default) to buffer incoming data until an onData is hooked, then the buffered data will be fed to that onData handler. This can be useful when needing to pass the socket to some other part of the code. The passing code does a socket.offData(...) and incoming data gets buffered until the new owner does socket.onData(...). |
| `ca?` | `string` \| `string`[] \| `Buffer` \| `Buffer`[] | Optionally override the trusted CAs, useful for trusting server self signed certificates. |
| `cert?` | `string` \| `string`[] \| `Buffer` \| `Buffer`[] | The client certificate needed if the server requires it. Cert chains in PEM format. Required if server is requiring it. |
| `host?` | `string` | RFC6066 states that this should not be an IP address but a name when using TLS. Default is "localhost". |
| `key?` | `string` \| `Buffer` \| `Buffer`[] | Client private key in PEM format. Required if cert is set. |
| `port` | `number` | TCP port number to connect to. |
| `rejectUnauthorized?` | `boolean` | If true (defualt) the client will reject any server certificate which is not approved by the trusted or the supplied list of CAs in the ca property. |
| `secure?` | `boolean` | Set to true to connect over TLS. |

#### Defined in

[types.ts:1](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/types.ts#L1)

___

### ServerOptions

Ƭ **ServerOptions**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `bufferData?` | `boolean` | Set to true (default) to buffer incoming data until an onData is hooked, then the buffered data will be fed to that onData handler. This can be useful when needing to pass the socket to some other part of the code. The passing code does a socket.offData(...) and incoming data gets buffered until the new owner does socket.onData(...). This parameter applies to the client sockets accepted on new connections. |
| `ca?` | `string` \| `string`[] \| `Buffer` \| `Buffer`[] | Optionally override the trusted CAs, useful for trusting client self signed certificates. |
| `cert?` | `string` \| `string`[] \| `Buffer` \| `Buffer`[] | The server certificate. Cert chains in PEM format, one per server private key provided. Required if wanting to use TLS. |
| `host?` | `string` | Host to bind to. RFC6066 states that this should not be an IP address but a name when using TLS. |
| `ipv6Only?` | `boolean` | Set to true to only listen to IPv6 addresses. |
| `key?` | `string` \| `Buffer` \| `Buffer`[] | Server private keys in PEM format. Required if cert is set. |
| `port` | `number` | TCP port number to listen to. Required. |
| `rejectUnauthorized?` | `boolean` | If true (defualt) the server will reject any client certificate which is not approved by the trusted or the supplied list of CAs in the ca property. This option only has effect if requestCert is set to true. |
| `requestCert?` | `boolean` | - |

#### Defined in

[types.ts:53](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/types.ts#L53)
