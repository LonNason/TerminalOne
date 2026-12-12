# Terminal One — development checkpoint, December 12, 2026

## Resume here
The owner has a different vision for independent Carrier and Broker registration than the proposed conventional form. Hear that vision first; do not implement either registration pathway or settle the database schema until those requirements are clarified. FMCSA QCMobile REST API is a candidate for quick authority lookup/verification; no WebKey obtained, no live testing, no integration. An MC/DOT lookup alone does not prove applicant identity.

## Current state
- Original `main` and original published site preserved. Development branch: `homepage-redesign`. Public testing site: https://lonnason.github.io/TerminalOne-Preview/ (separate repository).
- Responsive navy/amber homepage with original Truck2 image; aesthetics acceptable for now. Public presentation professional, member portal compact and information-rich.
- Three account choices: Carrier, Broker, Bridgeway Carrier. Bridgeway selection opens affiliate dropdown, then first name, last name, truck number. Owner approved the interface and wording: "Complimentary membership is available to all actively contracted Bridgeway carriers."
- Draft agency subtitle: Authorized Bridgeway Agent; separate public preview notice because current authorization remains unconfirmed.
- Bridgeway eligibility rules documented in docs/bridgeway-eligibility.md: verify through authorized TILT access, periodically recheck, revoke immediately upon confirmed contract termination. Suggested daily cadence not finalized. Real verification, secure login, account creation and backend do not exist yet. Use fictional details in preview.

## Product and business decisions
- Terminal One load board development tracked separately from freight agency, while assuming authorized Bridgeway access for planning only.
- Original model: agency commissions primary; subscriptions secondary. All non-Bridgeway carriers pay regardless of fleet size; qualifying Bridgeway carriers free on condition that loads found via the board are booked through Terminal One. Brokers post/manage their own freight free, pay to browse all freight. Brokers may see administrator-published truck locations/destinations but not directly contact trucks. Carriers do not browse or contact trucks. Only administrator posts/edits/removes truck availability. Subscription price not finalized ($5/month discussed).
- Core carrier value: normal load search; route corridor search including empty repositioning toward stronger freight lanes; combine compatible partials; add partials to existing booked loads. Respect route, equipment, dimensions, weights, schedules and compatibility.
- Required posted rate and legal-load Yes/No, immediately visible in results. Weight and dimensions required for non-legal freight and all partial/LTL/hotshot listings. Extended equipment classifications with compact multi-selection. Automatic rejection of excessively low rates relative to comparable lanes is desired; percentage and methodology undecided, legal review required before activation. Separate full and partial benchmarks.
- Old Daily Prospects workbook offers geographic matching ideas (ZIP coordinates, estimated distances and combined deadhead); do not publish personal driver records.
- Freight data acquisition: direct free broker postings, potential Bridgeway inventory, authorized partner integrations. LoadBoard Network is a candidate distribution partner; 123Loadboard and Direct Freight also worth pursuing. Truckstop/DAT published restrictions, licensing and competition clauses require clarification; no provider agreement or redistribution permission secured. Target 32–50 searches/day if polling needed. Use simulated freight until approved.
- Authentication and server-side permission model before main freight workflows; billing later. Keep restricted source data isolated and secrets/private records out of public GitHub.

## Next actions
1. Discuss owner's intended independent Carrier and Broker registration flow.
2. Define verification and identity requirements; investigate FMCSA API access and limits as needed.
3. Design backend/database and secure authentication after agreeing on requirements.
4. Continue member portal and freight matching prototype with simulated data.

No further code changes requested at this stopping point.
