
# AVS Code Enum

The address verification code for Visa, Discover, Mastercard, or American Express transactions.

## Enumeration

`AVSCodeEnum`

## Fields

| Name | Description |
|  --- | --- |
| `AVSA` | For Visa, Mastercard, or Discover transactions, the address matches but the zip code does not match. For American Express transactions, the card holder address is correct. |
| `AVSB` | For Visa, Mastercard, or Discover transactions, the address matches. International A. |
| `AVSC` | For Visa, Mastercard, or Discover transactions, no values match. International N. |
| `AVSD` | For Visa, Mastercard, or Discover transactions, the address and postal code match. International X. |
| `AVSE` | For Visa, Mastercard, or Discover transactions, not allowed for Internet or phone transactions. For American Express card holder, the name is incorrect but the address and postal code match. |
| `AVSF` | For Visa, Mastercard, or Discover transactions, the address and postal code match. UK-specific X. For American Express card holder, the name is incorrect but the address matches. |
| `AVSG` | For Visa, Mastercard, or Discover transactions, global is unavailable. Nothing matches. |
| `AVSI` | For Visa, Mastercard, or Discover transactions, international is unavailable. Not applicable. |
| `AVSM` | For Visa, Mastercard, or Discover transactions, the address and postal code match. For American Express card holder, the name, address, and postal code match. |
| `AVSN` | For Visa, Mastercard, or Discover transactions, nothing matches. For American Express card holder, the address and postal code are both incorrect. |
| `AVSP` | For Visa, Mastercard, or Discover transactions, postal international Z. Postal code only. |
| `AVSR` | For Visa, Mastercard, or Discover transactions, re-try the request. For American Express, the system is unavailable. |
| `AVSS` | For Visa, Mastercard, Discover, or American Express, the service is not supported. |
| `AVSU` | For Visa, Mastercard, or Discover transactions, the service is unavailable. For American Express, information is not available. For Maestro, the address is not checked or the acquirer had no response. The service is not available. |
| `AVSW` | For Visa, Mastercard, or Discover transactions, whole ZIP code. For American Express, the card holder name, address, and postal code are all incorrect. |
| `AVSX` | For Visa, Mastercard, or Discover transactions, exact match of the address and the nine-digit ZIP code. For American Express, the card holder name, address, and postal code are all incorrect. |
| `AVSY` | For Visa, Mastercard, or Discover transactions, the address and five-digit ZIP code match. For American Express, the card holder address and postal code are both correct. |
| `AVSZ` | For Visa, Mastercard, or Discover transactions, the five-digit ZIP code matches but no address. For American Express, only the card holder postal code is correct. |
| `AVSNull` | For Maestro, no AVS response was obtained. |
| `AVS0` | For Maestro, all address information matches. |
| `AVS1` | For Maestro, none of the address information matches. |
| `AVS2` | For Maestro, part of the address information matches. |
| `AVS3` | For Maestro, the merchant did not provide AVS information. It was not processed. |
| `AVS4` | For Maestro, the address was not checked or the acquirer had no response. The service is not available. |

