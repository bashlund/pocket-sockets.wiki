# Class: AbstractServer

[AbstractServer](../modules/AbstractServer.md).AbstractServer

Boilerplate for creating and wrapping a server socket listener (TCP or Websocket) under a common interface.

Socket specific functions need to be overridden/implemented.

## Hierarchy

- **`AbstractServer`**

  ↳ [`TCPServer`](TCPServer.TCPServer-1.md)

  ↳ [`WSServer`](WSServer.WSServer-1.md)

## Constructors

### constructor

• **new AbstractServer**(`serverOptions`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `serverOptions` | [`ServerOptions`](../modules/types.md#serveroptions) |

#### Defined in

[AbstractServer.ts:17](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L17)

## Properties

### clients

• **clients**: [`AbstractClient`](AbstractClient.AbstractClient-1.md)[]

#### Defined in

[AbstractServer.ts:15](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L15)

___

### eventHandlers

• **eventHandlers**: `Object`

#### Index signature

▪ [key: `string`]: `Function`[]

#### Defined in

[AbstractServer.ts:13](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L13)

___

### isClosed

• **isClosed**: `boolean`

#### Defined in

[AbstractServer.ts:14](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L14)

___

### serverOptions

• **serverOptions**: [`ServerOptions`](../modules/types.md#serveroptions)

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

#### Defined in

[AbstractServer.ts:119](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L119)

___

### close

▸ **close**(): `void`

Close listener and all accepted socket clients.

#### Returns

`void`

#### Defined in

[AbstractServer.ts:35](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L35)

___

### listen

▸ **listen**(): `void`

Listens for connections and yields connected client sockets.

#### Returns

`void`

#### Defined in

[AbstractServer.ts:28](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L28)

___

### on

▸ `Private` **on**(`event`, `fn`): `void`

Internal event implementation.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `string` |
| `fn` | `Function` |

#### Returns

`void`

#### Defined in

[AbstractServer.ts:143](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L143)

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

#### Defined in

[AbstractServer.ts:62](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L62)

___

### removeClient

▸ `Private` **removeClient**(`client`): `void`

Performs all operations involved in removing an existing client registration.

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`AbstractClient`](AbstractClient.AbstractClient-1.md) |

#### Returns

`void`

#### Defined in

[AbstractServer.ts:130](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L130)

___

### serverClose

▸ `Protected` **serverClose**(): `void`

Close the server.
Override as necessary.

#### Returns

`void`

#### Defined in

[AbstractServer.ts:93](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L93)

___

### serverClosed

▸ `Protected` **serverClosed**(): `void`

Internal close event implementation.

#### Returns

`void`

#### Defined in

[AbstractServer.ts:109](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L109)

___

### serverCreate

▸ `Protected` **serverCreate**(): `void`

Create the server socket.

#### Returns

`void`

#### Defined in

[AbstractServer.ts:78](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L78)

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

#### Defined in

[AbstractServer.ts:102](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L102)

___

### serverListen

▸ `Protected` **serverListen**(): `void`

Initiate the server listener.

#### Returns

`void`

#### Defined in

[AbstractServer.ts:85](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L85)

___

### triggerEvent

▸ `Private` **triggerEvent**(`event`, `data?`): `void`

Internal event trigger implementation.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `string` |
| `data?` | `any` |

#### Returns

`void`

#### Defined in

[AbstractServer.ts:155](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractServer.ts#L155)
