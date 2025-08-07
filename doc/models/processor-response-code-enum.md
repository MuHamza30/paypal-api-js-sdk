
# Processor Response Code Enum

Processor response code for the non-PayPal payment processor errors.

## Enumeration

`ProcessorResponseCodeEnum`

## Fields

| Name | Description |
|  --- | --- |
| `Response0000` | APPROVED. |
| `Response00N7` | CVV2_FAILURE_POSSIBLE_RETRY_WITH_CVV. |
| `Response0100` | REFERRAL. |
| `Response0390` | ACCOUNT_NOT_FOUND. |
| `Response0500` | DO_NOT_HONOR. |
| `Response0580` | UNAUTHORIZED_TRANSACTION. |
| `Response0800` | BAD_RESPONSE_REVERSAL_REQUIRED. |
| `Response0880` | CRYPTOGRAPHIC_FAILURE. |
| `Response0890` | UNACCEPTABLE_PIN. |
| `Response0960` | SYSTEM_MALFUNCTION. |
| `Response0R00` | CANCELLED_PAYMENT. |
| `Response1000` | PARTIAL_AUTHORIZATION. |
| `Response10BR` | ISSUER_REJECTED. |
| `Response1300` | INVALID_DATA_FORMAT. |
| `Response1310` | INVALID_AMOUNT. |
| `Response1312` | INVALID_TRANSACTION_CARD_ISSUER_ACQUIRER. |
| `Response1317` | INVALID_CAPTURE_DATE. |
| `Response1320` | INVALID_CURRENCY_CODE. |
| `Response1330` | INVALID_ACCOUNT. |
| `Response1335` | INVALID_ACCOUNT_RECURRING. |
| `Response1340` | INVALID_TERMINAL. |
| `Response1350` | INVALID_MERCHANT. |
| `Response1352` | RESTRICTED_OR_INACTIVE_ACCOUNT. |
| `Response1360` | BAD_PROCESSING_CODE. |
| `Response1370` | INVALID_MCC. |
| `Response1380` | INVALID_EXPIRATION. |
| `Response1382` | INVALID_CARD_VERIFICATION_VALUE. |
| `Response1384` | INVALID_LIFE_CYCLE_OF_TRANSACTION. |
| `Response1390` | INVALID_ORDER. |
| `Response1393` | TRANSACTION_CANNOT_BE_COMPLETED. |
| `Response5100` | GENERIC_DECLINE. |
| `Response5110` | CVV2_FAILURE. |
| `Response5120` | INSUFFICIENT_FUNDS. |
| `Response5130` | INVALID_PIN. |
| `Response5135` | DECLINED_PIN_TRY_EXCEEDED. |
| `Response5140` | CARD_CLOSED. |
| `Response5150` | PICKUP_CARD_SPECIAL_CONDITIONS. Try using another card. Do not retry the same card. |
| `Response5160` | UNAUTHORIZED_USER. |
| `Response5170` | AVS_FAILURE. |
| `Response5180` | INVALID_OR_RESTRICTED_CARD. Try using another card. Do not retry the same card. |
| `Response5190` | SOFT_AVS. |
| `Response5200` | DUPLICATE_TRANSACTION. |
| `Response5210` | INVALID_TRANSACTION. |
| `Response5400` | EXPIRED_CARD. |
| `Response5500` | INCORRECT_PIN_REENTER. |
| `Response5650` | DECLINED_SCA_REQUIRED. |
| `Response5700` | TRANSACTION_NOT_PERMITTED. Outside of scope of accepted business. |
| `Response5710` | TX_ATTEMPTS_EXCEED_LIMIT. |
| `Response5800` | REVERSAL_REJECTED. |
| `Response5900` | INVALID_ISSUE. |
| `Response5910` | ISSUER_NOT_AVAILABLE_NOT_RETRIABLE. |
| `Response5920` | ISSUER_NOT_AVAILABLE_RETRIABLE. |
| `Response5930` | CARD_NOT_ACTIVATED. |
| `Response5950` | DECLINED_DUE_TO_UPDATED_ACCOUNT. External decline as an updated card has been issued. |
| `Response6300` | ACCOUNT_NOT_ON_FILE. |
| `Response7600` | APPROVED_NON_CAPTURE. |
| `Response7700` | ERROR_3DS. |
| `Response7710` | AUTHENTICATION_FAILED. |
| `Response7800` | BIN_ERROR. |
| `Response7900` | PIN_ERROR. |
| `Response8000` | PROCESSOR_SYSTEM_ERROR. |
| `Response8010` | HOST_KEY_ERROR. |
| `Response8020` | CONFIGURATION_ERROR. |
| `Response8030` | UNSUPPORTED_OPERATION. |
| `Response8100` | FATAL_COMMUNICATION_ERROR. |
| `Response8110` | RETRIABLE_COMMUNICATION_ERROR. |
| `Response8220` | SYSTEM_UNAVAILABLE. |
| `Response9100` | DECLINED_PLEASE_RETRY. Retry. |
| `Response9500` | SUSPECTED_FRAUD. Try using another card. Do not retry the same card. |
| `Response9510` | SECURITY_VIOLATION. |
| `Response9520` | LOST_OR_STOLEN. Try using another card. Do not retry the same card. |
| `Response9530` | HOLD_CALL_CENTER. The merchant must call the number on the back of the card. POS scenario. |
| `Response9540` | REFUSED_CARD. |
| `Response9600` | UNRECOGNIZED_RESPONSE_CODE. |
| `ResponsePCNR` | CONTINGENCIES_NOT_RESOLVED. |
| `ResponsePCVV` | CVV_FAILURE. |
| `ResponsePP06` | ACCOUNT_CLOSED. A previously open account is now closed |
| `ResponsePPRN` | REATTEMPT_NOT_PERMITTED. |
| `ResponsePPAD` | BILLING_ADDRESS. |
| `ResponsePPAB` | ACCOUNT_BLOCKED_BY_ISSUER. |
| `ResponsePPAE` | AMEX_DISABLED. |
| `ResponsePPAG` | ADULT_GAMING_UNSUPPORTED. |
| `ResponsePPAI` | AMOUNT_INCOMPATIBLE. |
| `ResponsePPAR` | AUTH_RESULT. |
| `ResponsePPAU` | MCC_CODE. |
| `ResponsePPAV` | ARC_AVS. |
| `ResponsePPAX` | AMOUNT_EXCEEDED. |
| `ResponsePPBG` | BAD_GAMING. |
| `ResponsePPC2` | ARC_CVV. |
| `ResponsePPCE` | CE_REGISTRATION_INCOMPLETE. |
| `ResponsePPCO` | COUNTRY. |
| `ResponsePPCR` | CREDIT_ERROR. |
| `ResponsePPCT` | CARD_TYPE_UNSUPPORTED. |
| `ResponsePPCU` | CURRENCY_USED_INVALID. |
| `ResponsePPD3` | SECURE_ERROR_3DS. |
| `ResponsePPDC` | DCC_UNSUPPORTED. |
| `ResponsePPDI` | DINERS_REJECT. |
| `ResponsePPDV` | AUTH_MESSAGE. |
| `ResponsePPDT` | DECLINE_THRESHOLD_BREACH. |
| `ResponsePPEF` | EXPIRED_FUNDING_INSTRUMENT. |
| `ResponsePPEL` | EXCEEDS_FREQUENCY_LIMIT. |
| `ResponsePPER` | INTERNAL_SYSTEM_ERROR. |
| `ResponsePPEX` | EXPIRY_DATE. |
| `ResponsePPFE` | FUNDING_SOURCE_ALREADY_EXISTS. |
| `ResponsePPFI` | INVALID_FUNDING_INSTRUMENT. |
| `ResponsePPFR` | RESTRICTED_FUNDING_INSTRUMENT. |
| `ResponsePPFV` | FIELD_VALIDATION_FAILED. |
| `ResponsePPGR` | GAMING_REFUND_ERROR. |
| `ResponsePPH1` | H1_ERROR. |
| `ResponsePPIF` | IDEMPOTENCY_FAILURE. |
| `ResponsePPII` | INVALID_INPUT_FAILURE. |
| `ResponsePPIM` | ID_MISMATCH. |
| `ResponsePPIT` | INVALID_TRACE_ID. |
| `ResponsePPLR` | LATE_REVERSAL. |
| `ResponsePPLS` | LARGE_STATUS_CODE. |
| `ResponsePPMB` | MISSING_BUSINESS_RULE_OR_DATA. |
| `ResponsePPMC` | BLOCKED_Mastercard. |
| `ResponsePPMD` | DEPRECATED The PPMD value has been deprecated. |
| `ResponsePPNC` | NOT_SUPPORTED_NRC. |
| `ResponsePPNL` | EXCEEDS_NETWORK_FREQUENCY_LIMIT. |
| `ResponsePPNM` | NO_MID_FOUND. |
| `ResponsePPNT` | NETWORK_ERROR. |
| `ResponsePPPH` | NO_PHONE_FOR_DCC_TRANSACTION. |
| `ResponsePPPI` | INVALID_PRODUCT. |
| `ResponsePPPM` | INVALID_PAYMENT_METHOD. |
| `ResponsePPQC` | QUASI_CASH_UNSUPPORTED. |
| `ResponsePPRE` | UNSUPPORT_REFUND_ON_PENDING_BC. |
| `ResponsePPRF` | INVALID_PARENT_TRANSACTION_STATUS. |
| `ResponsePPRR` | MERCHANT_NOT_REGISTERED. |
| `ResponsePPS0` | BANKAUTH_ROW_MISMATCH. |
| `ResponsePPS1` | BANKAUTH_ROW_SETTLED. |
| `ResponsePPS2` | BANKAUTH_ROW_VOIDED. |
| `ResponsePPS3` | BANKAUTH_EXPIRED. |
| `ResponsePPS4` | CURRENCY_MISMATCH. |
| `ResponsePPS5` | CREDITCARD_MISMATCH. |
| `ResponsePPS6` | AMOUNT_MISMATCH. |
| `ResponsePPSC` | ARC_SCORE. |
| `ResponsePPSD` | STATUS_DESCRIPTION. |
| `ResponsePPSE` | AMEX_DENIED. |
| `ResponsePPTE` | VERIFICATION_TOKEN_EXPIRED. |
| `ResponsePPTF` | INVALID_TRACE_REFERENCE. |
| `ResponsePPTI` | INVALID_TRANSACTION_ID. |
| `ResponsePPTR` | VERIFICATION_TOKEN_REVOKED. |
| `ResponsePPTT` | TRANSACTION_TYPE_UNSUPPORTED. |
| `ResponsePPTV` | INVALID_VERIFICATION_TOKEN. |
| `ResponsePPUA` | USER_NOT_AUTHORIZED. |
| `ResponsePPUC` | CURRENCY_CODE_UNSUPPORTED. |
| `ResponsePPUE` | UNSUPPORT_ENTITY. |
| `ResponsePPUI` | UNSUPPORT_INSTALLMENT. |
| `ResponsePPUP` | UNSUPPORT_POS_FLAG. |
| `ResponsePPUR` | UNSUPPORTED_REVERSAL. |
| `ResponsePPVC` | VALIDATE_CURRENCY. |
| `ResponsePPVE` | VALIDATION_ERROR. |
| `ResponsePPVT` | VIRTUAL_TERMINAL_UNSUPPORTED. |

