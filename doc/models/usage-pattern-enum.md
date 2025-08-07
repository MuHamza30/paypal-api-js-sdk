
# Usage Pattern Enum

Expected business/pricing model for the billing agreement.

## Enumeration

`UsagePatternEnum`

## Fields

| Name | Description |
|  --- | --- |
| `IMMEDIATE` | On-demand instant payments – non-recurring, pre-paid, variable amount, variable frequency. |
| `DEFERRED` | Pay after use, non-recurring post-paid, variable amount, irregular frequency. |
| `RECURRINGPREPAID` | Pay upfront fixed or variable amount on a fixed date before the goods/service is delivered. |
| `RECURRINGPOSTPAID` | Pay on a fixed date based on usage or consumption after the goods/service is delivered. |
| `THRESHOLDPREPAID` | Charge payer when the set amount is reached or monthly billing cycle, whichever comes first, before the goods/service is delivered. |
| `THRESHOLDPOSTPAID` | Charge payer when the set amount is reached or monthly billing cycle, whichever comes first, after the goods/service is delivered. |
| `SUBSCRIPTIONPREPAID` | Subscription plan where the "amount due" and the "billing frequency" are fixed, and there is no defined duration with the payment due before the good/service is delivered. |
| `SUBSCRIPTIONPOSTPAID` | Subscription plan where the "amount due" and the "billing frequency" are fixed, and there is no defined duration with the payment due after the goods/services are delivered. |
| `UNSCHEDULEDPREPAID` | Unscheduled card on file plan where the merchant can bill buyer upfront based on an agreed logic, but "amount due" and "frequency" can vary. Inclusive of automatic reload plans. |
| `UNSCHEDULEDPOSTPAID` | Unscheduled card on file plan where the merchant can bill buyer based on an agreed logic, but "amount due" and "frequency" can vary. Inclusive of automatic reload plans. |
| `INSTALLMENTPREPAID` | Merchant-managed installment plan when the "amount" to be paid and the "billing frequency" are fixed, but there is a defined number of payments with the payment due before the good/service is delivered. |
| `INSTALLMENTPOSTPAID` | Merchant-managed installment plan when the "amount" to be paid and the "billing frequency" are fixed, but there is a defined number of payments with the payment due after the goods/services are delivered. |

