# Changelog: landing-page-strategist

Newest entry first. The date of the top entry is the cut-off for the next monthly refresh.

## 2027-01-01
- Changed: evidence-base.md section 4, added GTM health thresholds (about 60 tags, variables or triggers; 150 ms start-up; 40 ms per click) as Weak (Matuška, PageSpeed.ONE, Web Performance Calendar, 10 December 2026)
- Changed: page-speed.md section 4 GTM bloat bullet and tracking.md section 10, same thresholds and Custom HTML fixes (same source)
- Changed: evidence-base.md and SKILL.md freshness date to January 2027
- Added sources: Matuška, "Is Google Tag Manager slowing down your website?" (calendar.perfplanet.com, 10 December 2026)
- Needs review: the thresholds are the author's rules of thumb from consulting work, with no published data behind them; his "4 to 20% more good page views" claim was left out for lack of method. León, "P75 is for Google, P90 is for the product" (Web Performance Calendar, 14 December 2026, single publisher RUM case: CLS p75 good while p90 poor for 15 to 21% of views) left out as borderline because the author is a Google Developer Expert; owner may want it for page-speed.md section 2 alerting. Consent Mode `ad_storage` sole-control change (15 June 2026): still no hands-on independent post after the cut-off; PPC Land (21 April 2026) relays Krista Seiden and Simo Ahava LinkedIn comments confirming it. HTTP Archive Web Almanac 2026 still unpublished (2025 edition came out mid January); recheck next month. Analytics Toolkit (Georgiev) blog could not be fetched.

## 2026-12-01
- Changed: tracking.md section 9, rerun the full QA matrix after any GTM container migration (Fedorovicius, Analytics Mania, 19 November 2026)
- Changed: tracking.md section 10, GTM optimized Google destinations: library loads removed but speed gain unproven until field data shows it; shared automatic event detection settings to check (Analytics Mania, 19 November 2026)
- Changed: evidence-base.md section 5, added the same finding as Moderate; freshness date in evidence-base.md and SKILL.md to December 2026
- Added sources: Analytics Mania, optimized tagging experience in GTM
- Needs review: Consent Mode `ad_storage` becoming the sole control over Google Ads identifiers from 15 June 2026 (reported by Merkle, April 2026, pre-cut-off and relaying a Google announcement) is not in tracking.md; confirm via an independent specialist. HTTP Archive Web Almanac 2026 not yet out; recheck next month for third-party and page weight figures.

## 2026-11-08
- Initial version from the original deep research (see brief.md for the chat link).
- Needs review: none
