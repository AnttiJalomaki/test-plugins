# Galileo Services and OSNMA

## HAS corrections and search and rescue

### HAS Initial Service inputs for PPP

Initial Service supplies satellite orbit and clock corrections to broadcast ephemerides and code biases for Galileo E1/E5a/E5b/E6 and GPS L1/L2C, with phase biases planned for Full Service. Apply the corrections in a real-time PPP solver and use the satellite antenna calibration distributed as an ANTEX file in the HAS metadata. [HAS overview](https://www.gsc-europa.eu/galileo/services/galileo-high-accuracy-service-has#main-content) · [HAS metadata](https://www.gsc-europa.eu/support-to-developers/galileo-satellite-metadata#9)

### HAS Internet correction access

Register for HAS Internet Data Distribution (IDD) to receive the corrections via Ntrip independently of E6-B reception. [IDD registration](https://www.gsc-europa.eu/galileo/services/galileo-high-accuracy-service-has/internet-data-distribution-registration-form)

### Search-and-rescue beacon acknowledgment

The Forward Link Service relays 406 MHz distress-beacon transmissions to rescue coordination centres. An RLS-capable beacon can receive a Return Link Message confirming detection. [Galileo search and rescue](https://en.wikipedia.org/wiki/Galileo_(satellite_navigation)#Search_and_rescue)

## OSNMA provisioning and receiver startup

### Merkle root provisioning

Load the certified root from the Galileo Service Centre (GSC) partial Merkle Tree XML before relying on signal-delivered public keys or authenticating an OSNMA Alert Message. The root is distributed through the GSC Internet interface, while leaves can also be broadcast. The Merkle product has its own certificate chain and revocation list, and a replacement root is published at least two years before planned renewal.

### Public key provisioning and renewal

Provision the active public key together with its key ID and signature algorithm. The GSC provides current and upcoming public keys as XML, with an issuing CA and end-entity certificate bundle and a certificate revocation list for each key product. A receiver can also obtain and renew its public key over the air using its stored Merkle root. Protect stored cryptographic material against modification. [Internet Data Distribution ICD](https://www.gsc-europa.eu/sites/default/files/sites/all/files/Galileo_OSNMA_IDD_ICD_v1.1.pdf)

### Receiver time synchronization

Synchronize the receiver to Galileo System Time (GST) before receiving and processing OSNMA data. The permitted time error depends on the operating mode and ranges from 30 to 300 seconds. [OSNMA Receiver Guidelines](https://www.gsc-europa.eu/sites/default/files/sites/all/files/Galileo_OSNMA_Receiver_Guidelines_v1.3.pdf)

### Cryptographic startup state

A cold start has the provisioned Merkle root but needs to obtain the broadcast cryptographic material. A warm start already has the active public key and needs to verify a TESLA key, while a hot start has the active public key and a previously verified TESLA root key. The signal broadcasts the `DSM-PKR` public-key message at scheduled times every six hours, so provision the active public key through the GSC to avoid that wait.

## OSNMA page decoding and authentication

### I/NAV page handling

OSNMA data on E1-B authenticate I/NAV data from E1-B and E5b-I. From each CRC-valid nominal E1-B odd page part, including pages carrying I/NAV Spare Words, take the first 8 bits of the 40-bit OSNMA field for HKROOT and the next 32 for MACK. The 15 page parts in each 30-second subframe assemble into 120-bit HKROOT and 480-bit MACK messages. Discard the OSNMA field in Dummy Messages and I/NAV Alert Pages, and treat an all-zero field as a satellite carrying no OSNMA data.

### Cross-authentication and satellite eligibility

The set of satellites carrying OSNMA changes over time, and their tags can authenticate other satellites. E14 and E18 can supply those tags even though their own navigation data are excluded from authentication, as are data from satellites classified as Not-In-Service or Decommissioned.

### Authentication modes and broadcast windows

Initial Service requires at least 40 equivalent verified tag bits per navigation data set. A tag with `COP=0` is a dummy and contributes no authentication even when it carries an ADKD. The Operational broadcast availability commitments apply over a year, including outages, for eligible satellites above 5° elevation and for data being broadcast.

- `ADKD0` covers I/NAV word types 1–5 with nominal synchronization. The minimum availability is 95% for at least four satellites in a 30-second window and 80% for all satellites in view in a 600-second window.
- `ADKD12` covers the same word types for receivers with looser synchronization. Its minimum is 95% for at least four satellites in a 240-second window.
- `ADKD4` covers GST-to-UTC and GST-to-GPS conversion parameters. Its minimum is 97% for at least one satellite in a 60-second window.

### Same-subframe data and warm-start decoding

For word types 1–4 in the same subframe as a MAC, use data received at or before that MAC only when at least one word of those types with the same Issue of Data was received within the tag's Cut-Off Point (COP) range. Word type 5 must be received within the COP range. In the Initial Service single-frequency schedule only word types 2 and 4 arrive early enough for same-subframe use. On warm start, collect MACK and HKROOT in parallel, then use the chain parameters from DSM block ID 0 to decode the buffered MACK.

## Navigation selection, service status, and notices

### Service status and alerts

Verify the global OSNMA status before applying it. `Operational` carries the service commitments, `Test` has no operational guarantees, and `Don't use` prohibits authentication with the broadcast OSNMA data. Apply Open Service health rules separately because OSNMA can authenticate data from satellites with `Marginal`, `Unhealthy`, or `Extended Operations Mode` status. After authenticating an OSNMA Alert Message against the Merkle root, stop using OSNMA and obtain recovery instructions from the GSC.

### Navigation data selection

Keep using the most recent authenticated data set while it remains valid under the Open Service rules and newer data are awaiting verification. Start collecting OSNMA data as soon as the satellite is tracked above the horizon so it can be used in the position solution from 5° elevation. During Initial Service, a rare E1/E5b mismatch in the `DVS` flag within a subframe can cause `ADKD0` or `ADKD12` tags for that satellite to fail in the next subframe.

### OSNMA service notices

Monitor the GSC's Notices Advisory to Galileo Users (NAGUs) for signal events and register for email about Internet distribution events. The GSC publishes notices at least 48 hours before planned outages or key, chain, and Merkle root renewals, and within 30 hours of confirmation of an unplanned outage, a public-key or TESLA-chain revocation, or an OSNMA Alert Message broadcast.

For notice ingestion, parse the annual `YYYYNNN` identifier with the sequence starting at `001`, follow `NAGU REFERENCED TO` for updates, and expect `SATELLITE AFFECTED: ALL`. Event times are UTC in `YYYY-MM-DD hh:mm`, with `N/A` or `Until Further Notice` also valid as end values.

Dispatch renewals by `OSNMA PK_RENEWAL`, `OSNMA TESLA_CHAIN_RENEWAL`, or `OSNMA MT_RENEWAL`, and revocations by `OSNMA PK_REVOCATION` or `OSNMA TESLA_CHAIN_REVOCATION`. Outage and alert types are `OSNMA PLN_OUTAGE`, `OSNMA UNP_UNUFN`, `OSNMA UNP_SHTRCVR` (already recovered when published), and `OSNMA ALERT_MESSAGE`. Apply `OSNMA CANCEL` to cancel a notice, `OSNMA RESCH` to revise its planned start and end, `OSNMA EXTNS` to revise its end, and `OSNMA USABLE` for service restoration.
