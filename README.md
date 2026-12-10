# HEX4D415A | Arabic Voice Engine

**Private evaluation preview — v0.1.0-preview**

Offline audio preparation and Arabic transcript screening for local narration workflows.

| Product information | Status |
| --- | --- |
| Availability | Not available for purchase |
| Planned pricing | USD 99 / workstation / specified major version |
| Proprietary integration | Private |
| Preview runtime | Python 3.12; standard library only |
| Evidence | Twelve local integration tests; synthetic audio and text |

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