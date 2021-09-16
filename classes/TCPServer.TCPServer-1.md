# Class: TCPServer

[TCPServer](../modules/TCPServer.md).TCPServer

TCP server implementation.

## Hierarchy

- [`AbstractServer`](AbstractServer.AbstractServer-1.md)

  ↳ **`TCPServer`**

## Constructors

### constructor

• **new TCPServer**(`serverOptions`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `serverOptions` | [`ServerOptions`](../modules/types.md#serveroptions) |

#### Overrides

[AbstractServer](AbstractServer.AbstractServer-1.md).[constructor](AbstractServer.AbstractServer-1.md#constructor)

#### Defined in

[TCPServer.ts:15](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPServer.ts#L15)

## Properties

### clients

• **clients**: [`AbstractClient`](AbstractClient.AbstractClient-1.md)[]

#### Inherited from

[AbstractServer](AbstractServer.AbstractServer-1.md).[clients](AbstractServer.AbstractServer-1.md#clients)

#### Defined in

[AbstractServer.ts:15](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L15)

___

### eventHandlers

• **eventHandlers**: `Object`

#### Index signature

▪ [key: `string`]: `Function`[]

#### Inherited from

[AbstractServer](AbstractServer.AbstractServer-1.md).[eventHandlers](AbstractServer.AbstractServer-1.md#eventhandlers)

#### Defined in

[AbstractServer.ts:13](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L13)

___

### isClosed

• **isClosed**: `boolean`

#### Inherited from

[AbstractServer](AbstractServer.AbstractServer-1.md).[isClosed](AbstractServer.AbstractServer-1.md#isclosed)

#### Defined in

[AbstractServer.ts:14](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L14)

___

### server

• `Optional` **server**: `Server`

#### Defined in

[TCPServer.ts:13](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPServer.ts#L13)

___

### serverOptions

• **serverOptions**: [`ServerOptions`](../modules/types.md#serveroptions)

#### Inherited from

[AbstractServer](AbstractServer.AbstractServer-1.md).[serverOptions](AbstractServer.AbstractServer-1.md#serveroptions)

#### Defined in

[AbstractServer.ts:12](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L12)

## Methods

### addClient

▸ `Protected` **addClient**(`client`): `void`

Performs all operations involved in registering a new client connection.

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`AbstractClient`](AbstractClient.AbstractClient-1.md) |

#### Returns

`void`

#### Inherited from

[AbstractServer](AbstractServer.AbstractServer-1.md).[addClient](AbstractServer.AbstractServer-1.md#addclient)

#### Defined in

[AbstractServer.ts:119](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L119)

___

### clientConnected

▸ `Protected` **clientConnected**(`socket`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `socket` | `Socket` |

#### Returns

`void`

#### Defined in

[TCPServer.ts:68](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPServer.ts#L68)

___

### close

▸ **close**(): `void`

Close listener and all accepted socket clients.

#### Returns

`void`

#### Inherited from

[AbstractServer](AbstractServer.AbstractServer-1.md).[close](AbstractServer.AbstractServer-1.md#close)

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

[TCPServer.ts:73](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPServer.ts#L73)

___

### listen

▸ **listen**(): `void`

Listens for connections and yields connected client sockets.

#### Returns

`void`

#### Inherited from

[AbstractServer](AbstractServer.AbstractServer-1.md).[listen](AbstractServer.AbstractServer-1.md#listen)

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

[AbstractServer](AbstractServer.AbstractServer-1.md).[onClose](AbstractServer.AbstractServer-1.md#onclose)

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

[AbstractServer](AbstractServer.AbstractServer-1.md).[onConnection](AbstractServer.AbstractServer-1.md#onconnection)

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

[AbstractServer](AbstractServer.AbstractServer-1.md).[onError](AbstractServer.AbstractServer-1.md#onerror)

#### Defined in

[AbstractServer.ts:62](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L62)

___

### serverClose

▸ `Protected` **serverClose**(): `void`

Close the server.
Override as necessary.

#### Returns

`void`

#### Overrides

[AbstractServer](AbstractServer.AbstractServer-1.md).[serverClose](AbstractServer.AbstractServer-1.md#serverclose)

#### Defined in

[TCPServer.ts:62](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPServer.ts#L62)

___

### serverClosed

▸ `Protected` **serverClosed**(): `void`

Internal close event implementation.

#### Returns

`void`

#### Inherited from

[AbstractServer](AbstractServer.AbstractServer-1.md).[serverClosed](AbstractServer.AbstractServer-1.md#serverclosed)

#### Defined in

[AbstractServer.ts:109](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L109)

___

### serverCreate

▸ `Protected` **serverCreate**(): `void`

Specifies how the server gets initialized, then creates the server with the specified options.

#### Returns

`void`

#### Overrides

[AbstractServer](AbstractServer.AbstractServer-1.md).[serverCreate](AbstractServer.AbstractServer-1.md#servercreate)

#### Defined in

[TCPServer.ts:23](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPServer.ts#L23)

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

[AbstractServer](AbstractServer.AbstractServer-1.md).[serverError](AbstractServer.AbstractServer-1.md#servererror)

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

[AbstractServer](AbstractServer.AbstractServer-1.md).[serverListen](AbstractServer.AbstractServer-1.md#serverlisten)

#### Defined in

[TCPServer.ts:53](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPServer.ts#L53)
