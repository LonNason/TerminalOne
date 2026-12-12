# Bridgeway carrier eligibility and access

Development requirement — 2026-12-12. No production integration or authorization has been established.

## Enrollment
- Applicant selects Bridgeway Carrier, affiliated motor carrier, first name, last name and truck number.
- Account starts pending, with no access to restricted freight. Selecting an affiliate is not proof of eligibility.
- Use authorized TILT access to verify the identity, truck assignment, affiliated carrier and active contractual status. Also establish proof the applicant controls the identity (for example, confirmation through a verified contact or approved invitation); name and truck number alone are not authentication secrets.
- If verified, activate complimentary Bridgeway membership after the applicant accepts the condition that freight found through Terminal One is booked through the terminal, subject to agency approval.
- Ambiguous, missing or inconsistent records require manual review. Do not automatically grant access.

## Ongoing eligibility
- Recheck active contracts regularly using an authorized integration; suggested initial frequency is daily and on login if the last verification is stale, configurable by administration. Frequency remains subject to approval and actual TILT capabilities.
- If an authoritative check confirms the contract is no longer active, immediately revoke Bridgeway membership and related access, invalidate active sessions/tokens or enforce revocation through server-side permission checks, and remove any administrator-published truck availability for that affiliation.
- Distinguish an explicit inactive status from a failed, unavailable or ambiguous lookup. Do not misclassify an outage as a termination; block restricted access when verification is stale pending a successful recheck or manual review.
- No automatic paid subscription or charge. Any future paid carrier enrollment is a separate opt-in and must not grant access to restricted licensed data.
- Store only necessary verification information privately; maintain a restricted audit record of checks and changes. No driver records or credentials in public repositories, browser code or logs.
- Enforce all eligibility and source-specific data permissions on the server, not solely in the UI.

## Dependencies
- Confirm Bridgeway authorization, TILT data access method, permitted automation and data handling, stable identifiers, verification fields, status semantics and update frequency.
- Secure authentication, backend and private database are not yet implemented. Static preview uses fictional inputs and does not send or store driver details.
