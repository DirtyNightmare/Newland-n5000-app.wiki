com.zltd.decoder
# Class DecoderManager
java.lang.Object 
com.zltd.decoder.DecoderManager 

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