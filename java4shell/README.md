# Java4Shell community SecLang rules

Source: ikow/java4shell-poc, detection/modsecurity.conf, commit `310f62c7fa30b7bd6dd47e229bd3b555b3a8e1bd` (MIT, see LICENSE). These are independent community heuristics. The standalone file contains four of the six upstream rules. The two literal crash signatures are described below and omitted from the file because their match strings themselves encode reproducer inputs.

| Rule ID | Actual behavior in an enforcing engine |
| --- | --- |
| 2026114901 | In phase 1, checks the Authorization header for the Basic scheme and a standard-Base64 token ending in one padding character. Its regex selects lengths inconsistent with single-padding syntax. Logs and denies with 403. It checks one specific malformed shape and does not decode credentials. |
| 2026114902 | A phase-1 substring search across request header values for one fixed upstream test signature. Logs and denies with 403. A match identifies a literal string, regardless of which header or backend receives it. |
| 2026114903 | Same inspection point and action as 902, using a longer fixed signature labeled for JDK 17. The shorter signature is a suffix of the longer one, so 902 can deny first. |
| 2026114904 | In phase 2, searches the request body for a run of at least 64 standard-Base64 characters followed by one equals sign and then a non-equals character or end of body. Logs and denies with 403. The expression can match valid padded data. Body availability depends on the connector and body-processing configuration. |
| 2026114905 | In phase 1, a Basic Authorization prefix increments an IP-scoped counter and refreshes its 60-second expiration. Passes without logging. Repeated matches can extend the expiration, so this is not a strict rolling one-minute count. |
| 2026114906 | In phase 1, checks that IP counter on subsequent rule evaluation. Above 500 it logs and denies with 429. This rule does not itself require an Authorization header, so other traffic from the same IP can be affected. A busy shared IP can match during legitimate use. |

Rules 905 and 906 require working IP collection initialization, persistence across requests, and expiry support in the deployed engine. Shorthand IDs in the notes refer to the final three digits. An echo-service response can verify a configured action; it cannot establish protection of a Java runtime. These rules have not been loaded or runtime-tested in this lab. The folder is independent of the lab manifests.
