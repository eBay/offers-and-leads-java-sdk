# ChangeLog

## 0.4.1 (12/18/2026)

### Changed

- Updated the GraphQL schema to the latest definitions.

### Dependencies

- Bumped `com.fasterxml.jackson.core:jackson-databind` from 2.22.4 to 2.23.1 to fix CVE-2026-142546 (SNYK-JAVA-COMFASTERXMLJACKSONCORE-24426171), an inefficient algorithmic complexity vulnerability in `AsPropertyTypeDeserializer` that lets deeply nested polymorphic JSON exhaust CPU and heap, and two deserialization of untrusted data vulnerabilities (CWE-502). This also bumps transitive `com.fasterxml.jackson.core:jackson-core` from 2.22.4 to 2.23.1 to fix an inefficient algorithmic complexity vulnerability.
- Bumped transitive `io.opentelemetry:opentelemetry-api` from 1.63.0 to 1.67.0 (via Kiota) to fix a regular expression denial of service (ReDoS) vulnerability.
- Bumped transitive `com.google.guava:guava` from 33.7.2-jre to 33.8.0-jre for Error Prone and NullAway to fix an inefficient algorithmic complexity vulnerability.

## 0.4.0 (12/16/2026)

### Breaking changes

- GraphQL custom scalars now have concrete types in the generated Apollo models instead of `Any` (`Object` in Java). `Percentage` is `Int`, `Long` is `Long`, and every other custom scalar, including `Decimal` and `DateTime`, is `String`. For example, `Amount.value` and `AmountInput.value` are now `String`: pass decimal amounts as strings such as `"25.00"`.

## 0.3.0 (11/26/2026)

### Added

- The Negotiation API, moved here from the Communication SDK.

- The following clients were added:
  - `NegotiationClient`
- The following members were added to `OffersAndLeadsClient`:
  - `negotiation`

- Local mock servers: a base URL may use plain `http` when its host is a loopback host (`127.0.0.1`, `::1` or `localhost`) that you also pass in `allowedHosts`, for example `List.of("127.0.0.1")`. Every other host still requires `https`. `OffersAndLeadsConfiguration.LOOPBACK_HOSTS` lists the loopback hosts.

### Changed

- Updated the GraphQL schema to the latest definitions.
- `OffersAndLeadsConfiguration.isTrustedUrl` and the auth provider and GraphQL clients apply the same rule.
- Hosts are compared lowercased and without IPv6 brackets, so `[::1]` and `::1` match.
- A rejected base URL now says whether the scheme or the host is not trusted.

## 0.2.3 (10/28/2026)

### Dependencies

- Bumped `com.fasterxml.jackson.core:jackson-databind` from 2.22.3 to 2.22.4 to fix CVE-2026-110879 (GHSA-m8xf-2cr7-77ph), a critical `PolymorphicTypeValidator` bypass via generic type arguments that allows arbitrary class instantiation.

## 0.2.2 (10/15/2026)

### Dependencies

- DCCOMICS-21031: Bumped transitive `com.google.guava:guava` from 33.4.0-jre to 33.7.2-jre for Error Prone and NullAway to fix CVE-2026-102554 (SNYK-JAVA-COMGOOGLEGUAVA-20825054), an allocation of resources without limits vulnerability during deserialization.

## 0.2.1 (09/25/2026)

### Dependencies

- Bumped `com.fasterxml.jackson.core:jackson-databind` from 2.22.2 to 2.22.3.


## 0.2.0 (09/14/2026)

### Breaking changes

#### Renamed clients and members

| Previous | Current |
| --- | --- |
| `LeadsClient` | `ClassifiedLeadsClient` |
| `OffersAndLeadsClient.leads` | `OffersAndLeadsClient.classifiedLeads` |

#### Changed signatures

The renamed classified-leads client retains both operations with updated parameters:

| Operation | Previous parameters | Current parameters |
| --- | --- | --- |
| `getAllClassifiedLeadsAsync` | `(String startTime, String endTime, String status, String includeMessages, String accessToken, RequestOptions requestOptions)` | `(String endTime, String includeMessages, String startTime, String status, String acceptEncoding, String accessToken, RequestOptions requestOptions)` |
| `getClassifiedLeadsByItemIdAsync` | `(String itemId, String startTime, String endTime, String status, String includeMessages, String accessToken, RequestOptions requestOptions)` | `(String itemId, String endTime, String includeMessages, String startTime, String status, String acceptEncoding, String accessToken, RequestOptions requestOptions)` |