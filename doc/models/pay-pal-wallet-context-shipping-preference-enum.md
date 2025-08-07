
# Pay Pal Wallet Context Shipping Preference Enum

The location from which the shipping address is derived.

## Enumeration

`PayPalWalletContextShippingPreferenceEnum`

## Fields

| Name | Description |
|  --- | --- |
| `GETFROMFILE` | Get the customer-provided shipping address on the PayPal site. |
| `NOSHIPPING` | Removes the shipping address information from the API response and the Paypal site. However, the shipping.phone_number and shipping.email_address fields will still be returned to allow for digital goods delivery. |
| `SETPROVIDEDADDRESS` | Get the merchant-provided address. The customer cannot change this address on the PayPal site. If merchant does not pass an address, customer can choose the address on PayPal pages. |

