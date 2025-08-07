
# ECI Flag Enum

Electronic Commerce Indicator (ECI). The ECI value is part of the 2 data elements that indicate the transaction was processed electronically. This should be passed on the authorization transaction to the Gateway/Processor.

## Enumeration

`ECIFlagEnum`

## Fields

| Name | Description |
|  --- | --- |
| `MASTERCARDNON3DSECURETRANSACTION` | Mastercard non-3-D Secure transaction. |
| `MASTERCARDATTEMPTEDAUTHENTICATIONTRANSACTION` | Mastercard attempted authentication transaction. |
| `MASTERCARDFULLYAUTHENTICATEDTRANSACTION` | Mastercard fully authenticated transaction. |
| `FULLYAUTHENTICATEDTRANSACTION` | VISA, AMEX, JCB, DINERS CLUB fully authenticated transaction. |
| `ATTEMPTEDAUTHENTICATIONTRANSACTION` | VISA, AMEX, JCB, DINERS CLUB attempted authentication transaction. |
| `NON3DSECURETRANSACTION` | VISA, AMEX, JCB, DINERS CLUB non-3-D Secure transaction. |

