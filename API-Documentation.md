com.zltd.decoder
# Class DecoderManager
java.lang.Object 
com.zltd.decoder.DecoderManager 

***

public class DecoderManager
extends java.lang.Object
Provide Decoder API to application

## Nested Class Summary
| Modifier and Type  | Class and Description |
| ------------- | ------------- |
| static interface   | `DecoderManager.IDecoderStatusListener ` Decoder timeout alert string information to application |

## Field Summary
| Modifier and Type  | Class and Description |
| ------------- | ------------- |
| static java.lang.String   | `DECODER_TIMEOUT` Decoder timeout alert string information to application |

## Method Summary
| Modifier and Type  | Class and Description |
| ------------------------------ | ---------------------------------------- |
| void  | `addDecoderStatusListener(DecoderManager.IDecoderStatusListener listener)` Register decoder listener to listen decode result |
| int| `connectDecoderSRV()` Connect to decoder server,ready for scanning. |
| int| `continuousShoot() ` Execute continuous shoot scanning. |
| int| `disconnectDecoderSRV()  ` disconnect from decoder server,quit from scanning |
| void| `dispatchScanKeyEvent  ` (KeyEvent keyEvent) Dispatch keyEvent to scanner service for scanning|
| void| `enableLight` (int type, boolean enable) Enable/disable light for scanning|
| int| `getDataTransferType() ` Get scanning result data transfer type|
| static `DecoderManager`| `getInstance()  ` Gets an instance of the scanner manager|
| int| `getScanEfficientMode()  ` Get scan efficient mode of scanner settings|
| byte[]| `getScanImageBytes()   ` get scan image bytes for debugging|
| int| `getScanMode()    ` Get scan mode of scanner settings|
| boolean| `getScannerEnable()    ` Get scanner enabled/disabled, not implement now|
| int| `getScanSceneMode()    ` Get scan scene mode of scanner settings|
| boolean| `isContinuousShootState()` If decode server in continuous shoot state|
| boolean| `isInKeyShoot() ` if in key shooting state|
| boolean| `isKeyShootEnabled()  ` key shoot enabled|
| int| `keyShoot ` (boolean on) Execute key shoot scanning|
| int| `quitWithReason` (int on) Execute quit scanning|
| void| `removeDecoderStatusListener`(`DecoderManager.IDecoderStatusListener` listener) Unregister decoder listener, not listen decode result|
| void| `setDataTransferType`(int transferType) Set scanning result data transfer type|
| void| `setFlashMode`(int mode) Set flash light mode of scanning settings|
| void| `setScanEfficientMode`(int mode) Set scan efficient mode of scanner settings|
| void| `setScanMode`(int mode) Set scan mode of scanner settings|
| void| `setScannerEnable`(boolean enable) Enable/disable scanner, not implement now|
| void| `setScanSceneMode`(int mode) Set scan scene mode of scanner settings|
| int| `singleShoot()`Execute single shoot scanning|
| int| `stopContinuousShoot()`Execute stop continuous shoot scanning.|
| void| `stopDecode()`stop decoding in decode server|
| int| `stopShootImmediately() `Execute stop shoot scanning|
***
| Methods inherited from class java.lang.Object | 
| ------------- | 
| equals, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait |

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
