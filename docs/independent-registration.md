# Independent carrier and broker registration

Agreed December 12, 2026.

## Application
Both account types require first name, last name, company name, business ZIP code, phone number and email address. Carrier registration requires USDOT number only; no MC field. Broker registration requires MC number only; no USDOT field for now. Resolve associated identifiers from FMCSA when available; confirm appropriate operating authority regardless of lookup identifier. Do not autofill company data from the lookup. Collect direct applicant contact details before verification; they may differ from the company contact on file. Email serves as proposed login identifier.

## Verification and approval
Use current authorized FMCSA records to compare submitted company details and confirm appropriate operating eligibility/authority. Normalize harmless formatting differences. Verify control of a registered contact method or use an approved manual identity review; public record matching alone does not prove authorization to represent a company. Rate-limit repeated verification attempts. Do not disclose correct values or mismatched fields to applicants. Periodically recheck required authority; suspend affected privileges upon confirmed loss of eligibility. Distinguish unavailable/stale records from confirmed adverse status.

If information is inconsistent, record the specific discrepancies privately, mark application Pending Review, notify staff and acknowledge the application by email. No membership access before review. Staff may approve or deny after resolving eligibility and identity. Proposed applicant message:
> Thank you for your interest in Terminal One! Some of the information you provided does not match current FMCSA records. Your registration has been forwarded to our membership team for review. A member of our team will contact you shortly. Alternatively, you may contact us at: [Membership support email]. We appreciate your patience and look forward to working with you.

## Activation
- Carrier: verify first, then subscription selection and payment before activation.
- Broker: verify first, then activate free membership; optional paid freight browsing upgrade.
- Bridgeway carrier: existing TILT verification/complimentary pathway unchanged.

## Prototype and dependencies
The static preview has required inputs and explicitly simulated match/discrepancy outcomes. It does not collect, send or save applications, send messages or codes, call FMCSA, create accounts, take payments or grant access. No API credentials or real personal data belong in public repositories. FMCSA data/API capabilities, actual contact verification, support email, secure backend, staff notifications, payments, authentication and recurring checks remain implementation dependencies.
