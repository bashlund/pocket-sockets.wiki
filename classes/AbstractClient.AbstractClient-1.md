# Class: AbstractClient

[AbstractClient](../modules/AbstractClient.md).AbstractClient

Class for wrapping a socket (TCP, Websocket or Virtual) under a common interface.

Socket specific functions need to be overridden/implemented in dervived classes.

## Hierarchy

- **`AbstractClient`**

  ↳ [`TCPClient`](TCPClient.TCPClient-1.md)

  ↳ [`WSClient`](WSClient.WSClient-1.md)

## Constructors

### constructor

• **new AbstractClient**(`clientOptions`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `clientOptions` | [`ClientOptions`](../modules/types.md#clientoptions) |

#### Defined in

[AbstractClient.ts:14](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L14)

## Properties

### clientOptions

• `Optional` **clientOptions**: [`ClientOptions`](../modules/types.md#clientoptions)

#### Defined in

[AbstractClient.ts:10](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L10)

___

### eventHandlers

• **eventHandlers**: `Object`

#### Index signature

▪ [key: `string`]: [`Function`[], (`Buffer` \| `undefined`)[]]

#### Defined in

[AbstractClient.ts:11](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L11)

___

### isClosed

• **isClosed**: `boolean`

#### Defined in

[AbstractClient.ts:12](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L12)

## Methods

### close

▸ **close**(): `void`

Close socket.

#### Returns

`void`

#### Defined in

[AbstractClient.ts:58](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L58)

___

### connect

▸ **connect**(): `void`

Connect to server.

#### Returns

`void`

#### Defined in

[AbstractClient.ts:24](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L24)

___

### getLocalAddress

▸ **getLocalAddress**(): `undefined` \| `string`

#### Returns

`undefined` \| `string`

#### Defined in

[AbstractClient.ts:145](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L145)

___

### getLocalPort

▸ **getLocalPort**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Defined in

[AbstractClient.ts:160](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L160)

___

### getRemoteAddress

▸ **getRemoteAddress**(): `undefined` \| `string`

#### Returns

`undefined` \| `string`

#### Defined in

[AbstractClient.ts:150](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L150)

___

### getRemotePort

▸ **getRemotePort**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Defined in

[AbstractClient.ts:155](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L155)

___

### off

▸ `Private` **off**(`event`, `fn`): `void`

Base off event procedure responsible for removing a callback from the list of event handlers.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` | event name. |
| `fn` | `Function` | callback. |

#### Returns

`void`

#### Defined in

[AbstractClient.ts:243](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L243)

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

#### Defined in

[AbstractClient.ts:82](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L82)

___

### on

▸ `Private` **on**(`event`, `fn`): `void`

Base on event procedure responsible for adding a callback to the list of event handlers.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` | event name. |
| `fn` | `Function` | callback. |

#### Returns

`void`

#### Defined in

[AbstractClient.ts:258](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L258)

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

#### Defined in

[AbstractClient.ts:33](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L33)

___

### socketClose

▸ `Protected` **socketClose**(): `void`

Socket-specific close procedure.

#### Returns

`void`

#### Defined in

[AbstractClient.ts:192](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L192)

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

#### Defined in

[AbstractClient.ts:199](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L199)

___

### socketConnect

▸ `Protected` **socketConnect**(): `void`

Create the socket object and initiate a connection.
This only done for initiating client sockets.
A server listener socket client is already connected and must be passed in the constructor.

#### Returns

`void`

#### Defined in

[AbstractClient.ts:170](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L170)

___

### socketConnected

▸ `Protected` **socketConnected**(): `void`

Base connect event procedure responsible for triggering the connect event.

#### Returns

`void`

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

#### Defined in

[AbstractClient.ts:232](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L232)

___

### socketHook

▸ `Protected` **socketHook**(): `void`

Hook events on the socket.

#### Returns

`void`

#### Defined in

[AbstractClient.ts:177](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L177)

___

### socketSend

▸ `Protected` **socketSend**(`buffer`): `void`

Send the given buffer on socket.
Socket specific implementation.

#### Parameters

| Name | Type |
| :------ | :------ |
| `buffer` | `Buffer` |

#### Returns

`void`

#### Defined in

[AbstractClient.ts:185](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L185)

___

### triggerEvent

▸ `Private` **triggerEvent**(`event`, `data?`, `doBuffer?`): `void`

Trigger event calls the appropriate handler based on the event name.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `event` | `string` | `undefined` | event name. |
| `data?` | `any` | `undefined` | - |
| `doBuffer` | `boolean` | `false` | - |

#### Returns

`void`

#### Defined in

[AbstractClient.ts:280](https://github.com/bashlund/pocket-sockets/blob/a9721cb/src/AbstractClient.ts#L280)
