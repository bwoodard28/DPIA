# Data Protection Impact Assessment (DPIA)

**Project:** Launch of "Nearby" Feature — Location-Based User Matching
**Company:** Fictional SaaS Co. (sample/portfolio artifact)
**Prepared by:** Brice Woodard
**Date:** March 2, 2026
**Status:** Draft for review

---

## 1. Purpose and Scope

Fictional SaaS Co. is planning to launch "Nearby," a feature that uses a user's real-time device location to surface other users, businesses, or content within a configurable radius. This DPIA assesses the privacy risk of collecting and processing precise geolocation data, identifies applicable legal obligations, and recommends mitigations before launch.

This assessment is required because the processing involves:
- Systematic monitoring of a personal characteristic (location) at scale
- Special category-adjacent inference risk (location can reveal health status, religious practice, political activity, or relationship status)
- New use of technology (continuous background location polling) not previously deployed by the company

---

## 2. Description of Processing

| Element | Detail |
|---|---|
| Data collected | Precise GPS coordinates (lat/long), timestamp, device ID |
| Collection method | Mobile SDK, foreground and background polling (proposed: every 5 min) |
| Purpose | Match users to nearby users/content; power a map-based discovery UI |
| Retention | Proposed: indefinite (flagged below as a risk) |
| Recipients | Internal recommendation engine; proposed third-party analytics vendor for engagement tracking |
| Data subjects | All users who enable the Nearby feature |
| Volume | Estimated 400,000 monthly active users at launch |

---

## 3. Legal Basis for Processing

- **GDPR (if EU users in scope):** Consent (Art. 6(1)(a)) is the only viable basis given the optional, feature-specific nature of the processing. Legitimate interest is not appropriate here due to the intrusiveness and reasonable expectation standard.
- **CCPA/CPRA:** Precise geolocation is a defined category of "sensitive personal information." Users must be given the right to limit use of sensitive PI, and a clear notice at collection is required.
- **State location-privacy laws (e.g., emerging biometric/geolocation statutes):** Flagged for legal review per state of operation.

**Finding:** Consent must be explicit, opt-in, and separate from general terms of service acceptance. Pre-checked boxes or bundled consent will not satisfy GDPR or CPRA requirements.

---

## 4. Necessity and Proportionality

- **Is background polling necessary for the stated purpose?** No. Foreground-only collection (location captured only while the app is open) would materially reduce privacy risk while still supporting the discovery use case.
- **Is 5-minute polling proportionate?** Not for an initial launch. A longer interval (e.g., 15 minutes) or on-demand refresh reduces the volume of highly sensitive data collected without significantly harming user experience.
- **Recommendation:** Launch with foreground-only, on-demand location capture. Revisit background polling only if there is a validated product need, with a separate DPIA addendum at that time.

---

## 5. Risk Assessment

| Risk | Likelihood | Impact | Notes |
|---|---|---|---|
| Re-identification of individuals from location patterns (home/work inference) | High | High | Continuous tracking makes home and workplace trivially identifiable within days |
| Inference of sensitive characteristics (religious sites, health clinics, protest locations) | Medium | High | Location alone can reveal Art. 9/special category-adjacent information without the company ever "collecting" that category directly |
| Third-party vendor data exposure | Medium | High | Proposed analytics vendor would receive raw coordinates; no evidence yet of their retention or downstream use practices |
| Indefinite retention | High | Medium | No deletion trigger currently defined; increases breach impact and regulatory exposure over time |
| Consent fatigue / invalid consent | Medium | Medium | If consent is requested alongside multiple other permissions in one flow, it risks being legally insufficient |

---

## 6. Recommended Mitigations

1. **Foreground-only collection at launch.** Defer background polling pending a separate risk review.
2. **Standalone, opt-in consent flow** for location specifically — not bundled with general app permissions.
3. **Coordinate precision reduction.** Truncate or "fuzz" coordinates (e.g., to ~100m resolution) for the matching algorithm where full precision isn't required.
4. **Define a retention period.** Recommend 30-day rolling deletion of raw location history, with only aggregated/anonymized data retained longer for product analytics.
5. **Vendor due diligence before data sharing.** Require a signed Data Processing Agreement (DPA) with the analytics vendor before any location data is shared; confirm their retention and sub-processor practices.
6. **User-facing controls.** In-app toggle to disable Nearby and delete associated location history on demand.
7. **Re-assess background polling** only after the above controls are live and validated, via a DPIA addendum.

---

## 7. Residual Risk and Sign-Off

With the mitigations above implemented, residual risk is assessed as **Low-Medium**, primarily driven by third-party vendor exposure until a DPA is executed. Recommend conditional approval to proceed to development, contingent on:
- Legal sign-off on the consent flow language
- Signed DPA with the analytics vendor prior to any data-sharing integration
- Engineering confirmation that foreground-only collection is implemented as scoped

**Reviewed by:** [Privacy/Legal/Engineering stakeholders]
**Next review date:** Prior to any proposal to enable background polling

---

*This is a sample DPIA prepared as a portfolio artifact demonstrating privacy impact assessment methodology. Company and feature are fictional.*
