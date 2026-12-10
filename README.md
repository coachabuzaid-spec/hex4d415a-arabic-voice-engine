# HEX4D415A | Arabic Voice Engine

**Private evaluation preview - v0.2.0-preview**

Offline audio preparation and Arabic transcript screening for local narration workflows.

| Product information | Status |
| --- | --- |
| Availability | Not available for purchase |
| Planned pricing | USD 99 / workstation / specified major version |
| Proprietary integration | Private |
| Preview runtime | Python 3.12; standard library only |
| Evidence | 16 local tests; latest qualification evidence |

## Verified preview capabilities

- Bounded mono PCM16 WAV input, 8–48 kHz, up to 60 seconds.
- Attenuation-only sample peak preparation targeting -3 dBFS within rounding tolerance; unchanged sample rate and frame count.
- Arabic transcript comparison with critical-difference screening and mandatory human review.
- SHA-256 integrity and repeatable script/transcript job identification.

## Synthetic demonstration

[Machine-readable measured results](demo-results.json) document a one-second synthetic tone, reduced from approximately 0.916 to 0.708 normalized sample peak, with unchanged frame count and sample rate. A separate synthetic Arabic text comparison detected a missing negation. The tone is not speech. No AI model or real voice was used; no ASR, TTS, LUFS or true-peak measurement was performed.

## Open-source foundation

[Arabic Transcript QA](https://github.com/coachabuzaid-spec/hex4d415a-arabic-transcript-qa) — Apache-2.0.

## Before commercial availability

Actual synthesis and recognition integration, model and voice licensing, dialect and intelligibility evaluation, audio mastering validation, installers, independent security review, final commercial terms and verified payment/delivery remain pending.

No proprietary implementation, personal recordings, voiceprints, weights, credentials or private operational data are distributed here. Planned pricing is not a checkout offer. Public issues are for non-confidential product questions only.
## Latest qualification: v0.2.0-preview

Measured sample peak, RMS, full-scale sample count and quiet-region heuristics on the 12-second internal procedural soundtrack. Zero full-scale samples; sample peak approximately -11.21 dBFS, RMS -26.40 dBFS. Not LUFS or true peak, no speech-quality approval or TTS.

[Qualification summary](latest-qualification.json). Private release verified; not available for purchase.

## Licensing inquiries - email first

[Request a licensing quotation or evaluation](mailto:hex4d415a@gmail.com?subject=Licensing%20inquiry%20-%20Arabic%20Voice%20Engine&body=Hello%20HEX4D415A%2C%0D%0A%0D%0AI%20am%20interested%20in%20Arabic%20Voice%20Engine.%0D%0AOrganization%3A%0D%0ACountry%3A%0D%0AOperating%20system%3A%0D%0AIntended%20use%3A%0D%0A%0D%0APlease%20confirm%20evaluation%20availability%20and%20licensing%20terms.) - **hex4d415a@gmail.com**.

Email is the official inquiry and quotation channel. Availability, scope, price and license are confirmed individually. After a product is approved for sale and the terms accepted, private bank-transfer instructions may be provided by email, subject to account eligibility. No checkout, card payment, public banking details or advance payment for unavailable previews. Approved delivery is arranged privately after actual settlement is confirmed. Current evaluation status and limitations above remain unchanged.
