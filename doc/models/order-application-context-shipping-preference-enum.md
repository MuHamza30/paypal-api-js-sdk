
# Order Application Context Shipping Preference Enum

DEPRECATED. DEPRECATED. The shipping preference: Displays the shipping address to the customer. Enables the customer to choose an address on the PayPal site. Restricts the customer from changing the address during the payment-approval process. .  The fields in `application_context` are now available in the `experience_context` object under the `payment_source` which supports them (eg. `payment_source.paypal.experience_context.shipping_preference`). Please specify this field in the `experience_context` object instead of the `application_context` object.

## Enumeration

`OrderApplicationContextShippingPreferenceEnum`

## Fields

| Name | Description |
|  --- | --- |
| `GETFROMFILE` | Use the customer-provided shipping address on the PayPal site. |
| `NOSHIPPING` | Redact the shipping address from the PayPal site. Recommended for digital goods. |
| `SETPROVIDEDADDRESS` | Use the merchant-provided address. The customer cannot change this address on the PayPal site. |

