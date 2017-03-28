com.zltd.decoder
# Interface DecoderManager.IDecoderStatusListener

***

Enclosing class:`DecoderManager`

public static interface DecoderManager.IDecoderStatusListener

Listener interface for handling a decode result from the Decoder API,application should register the listener to monitor the decoder result from decode server
## Method Summary
| Modifier and Type  | Class and Description |
| ------------------------------ | ---------------------------------------- |
| void  | `onDecoderResultChanage` (java.lang.String data, java.lang.String time) Decoder result data callback |
| void  | `onDecoderStatusChanage` (int state) Decoder status change callback |

## Uses of DecoderManager.IDecoderStatusListener in com.zltd.decoder

## Method Summary
| Modifier and Type  | Class and Description |
| ------------------------------ | ---------------------------------------- |
| void  | `DecoderManager.addDecoderStatusListener(DecoderManager.IDecoderStatusListener listener) ` Register decoder listener to listen decode result|
| void  | `DecoderManager.removeDecoderStatusListener(DecoderManager.IDecoderStatusListener listener)`Unregister decoder listener, not listen decode result |
