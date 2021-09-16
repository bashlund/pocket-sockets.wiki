# Class: TCPClient

[TCPClient](../modules/TCPClient.md).TCPClient

TCP client socket implementation.

## Hierarchy

- [`AbstractClient`](AbstractClient.AbstractClient-1.md)

  ↳ **`TCPClient`**

## Constructors

### constructor

• **new TCPClient**(`clientOptions`, `socket?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `clientOptions` | [`ClientOptions`](../modules/types.md#clientoptions) |
| `socket?` | `Socket` |

#### Overrides

[AbstractClient](AbstractClient.AbstractClient-1.md).[constructor](AbstractClient.AbstractClient-1.md#constructor)

#### Defined in

[TCPClient.ts:14](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPClient.ts#L14)

## Properties

### clientOptions

• `Optional` **clientOptions**: [`ClientOptions`](../modules/types.md#clientoptions)

#### Inherited from

[AbstractClient](AbstractClient.AbstractClient-1.md).[clientOptions](AbstractClient.AbstractClient-1.md#clientoptions)

#### Defined in

[AbstractClient.ts:10](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L10)

___

### eventHandlers

• **eventHandlers**: `Object`

#### Index signature

▪ [key: `string`]: [`Function`[], (`Buffer` \| `undefined`)[]]

#### Inherited from

[AbstractClient](AbstractClient.AbstractClient-1.md).[eventHandlers](AbstractClient.AbstractClient-1.md#eventhandlers)

#### Defined in

[AbstractClient.ts:11](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L11)

___

### isClosed

• **isClosed**: `boolean`

#### Inherited from

[AbstractClient](AbstractClient.AbstractClient-1.md).[isClosed](AbstractClient.AbstractClient-1.md#isclosed)

#### Defined in

[AbstractClient.ts:12](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L12)

___

### socket

• `Optional` **socket**: `Socket`

#### Defined in

[TCPClient.ts:12](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPClient.ts#L12)

## Methods

### close

▸ **close**(): `void`

Close socket.

#### Returns

`void`

#### Inherited from

[AbstractClient](AbstractClient.AbstractClient-1.md).[close](AbstractClient.AbstractClient-1.md#close)

#### Defined in

[AbstractClient.ts:58](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L58)

___

### connect

▸ **connect**(): `void`

Connect to server.

#### Returns

`void`

#### Inherited from

[AbstractClient](AbstractClient.AbstractClient-1.md).[connect](AbstractClient.AbstractClient-1.md#connect)

#### Defined in

[AbstractClient.ts:24](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L24)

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

[TCPClient.ts:133](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPClient.ts#L133)

___

### getLocalAddress

▸ **getLocalAddress**(): `undefined` \| `string`

#### Returns

`undefined` \| `string`

local IP address

#### Overrides

[AbstractClient](AbstractClient.AbstractClient-1.md).[getLocalAddress](AbstractClient.AbstractClient-1.md#getlocaladdress)

#### Defined in

[TCPClient.ts:26](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPClient.ts#L26)

___

### getLocalPort

▸ **getLocalPort**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

local port

#### Overrides

[AbstractClient](AbstractClient.AbstractClient-1.md).[getLocalPort](AbstractClient.AbstractClient-1.md#getlocalport)

#### Defined in

[TCPClient.ts:53](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPClient.ts#L53)

___

### getRemoteAddress

▸ **getRemoteAddress**(): `undefined` \| `string`

#### Returns

`undefined` \| `string`

remote IP address

#### Overrides

[AbstractClient](AbstractClient.AbstractClient-1.md).[getRemoteAddress](AbstractClient.AbstractClient-1.md#getremoteaddress)

#### Defined in

[TCPClient.ts:35](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPClient.ts#L35)

___

### getRemotePort

▸ **getRemotePort**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

remote port

#### Overrides

[AbstractClient](AbstractClient.AbstractClient-1.md).[getRemotePort](AbstractClient.AbstractClient-1.md#getremoteport)

#### Defined in

[TCPClient.ts:44](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPClient.ts#L44)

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

[AbstractClient](AbstractClient.AbstractClient-1.md).[offClose](AbstractClient.AbstractClient-1.md#offclose)

#### Defined in

[AbstractClient.ts:141](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L141)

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

[AbstractClient](AbstractClient.AbstractClient-1.md).[offConnect](AbstractClient.AbstractClient-1.md#offconnect)

#### Defined in

[AbstractClient.ts:121](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L121)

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

[AbstractClient](AbstractClient.AbstractClient-1.md).[offData](AbstractClient.AbstractClient-1.md#offdata)

#### Defined in

[AbstractClient.ts:101](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L101)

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

[AbstractClient](AbstractClient.AbstractClient-1.md).[offError](AbstractClient.AbstractClient-1.md#offerror)

#### Defined in

[AbstractClient.ts:82](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L82)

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

[AbstractClient](AbstractClient.AbstractClient-1.md).[onClose](AbstractClient.AbstractClient-1.md#onclose)

#### Defined in

[AbstractClient.ts:131](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L131)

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

[AbstractClient](AbstractClient.AbstractClient-1.md).[onConnect](AbstractClient.AbstractClient-1.md#onconnect)

#### Defined in

[AbstractClient.ts:111](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L111)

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

[AbstractClient](AbstractClient.AbstractClient-1.md).[onData](AbstractClient.AbstractClient-1.md#ondata)

#### Defined in

[AbstractClient.ts:91](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L91)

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

[AbstractClient](AbstractClient.AbstractClient-1.md).[onError](AbstractClient.AbstractClient-1.md#onerror)

#### Defined in

[AbstractClient.ts:72](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L72)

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

[AbstractClient](AbstractClient.AbstractClient-1.md).[send](AbstractClient.AbstractClient-1.md#send)

#### Defined in

[AbstractClient.ts:43](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L43)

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

[AbstractClient](AbstractClient.AbstractClient-1.md).[sendString](AbstractClient.AbstractClient-1.md#sendstring)

#### Defined in

[AbstractClient.ts:33](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L33)

___

### socketClose

▸ `Protected` **socketClose**(): `void`

Defines the steps to be performed during close.

#### Returns

`void`

#### Overrides

[AbstractClient](AbstractClient.AbstractClient-1.md).[socketClose](AbstractClient.AbstractClient-1.md#socketclose)

#### Defined in

[TCPClient.ts:127](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPClient.ts#L127)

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

[AbstractClient](AbstractClient.AbstractClient-1.md).[socketClosed](AbstractClient.AbstractClient-1.md#socketclosed)

#### Defined in

[AbstractClient.ts:199](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L199)

___

### socketConnect

▸ `Protected` **socketConnect**(): `void`

Specifies how the socket gets initialized and created, then establishes a connection.

#### Returns

`void`

#### Overrides

[AbstractClient](AbstractClient.AbstractClient-1.md).[socketConnect](AbstractClient.AbstractClient-1.md#socketconnect)

#### Defined in

[TCPClient.ts:62](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPClient.ts#L62)

___

### socketConnected

▸ `Protected` **socketConnected**(): `void`

Base connect event procedure responsible for triggering the connect event.

#### Returns

`void`

#### Inherited from

[AbstractClient](AbstractClient.AbstractClient-1.md).[socketConnected](AbstractClient.AbstractClient-1.md#socketconnected)

#### Defined in

[AbstractClient.ts:222](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L222)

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

[AbstractClient](AbstractClient.AbstractClient-1.md).[socketData](AbstractClient.AbstractClient-1.md#socketdata)

#### Defined in

[AbstractClient.ts:210](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L210)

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

[AbstractClient](AbstractClient.AbstractClient-1.md).[socketError](AbstractClient.AbstractClient-1.md#socketerror)

#### Defined in

[AbstractClient.ts:232](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L232)

___

### socketHook

▸ `Protected` **socketHook**(): `void`

Specifies hooks to be called as part of the connect procedure.

#### Returns

`void`

#### Overrides

[AbstractClient](AbstractClient.AbstractClient-1.md).[socketHook](AbstractClient.AbstractClient-1.md#sockethook)

#### Defined in

[TCPClient.ts:104](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPClient.ts#L104)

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

[AbstractClient](AbstractClient.AbstractClient-1.md).[socketSend](AbstractClient.AbstractClient-1.md#socketsend)

#### Defined in

[TCPClient.ts:118](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/TCPClient.ts#L118)
