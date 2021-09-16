# Class: WSServer

WebSocket server implementation.

## Hierarchy

- `AbstractServer`

  ↳ **`WSServer`**

## Constructors

### constructor

• **new WSServer**(`serverOptions`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `serverOptions` | `ServerOptions` |

#### Overrides

AbstractServer.constructor

#### Defined in

[WSServer.ts:16](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/WSServer.ts#L16)

## Properties

### clients

• **clients**: `AbstractClient`[]

#### Inherited from

AbstractServer.clients

#### Defined in

[AbstractServer.ts:15](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L15)

___

### eventHandlers

• **eventHandlers**: `Object`

#### Index signature

▪ [key: `string`]: `Function`[]

#### Inherited from

AbstractServer.eventHandlers

#### Defined in

[AbstractServer.ts:13](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L13)

___

### isClosed

• **isClosed**: `boolean`

#### Inherited from

AbstractServer.isClosed

#### Defined in

[AbstractServer.ts:14](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L14)

___

### server

• `Optional` **server**: `Server` \| `Server`

#### Defined in

[WSServer.ts:13](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/WSServer.ts#L13)

___

### serverOptions

• **serverOptions**: `ServerOptions`

#### Inherited from

AbstractServer.serverOptions

#### Defined in

[AbstractServer.ts:12](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L12)

___

### wsServer

• `Optional` **wsServer**: `Server`

#### Defined in

[WSServer.ts:14](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/WSServer.ts#L14)

## Methods

### addClient

▸ `Protected` **addClient**(`client`): `void`

Performs all operations involved in registering a new client connection.

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | `AbstractClient` |

#### Returns

`void`

#### Inherited from

AbstractServer.addClient

#### Defined in

[AbstractServer.ts:119](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L119)

___

### clientConnected

▸ `Protected` **clientConnected**(`socket`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `socket` | `WebSocket` |

#### Returns

`void`

#### Defined in

[WSServer.ts:83](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/WSServer.ts#L83)

___

### close

▸ **close**(): `void`

Close listener and all accepted socket clients.

#### Returns

`void`

#### Inherited from

AbstractServer.close

#### Defined in

[AbstractServer.ts:35](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L35)

___

### error

▸ `Private` **error**(`error`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `error` | `Error` |

#### Returns

`void`

#### Defined in

[WSServer.ts:88](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/WSServer.ts#L88)

___

### listen

▸ **listen**(): `void`

Listens for connections and yields connected client sockets.

#### Returns

`void`

#### Inherited from

AbstractServer.listen

#### Defined in

[AbstractServer.ts:28](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L28)

___

### onClose

▸ **onClose**(`fn`): `void`

Event handler triggered when server has closed together with all its client sockets.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fn` | `Function` | callback |

#### Returns

`void`

#### Inherited from

AbstractServer.onClose

#### Defined in

[AbstractServer.ts:71](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L71)

___

### onConnection

▸ **onConnection**(`fn`): `void`

Event handler triggered when client has connected.

A Client object is passed as argument to fn() of the instance type this.SocketClass.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fn` | `Function` | callback |

#### Returns

`void`

#### Inherited from

AbstractServer.onConnection

#### Defined in

[AbstractServer.ts:51](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L51)

___

### onError

▸ **onError**(`fn`): `void`

Event handler triggered when a server error occurs.

An error object is passed as argument to fn().

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fn` | `Function` | callback |

#### Returns

`void`

#### Inherited from

AbstractServer.onError

#### Defined in

[AbstractServer.ts:62](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L62)

___

### serverClose

▸ `Protected` **serverClose**(): `void`

Overrides server close procedure.

#### Returns

`void`

#### Overrides

AbstractServer.serverClose

#### Defined in

[WSServer.ts:74](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/WSServer.ts#L74)

___

### serverClosed

▸ `Protected` **serverClosed**(): `void`

Internal close event implementation.

#### Returns

`void`

#### Inherited from

AbstractServer.serverClosed

#### Defined in

[AbstractServer.ts:109](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L109)

___

### serverCreate

▸ `Protected` **serverCreate**(): `void`

Specifies how the server gets initialized, then creates the server with the specified options.

#### Returns

`void`

#### Overrides

AbstractServer.serverCreate

#### Defined in

[WSServer.ts:24](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/WSServer.ts#L24)

___

### serverError

▸ `Protected` **serverError**(`err`): `void`

Internal error event implementation.

#### Parameters

| Name | Type |
| :------ | :------ |
| `err` | `any` |

#### Returns

`void`

#### Inherited from

AbstractServer.serverError

#### Defined in

[AbstractServer.ts:102](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L102)

___

### serverListen

▸ `Protected` **serverListen**(): `void`

Starts a previously created server listening for connections.
Assumes the server is instantiated during object creation.

#### Returns

`void`

#### Overrides

AbstractServer.serverListen

#### Defined in

[WSServer.ts:51](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/WSServer.ts#L51)
