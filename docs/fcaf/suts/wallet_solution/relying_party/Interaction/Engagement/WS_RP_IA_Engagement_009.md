# WS_RP_IA_Engagement_009

## Objective

Verify that, in a cross-device presentation flow, the Wallet is invoked by scanning with a camera application other than the Wallet a QR code encoding a presentation link that uses an https URL bound to the Wallet's domain, if supported by the Wallet.

## References

- [CIR 2024/2982 amended] Article 5(1)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-02
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-02
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-SUPPORT-03
- [HAIP] section 5.1
- [OpenID4VP] section 9

## Profile applicability

Wallet supports cross-device presentation flows via redirects.
Wallet supports invocation through a claimed `https` URL (Universal Link or App Link).

## EUDI-wallet relevancy

EUDI_generic | EUDI_optional

## Technology

Presentation via Redirects

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. The End-user is engaging with a Verifier using a User-agent on a device other than the device of the Wallet.
3. The Verifier's Authorization Request contains a `request_uri` referencing a valid signed Request Object from a trusted Verifier, requesting a presentation of `default_credential_A`.

## Test Scenario

1. Verifier presents to the User-agent a QR code encoding a presentation link that uses an https URL on the domain associated with the Wallet.
    NOTE: The EUDI Wallet should not support this redirects-based mechanism for cross-device presentation flows; implementing it for cross-device use should not by itself trigger non-compliance.
2. End-user scans the QR code using a camera application other than the Wallet, on the device of the Wallet, and triggers the resulting link to be followed.

## Expected results

1. User-agent displays the QR code.
2. The Wallet is invoked successfully, and no browser page is presented in place of the Wallet.
