# Explanation of Key Value Pairs

The following key-value pairs are present in the `obj` object:

## useAlternateMessage
- **Description**: Determines whether to use an alternate message.
- **Type**: Boolean
- **Possible Values**: `true` or `false`
- **Functionality**: 
  >When set to `true`, the application displays an alternate message, providing a different message to the users.

  >When set to `false`, the default message is displayed, offering a standard message to the users.

## displayOfflineMessageInAllLanguages
- **Description**: Controls the display of offline messages in multiple languages.
- **Type**: Boolean
- **Possible Values**: `true` or `false`
- **Functionality**:
  >When set to `true`, the application will display offline messages in multiple languages.

  >When set to `false`, the application will display offline messages only in the default language.

## Display QR code on Offline pages
- **Description**: Converts url into a QR code image and diplays on offline page
- **Configurations**:
    > showQRCode=true/false
    - Determines whether to display a QR code. 

- **Implementation**:
    - This implemetation uses url source that is populated in env. ??
    - url \is converted to a qrcode usig function 
    - the qrcode is base64 encvoded and provided to for function 
    - this gets displayed as QR code on offline template.
    - Implemented for xx


```
 dataHolder.takeOffline = dataHolder.tenantDataFetchFailed || !json || json && (json.statusCode !== 0 || json.kioskForcedOffline || !json.posOk ||
                            (SUPPRESS_OFFLINE_IF_PRINTER_DOWN ? !SUPPRESS_OFFLINE_IF_PRINTER_DOWN : !json.printerOk)); // override printer status
```

