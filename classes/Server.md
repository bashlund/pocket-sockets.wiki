# Class: Server

Boilerplate for creating and wrapping a server socket listener (TCP or Websocket) under a common interface.

Socket specific functions need to be overridden/implemented.

## Constructors

### constructor

• **new Server**(`serverOptions`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `serverOptions` | `ServerOptions` |

#### Defined in

[Server.ts:17](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L17)

## Properties

### clients

• **clients**: `Client`[]

#### Defined in

[Server.ts:15](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L15)

___

### eventHandlers

• **eventHandlers**: `Object`

#### Index signature

▪ [key: `string`]: `Function`[]

#### Defined in

[Server.ts:13](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L13)

___

### isClosed

• **isClosed**: `boolean`

#### Defined in

[Server.ts:14](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L14)

___

### serverOptions

• **serverOptions**: `ServerOptions`

#### Defined in

[Server.ts:12](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L12)

## Methods

### addClient

▸ `Protected` **addClient**(`client`): `void`

Performs all operations involved in registering a new client connection.

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | `Client` |

#### Returns

`void`

#### Defined in

[Server.ts:119](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L119)

___

### close

▸ **close**(): `void`

Close listener and all accepted socket clients.

#### Returns

`void`

#### Defined in

[Server.ts:35](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L35)

___

### listen

▸ **listen**(): `void`

Listens for connections and yields connected client sockets.

#### Returns

`void`

#### Defined in

[Server.ts:28](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L28)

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

[Server.ts:143](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L143)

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

[Server.ts:71](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L71)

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

[Server.ts:51](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L51)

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

[Server.ts:62](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L62)

___

### removeClient

▸ `Private` **removeClient**(`client`): `void`

Performs all operations involved in removing an existing client registration.

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | `Client` |

#### Returns

`void`

#### Defined in

[Server.ts:130](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L130)

___

### serverClose

▸ `Protected` **serverClose**(): `void`

Close the server.
Override as necessary.

#### Returns

`void`

#### Defined in

[Server.ts:93](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L93)

___

### serverClosed

▸ `Protected` **serverClosed**(): `void`

Internal close event implementation.

#### Returns

`void`

#### Defined in

[Server.ts:109](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L109)

___

### serverCreate

▸ `Protected` **serverCreate**(): `void`

Create the server socket.

#### Returns

`void`

#### Defined in

[Server.ts:78](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L78)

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

[Server.ts:102](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L102)

___

### serverListen

▸ `Protected` **serverListen**(): `void`

Initiate the server listener.

#### Returns

`void`

#### Defined in

[Server.ts:85](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L85)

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

[Server.ts:155](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Server.ts#L155)
