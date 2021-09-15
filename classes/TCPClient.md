[pocket-sockets](../README.md) / [Exports](../modules.md) / TCPClient

# Class: TCPClient

TCP client socket implementation.

## Hierarchy

- `AbstractClient`

  ↳ **`TCPClient`**

## Table of contents

### Constructors

- [constructor](TCPClient.md#constructor)

### Properties

- [clientOptions](TCPClient.md#clientoptions)
- [eventHandlers](TCPClient.md#eventhandlers)
- [isClosed](TCPClient.md#isclosed)
- [socket](TCPClient.md#socket)

### Methods

- [close](TCPClient.md#close)
- [connect](TCPClient.md#connect)
- [error](TCPClient.md#error)
- [getLocalAddress](TCPClient.md#getlocaladdress)
- [getLocalPort](TCPClient.md#getlocalport)
- [getRemoteAddress](TCPClient.md#getremoteaddress)
- [getRemotePort](TCPClient.md#getremoteport)
- [offClose](TCPClient.md#offclose)
- [offConnect](TCPClient.md#offconnect)
- [offData](TCPClient.md#offdata)
- [offError](TCPClient.md#offerror)
- [onClose](TCPClient.md#onclose)
- [onConnect](TCPClient.md#onconnect)
- [onData](TCPClient.md#ondata)
- [onError](TCPClient.md#onerror)
- [send](TCPClient.md#send)
- [sendString](TCPClient.md#sendstring)
- [socketClose](TCPClient.md#socketclose)
- [socketClosed](TCPClient.md#socketclosed)
- [socketConnect](TCPClient.md#socketconnect)
- [socketConnected](TCPClient.md#socketconnected)
- [socketData](TCPClient.md#socketdata)
- [socketError](TCPClient.md#socketerror)
- [socketHook](TCPClient.md#sockethook)
- [socketSend](TCPClient.md#socketsend)

## Constructors

### constructor

• **new TCPClient**(`clientOptions`, `socket?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `clientOptions` | `ClientOptions` |
| `socket?` | `Socket` |

#### Overrides

AbstractClient.constructor

#### Defined in

[TCPClient.ts:14](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/TCPClient.ts#L14)

## Properties

### clientOptions

• `Optional` **clientOptions**: `ClientOptions`

#### Inherited from

AbstractClient.clientOptions

#### Defined in

[AbstractClient.ts:10](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L10)

___

### eventHandlers

• **eventHandlers**: `Object`

#### Index signature

▪ [key: `string`]: [`Function`[], (`Buffer` \| `undefined`)[]]

#### Inherited from

AbstractClient.eventHandlers

#### Defined in

[AbstractClient.ts:11](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L11)

___

### isClosed

• **isClosed**: `boolean`

#### Inherited from

AbstractClient.isClosed

#### Defined in

[AbstractClient.ts:12](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L12)

___

### socket

• `Optional` **socket**: `Socket`

#### Defined in

[TCPClient.ts:12](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/TCPClient.ts#L12)

## Methods

### close

▸ **close**(): `void`

Close socket.

#### Returns

`void`

#### Inherited from

AbstractClient.close

#### Defined in

[AbstractClient.ts:58](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L58)

___

### connect

▸ **connect**(): `void`

Connect to server.

#### Returns

`void`

#### Inherited from

AbstractClient.connect

#### Defined in

[AbstractClient.ts:24](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L24)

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

[TCPClient.ts:133](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/TCPClient.ts#L133)

___

### getLocalAddress

▸ **getLocalAddress**(): `undefined` \| `string`

#### Returns

`undefined` \| `string`

local IP address

#### Overrides

AbstractClient.getLocalAddress

#### Defined in

[TCPClient.ts:26](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/TCPClient.ts#L26)

___

### getLocalPort

▸ **getLocalPort**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

local port

#### Overrides

AbstractClient.getLocalPort

#### Defined in

[TCPClient.ts:53](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/TCPClient.ts#L53)

___

### getRemoteAddress

▸ **getRemoteAddress**(): `undefined` \| `string`

#### Returns

`undefined` \| `string`

remote IP address

#### Overrides

AbstractClient.getRemoteAddress

#### Defined in

[TCPClient.ts:35](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/TCPClient.ts#L35)

___

### getRemotePort

▸ **getRemotePort**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

remote port

#### Overrides

AbstractClient.getRemotePort

#### Defined in

[TCPClient.ts:44](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/TCPClient.ts#L44)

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

AbstractClient.offClose

#### Defined in

[AbstractClient.ts:141](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L141)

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

AbstractClient.offConnect

#### Defined in

[AbstractClient.ts:121](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L121)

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

AbstractClient.offData

#### Defined in

[AbstractClient.ts:101](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L101)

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

AbstractClient.offError

#### Defined in

[AbstractClient.ts:82](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L82)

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

AbstractClient.onClose

#### Defined in

[AbstractClient.ts:131](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L131)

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

AbstractClient.onConnect

#### Defined in

[AbstractClient.ts:111](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L111)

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

AbstractClient.onData

#### Defined in

[AbstractClient.ts:91](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L91)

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

AbstractClient.onError

#### Defined in

[AbstractClient.ts:72](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L72)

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

AbstractClient.send

#### Defined in

[AbstractClient.ts:43](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L43)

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

AbstractClient.sendString

#### Defined in

[AbstractClient.ts:33](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L33)

___

### socketClose

▸ `Protected` **socketClose**(): `void`

Defines the steps to be performed during close.

#### Returns

`void`

#### Overrides

AbstractClient.socketClose

#### Defined in

[TCPClient.ts:127](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/TCPClient.ts#L127)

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

AbstractClient.socketClosed

#### Defined in

[AbstractClient.ts:199](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L199)

___

### socketConnect

▸ `Protected` **socketConnect**(): `void`

Specifies how the socket gets initialized and created, then establishes a connection.

#### Returns

`void`

#### Overrides

AbstractClient.socketConnect

#### Defined in

[TCPClient.ts:62](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/TCPClient.ts#L62)

___

### socketConnected

▸ `Protected` **socketConnected**(): `void`

Base connect event procedure responsible for triggering the connect event.

#### Returns

`void`

#### Inherited from

AbstractClient.socketConnected

#### Defined in

[AbstractClient.ts:222](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L222)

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

AbstractClient.socketData

#### Defined in

[AbstractClient.ts:210](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L210)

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

AbstractClient.socketError

#### Defined in

[AbstractClient.ts:232](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/AbstractClient.ts#L232)

___

### socketHook

▸ `Protected` **socketHook**(): `void`

Specifies hooks to be called as part of the connect procedure.

#### Returns

`void`

#### Overrides

AbstractClient.socketHook

#### Defined in

[TCPClient.ts:104](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/TCPClient.ts#L104)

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

AbstractClient.socketSend

#### Defined in

[TCPClient.ts:118](https://github.com/bashlund/pocket-sockets/blob/675b10f/src/TCPClient.ts#L118)
