# WS_RP_SM_TransportSecurity_002

## Objective

Verify that the Wallet uses a TLS configuration complying with [BCP195] when connecting to a Verifier endpoint.

## References

- [CIR 2024/2982 amended] Article 5(1)
- [CIR 2024/2982 amended] Annex II OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.4.1 OIDFVP-HAIP-REDIRECTS-01
- [ETSI TS 119 472-2] section 6.6
- [HAIP] section 5.1
- [OpenID4VP] section 14.6
- [RFC9101] section 8
- [BCP195]

## Profile applicability

None

## EUDI-wallet relevancy

EUDI_generic | EUDI_required

## Technology

Presentation using OpenID4VP
Presentation via Redirects

## Preconditions

1. Wallet is set to `default_configuration_1`.
2. Wallet and Verifier are engaged, and a presentation using OpenID4VP has been initiated.
3. Verifier sent a valid, trusted Authorization Request whose `request_uri` points to an endpoint whose TLS configuration complies with [BCP195].
4. Wallet established a TLS connection to the `request_uri` endpoint.

## Test Scenario

1. Verify the TLS version, cipher suite and extensions negotiated on the connection established by the Wallet.

## Expected results

1. The negotiated TLS version, cipher suite and extensions comply with [BCP195].
