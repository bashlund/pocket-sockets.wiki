# Class: WSClient

WebSocket client implementation.

## Hierarchy

- `Client`

  ↳ **`WSClient`**

## Constructors

### constructor

• **new WSClient**(`clientOptions`, `socket?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `clientOptions` | `ClientOptions` |
| `socket?` | `WebSocket` |

#### Overrides

Client.constructor

#### Defined in

[WSClient.ts:41](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/WSClient.ts#L41)

## Properties

### clientOptions

• `Optional` **clientOptions**: `ClientOptions`

#### Inherited from

Client.clientOptions

#### Defined in

[Client.ts:10](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L10)

___

### eventHandlers

• **eventHandlers**: `Object`

#### Index signature

▪ [key: `string`]: [`Function`[], (`Buffer` \| `undefined`)[]]

#### Inherited from

Client.eventHandlers

#### Defined in

[Client.ts:11](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L11)

___

### isClosed

• **isClosed**: `boolean`

#### Inherited from

Client.isClosed

#### Defined in

[Client.ts:12](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L12)

___

### socket

• `Optional` **socket**: `WebSocket`

#### Defined in

[WSClient.ts:39](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/WSClient.ts#L39)

## Methods

### close

▸ **close**(): `void`

Close socket.

#### Returns

`void`

#### Inherited from

Client.close

#### Defined in

[Client.ts:58](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L58)

___

### connect

▸ **connect**(): `void`

Connect to server.

#### Returns

`void`

#### Inherited from

Client.connect

#### Defined in

[Client.ts:24](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L24)

___

### error

▸ `Private` **error**(`error`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `error` | `ErrorEvent` |

#### Returns

`void`

#### Defined in

[WSClient.ts:140](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/WSClient.ts#L140)

___

### getLocalAddress

▸ **getLocalAddress**(): `undefined` \| `string`

#### Returns

`undefined` \| `string`

#### Inherited from

Client.getLocalAddress

#### Defined in

[Client.ts:145](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L145)

___

### getLocalPort

▸ **getLocalPort**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Inherited from

Client.getLocalPort

#### Defined in

[Client.ts:160](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L160)

___

### getRemoteAddress

▸ **getRemoteAddress**(): `undefined` \| `string`

#### Returns

`undefined` \| `string`

#### Inherited from

Client.getRemoteAddress

#### Defined in

[Client.ts:150](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L150)

___

### getRemotePort

▸ **getRemotePort**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Inherited from

Client.getRemotePort

#### Defined in

[Client.ts:155](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L155)

___

### offClose

▸ **offClose**(`fn`): `void`

Unhook handler for close event.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fn` | `Function` | remove close callback. |

#### Returns

`void`

#### Inherited from

Client.offClose

#### Defined in

[Client.ts:141](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L141)

___

### offConnect

▸ **offConnect**(`fn`): `void`

Unhook handler for connection event.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fn` | `Function` | remove connect callback. |

#### Returns

`void`

#### Inherited from

Client.offConnect

#### Defined in

[Client.ts:121](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L121)

___

### offData

▸ **offData**(`fn`): `void`

Unhook handler for incoming data.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fn` | `Function` | remove data callback. |

#### Returns

`void`

#### Inherited from

Client.offData

#### Defined in

[Client.ts:101](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L101)

___

### offError

▸ **offError**(`fn`): `void`

Unhook handler for socket errors.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fn` | `Function` | remove existing error callback |

#### Returns

`void`

#### Inherited from

Client.offError

#### Defined in

[Client.ts:82](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L82)

___

### onClose

▸ **onClose**(`fn`): `void`

User hook for close event.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fn` | `Function` | on close callback. |

#### Returns

`void`

#### Inherited from

Client.onClose

#### Defined in

[Client.ts:131](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L131)

___

### onConnect

▸ **onConnect**(`fn`): `void`

User hook for connection event.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fn` | `Function` | on connect callback. |

#### Returns

`void`

#### Inherited from

Client.onConnect

#### Defined in

[Client.ts:111](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L111)

___

### onData

▸ **onData**(`fn`): `void`

User hook for incoming data.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fn` | `Function` | on data callback. Function is passed a Buffer object. |

#### Returns

`void`

#### Inherited from

Client.onData

#### Defined in

[Client.ts:91](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L91)

___

### onError

▸ **onError**(`fn`): `void`

User hook for socket errors.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fn` | `Function` | on error callback. Function is passed a Buffer object with the error message |

#### Returns

`void`

#### Inherited from

Client.onError

#### Defined in

[Client.ts:72](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L72)

___

### send

▸ **send**(`data`): `void`

Send buffer on socket.

**`throws`** An error will be thrown when buffer data type is incompatible.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `Buffer` | to be sent |

#### Returns

`void`

#### Inherited from

Client.send

#### Defined in

[Client.ts:43](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L43)

___

### sendString

▸ **sendString**(`data`): `void`

Send string on socket.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `string` |

#### Returns

`void`

#### Inherited from

Client.sendString

#### Defined in

[Client.ts:33](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L33)

___

### socketClose

▸ `Protected` **socketClose**(): `void`

Defines the steps to be performed during close.

#### Returns

`void`

#### Overrides

Client.socketClose

#### Defined in

[WSClient.ts:134](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/WSClient.ts#L134)

___

### socketClosed

▸ `Protected` **socketClosed**(`hadError`): `void`

Base close event procedure responsible for triggering the close event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `hadError` | `boolean` |

#### Returns

`void`

#### Inherited from

Client.socketClosed

#### Defined in

[Client.ts:199](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L199)

___

### socketConnect

▸ `Protected` **socketConnect**(): `void`

Specifies how the socket gets initialized and created, then establishes a connection.

#### Returns

`void`

#### Overrides

Client.socketConnect

#### Defined in

[WSClient.ts:53](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/WSClient.ts#L53)

___

### socketConnected

▸ `Protected` **socketConnected**(): `void`

Base connect event procedure responsible for triggering the connect event.

#### Returns

`void`

#### Inherited from

Client.socketConnected

#### Defined in

[Client.ts:222](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L222)

___

### socketData

▸ `Protected` **socketData**(`data`): `void`

Base data event procedure responsible for triggering the data event.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `Buffer` | data buffer. |

#### Returns

`void`

#### Inherited from

Client.socketData

#### Defined in

[Client.ts:210](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L210)

___

### socketError

▸ `Protected` **socketError**(`message`): `void`

Base error event procedure responsible for triggering the error event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `Buffer` |

#### Returns

`void`

#### Inherited from

Client.socketError

#### Defined in

[Client.ts:232](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/Client.ts#L232)

___

### socketHook

▸ `Protected` **socketHook**(): `void`

Specifies hooks to be called as part of the connect procedure.

#### Returns

`void`

#### Overrides

Client.socketHook

#### Defined in

[WSClient.ts:101](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/WSClient.ts#L101)

___

### socketSend

▸ `Protected` **socketSend**(`buffer`): `void`

Defines how data gets written to the socket.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `buffer` | `Buffer` | data to be sent |

#### Returns

`void`

#### Overrides

Client.socketSend

#### Defined in

[WSClient.ts:125](https://github.com/bashlund/pocket-sockets/blob/037fd3e/src/WSClient.ts#L125)
