
# CVV Code Enum

The card verification value code for for Visa, Discover, Mastercard, or American Express.

## Enumeration

`CVVCodeEnum`

## Fields

| Name | Description |
|  --- | --- |
| `CVVE` | For Visa, Mastercard, Discover, or American Express, error - unrecognized or unknown response. |
| `CVVI` | For Visa, Mastercard, Discover, or American Express, invalid or null. |
| `CVVM` | For Visa, Mastercard, Discover, or American Express, the CVV2/CSC matches. |
| `CVVN` | For Visa, Mastercard, Discover, or American Express, the CVV2/CSC does not match. |
| `CVVP` | For Visa, Mastercard, Discover, or American Express, it was not processed. |
| `CVVS` | For Visa, Mastercard, Discover, or American Express, the service is not supported. |
| `CVVU` | For Visa, Mastercard, Discover, or American Express, unknown - the issuer is not certified. |
| `CVVX` | For Visa, Mastercard, Discover, or American Express, no response. For Maestro, the service is not available. |
| `EnumAllOthers` | For Visa, Mastercard, Discover, or American Express, error. |
| `CVV0` | For Maestro, the CVV2 matched. |
| `CVV1` | For Maestro, the CVV2 did not match. |
| `CVV2` | For Maestro, the merchant has not implemented CVV2 code handling. |
| `CVV3` | For Maestro, the merchant has indicated that CVV2 is not present on card. |
| `CVV4` | For Maestro, the service is not available. |

