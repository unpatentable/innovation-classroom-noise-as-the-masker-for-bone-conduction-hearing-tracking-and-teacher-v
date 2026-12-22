# Classroom Noise as the Masker for Bone-Conduction Hearing Tracking and Teacher Voice Delivery

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Educational Accessibility](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=educational-accessibility)

---

### Why We Invented This Technology
WHO reported in March 2026 that about 95 million children aged 5 to 19 live with hearing loss, with Africa and South-East Asia worst affected, although a 2023 meta-analysis of low- and middle-income countries pooled a much lower prevalence of about 1%, so the true burden is uncertain. A large and poorly counted share of the problem is fluid behind the eardrum (glue ear), found in 14% to 25% of children in earlier Ugandan and Nigerian studies: it often causes no pain, can last for months, and can dull hearing by an amount that varies from week to week. This is mostly lost learning rather than death: on every affected school day a child may miss parts of words and be labelled slow or inattentive, and if nothing changes, delays in speech, reading and schooling can build up, while untreated infection can cause lasting ear damage. Current responses fail because a one-off screening can miss hearing that comes and goes, audiometry needs quiet rooms and trained staff, and conventional hearing aids are costly, individually fitted and poorly matched to a temporary, changing loss.

### The Innovation
## Abstract

Middle-ear fluid weakens airborne sound but largely spares bone-conducted sound. This open headset uses that asymmetry to turn classroom noise from an obstacle into the test stimulus. A child counts faint bone-conducted chirps while ear-level microphones measure the surrounding noise. When fluid builds up, the noise reaching the cochlea falls and the chirps become *easier* to hear, by an amount equal to the air-bone gap. Fitting chirp threshold against naturally varying noise with a plateau-and-ramp curve, borrowed from crop nutrient-response analysis, separates conductive from sensorineural loss. The same transducers then carry the teacher's voice past the fluid, dosed from the fitted curve and tapered as hearing recovers.

## Background & Prior Work

Bone-conduction headsets with remote microphones already help children with glue ear ([speech discrimination study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6716182/), [home-kit trial](https://www.medrxiv.org/content/10.1101/2021.01.21.21249496v1)), and the companion [Hear Glue Ear app](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7594221/) estimates fluctuating hearing with a game. Voice delivery by bone conduction is therefore not claimed as new. Automated audiometers such as [US7695441B2](https://patents.google.com/patent/US7695441B2/en) monitor ambient noise as interference.

Classical masking tests are the nearest conceptual relatives. The Rainville and Sensorineural Acuity Level (SAL) tests use *bone-conducted* noise under clinical control. This invention reverses the paths. The signal is bone-conducted, the masker is uncontrolled room noise, and each trial is scored against the noise actually measured. The resulting curve controls therapy through the same transducer.

## Competitive Landscape & Strategic Edge

School screening typically uses portable audiometers, tympanometers, otoacoustic emissions or tablet tests. These need quiet, trained staff, ear probes or calibrated earphones, and are usually too infrequent to follow fluctuating loss. Classroom sound-field systems and remote-microphone receivers improve access but do not identify who needs them. Consumer bone-conduction headphones deliver sound but measure nothing. The shared blind spot is treating noise solely as contamination. Here, moderately noisy lessons *extend* the measurable air-bone gap. A second blind spot is unilateral loss, which the better ear hides in ordinary free-field listening. In this test, the ear with more fluid has the better chirp-to-noise ratio, so it tends to determine the result.

## Core Concept

**Governing principle.** Let *N* be the airborne noise in the one-third-octave band around the probe, expressed in dB HL-equivalent (band level minus the diffuse-field hearing threshold, roughly 4 dB at 500 Hz and 1 dB at 1 kHz). Let *T* be the bone-conduction threshold, *G* the air-bone gap and *K* the masking constant (about −4 to −6 dB for a tone against one-third-octave noise). The bone level needed to detect the chirp is:

**B\*(N) = 10·log₁₀[10^(T/10) + 10^((N + K − G)/10)]**

At low noise, B\* sits on a plateau at *T*. At higher noise it climbs a unity-slope ramp displaced by *G*. The knee lies at N = T + G − K, so knee position plus *K* gives the air-conduction threshold. One bone transducer thus yields both thresholds without a calibrated air-conducted stimulus. With N = 50, K = −5 and T = 5, a clear ear gives B\* = 45 dB HL. A 28 dB air-bone gap gives about 17 dB HL, a 28 dB shift in the *improving* direction. Inattention cannot mimic this, because it makes thresholds worse.

**Hardware.** Each open-ear headset contains:
- Two electromagnetic bone transducers on the mastoids, driven in phase. Static force is 2–3 N through elastomer mounts. Output is calibrated on a mechanical coupler to at least 60 dB HL at 500 Hz and 1 kHz.
- Two outward-facing MEMS microphones (±1 dB sensitivity tolerance) within 3 cm of each ear canal.
- A Bluetooth LE Audio chip, a rechargeable cell and three large response buttons.

The ears must remain uncovered. The teacher wears a microphone about 15 cm from the mouth. A phone or small hub stores results locally.

**Probe procedure.** Suitable for children from about five years:
1. Wait until in-band noise has varied by less than ±3 dB for 500 ms. Reject periods above 75 dB SPL or containing the child's own voice.
2. Play one, two or three warble pulses (250 ms on, 250 ms off, 20 ms ramps) at 500 Hz or 1 kHz. The child presses the button matching the count, giving a three-alternative forced choice with a chance rate of one-third.
3. Record noise throughout. Estimate *N* during the pulses after least-squares subtraction of the known probe waveform, cross-checked against the gaps. Label the trial with this *measured* value, not the noise predicted beforehand.
4. Update a Bayesian grid (G from 0 to 50 dB, T from −5 to 50 dB, 1 dB steps) using P(correct) = 1/3 + (2/3 − λ)·Φ[(B − B\*(N))/σ], with starting values λ = 0.04 and σ = 4 dB.
5. Choose the next level 1–3 dB above predicted B\*. Make one trial in five easy (+12 dB) to monitor attention.
6. Stop when the posterior standard deviation of *G* is 3 dB or less, or after 30 trials per frequency. At about 5 s per trial, two frequencies take around five minutes.

Useful ramp measurements need N of roughly 40 dB or more. If the room is too quiet, a phone or loudspeaker plays babble. Its level need not be calibrated because the headset measures it. Quiet work supplies the plateau. If the plateau is not reached, *T* is reported only as an upper bound.

**Nutrient-management transfer.** Three agronomic methods become working control elements. First, the *linear-plateau response curve* used to find crop nutrient sufficiency becomes the hearing model, with natural noise variation acting as the rate trial. Second, the *virtual reference*, which takes a high percentile of a field's own canopy readings as "well fed", corrects *K*. The 75th percentile of B\* − N on ramp trials across the class represents clear ears, because affected ears score lower. The correction is limited to ±5 dB from the factory value, so a class with many affected children cannot redefine normal. Third, *in-season split dosing* replaces one-time prescription: support is applied only where a deficit is measured, then checked and withdrawn.

**Coupling-independent confirmation.** Headset placement can shift bone output by several decibels. In the confirmation test, the child repeats a short run with fingers closing both ear canals. A clear ear loses a large part of the airborne masker, so its threshold falls sharply. An ear already attenuated by fluid has less room to fall before reaching *T*. In the example above, assuming 25 dB of finger attenuation, the drops are about 25 dB and 12 dB. The occlusion effect, normally weaker in conductive loss, should widen the difference at 500 Hz. Because this is an open-minus-closed difference, placement error cancels provided the headset is not moved.

**Dosing.** Support starts in the same session if *G* averages at least 15 dB, or has risen at least 10 dB above the child's baseline (mean of three sessions). The finger-closure test follows within three school days. The long-term bone speech level in each band is:

**S = min{55, max[T + 40, B\*(N_now) + 15]} dB HL**

Speech peaks are limited to 60 dB HL. For the example child, S = 45 dB HL, while the noise reaching the cochlea is equivalent to only 22 dB HL. The blocked ear acts as a noise shield, allowing modest bone levels to give a favourable ratio. Interleaved words with the feed on and off provide a response index confirming benefit. Support tapers after two consecutive weekly readings below 10 dB. Referral follows at 12 weeks' persistence, or immediately for pain, discharge or T of at least 35 dB.

## Physics & Logical Feasibility

A sensorineural deficit affects bone-conducted signal and noise together, so it largely cancels on the ramp but raises the plateau. A conductive deficit affects only airborne noise, so it moves the ramp. With N = 50 and T = 5, gaps up to about 40 dB are resolvable before the plateau hides them.

Estimated single-session errors are 2.5 dB psychometric, 3 dB coupling and 2 dB noise measurement, combining to about 4.4 dB. Against a three-session baseline, change error is about 5 dB, so a 10 dB trigger implies roughly 3% false flags per test before confirmation. This assumes independent, Gaussian errors. Critical assumptions are open ears, limited airborne leakage from the transducers, and little fluid-induced change in bone thresholds at 500 Hz and 1 kHz. Such a change is already included in *G* as conventionally defined.

## Implementation Readiness & Key Constraints

All components are commercially available; the integration and scoring method are new. Estimated roadmap:
- **Months 0–4:** firmware, coupler calibration, and leakage and latency tests.
- **Months 4–8:** adult validation using earplugs as reversible conductive loss, against booth audiometry.
- **Months 8–16:** child validation against audiometry and tympanometry.
- **Months 16–24:** classroom pilots, regulatory submission and tooling.

An indicative development budget is $8–15 million, well below the ceiling. The hardest dependencies are consistent transducer force on small heads, enough low-frequency output from inexpensive drivers, and reliable probe subtraction at the microphones. Electronic voice delay should remain below 40 ms to limit conflict with lip movements and residual airborne speech. Hair, headscarves and glasses require specific fit testing.

## Utility & Purpose

The system addresses children whose hearing changes between infrequent checks and who may be judged inattentive. A teacher or aide can run weekly sessions without interpreting an audiogram. The display says "clear", "support now", "repeat" or "refer". A child with suspected fluid can receive the teacher's voice through the headset already being worn, in the same lesson. Immediate users include early primary classes, communities with high rates of chronic ear disease, and schools with long audiology waits. Children with sensorineural loss may also be flagged. However, mild or high-frequency loss can be missed, so this does not replace full screening or hearing aids.

## Potential Applications & Impact

The method could support preschools, community health visits, post-grommet follow-up and home monitoring. Researchers could collect dense records of fluctuating hearing alongside lesson access, which infrequent clinic audiograms cannot supply. Existing bone-conduction headset makers could adopt the published algorithm if they add calibrated output and ear-level microphones.

The wider enabling contribution is ambient-referenced sensory testing: measure an uncontrolled background, treat it as the stimulus, and infer a transmission loss from a signal that bypasses that path. This could move some audiology from controlled rooms into everyday spaces. If validated, it could also shift classroom support from diagnosis-gated provision to measured, temporary and reversible support, reducing both missed need and unnecessary device use.

## Market/Adoption Feasibility (If Applicable)

Estimated headset component cost is $18–25 at volumes near 100,000. A shared set of eight headsets and one teacher microphone could cost roughly $250–300 to supply. That is about $8–10 per pupil in a class of 32. Four groups of eight need around 20 minutes of testing weekly, plus fitting and cleaning, and can rotate during independent work. Adoption is helped by standard wireless audio, repairable parts, pictorial instructions and offline operation. Barriers include teacher workload, charging, hygiene, stigma and clinical referral capacity. Schools with several affected children may need additional support headsets, since those units leave the shared testing pool.

## Risk & Counterarguments

Poor placement can mimic change, so ambiguous readings require reseating and finger-closure confirmation. Earwax or blocked canals also create an air-bone gap; the result means "conductive loss suspected", not "fluid diagnosed". Severe sensorineural loss in the affected ear may defeat unilateral detection. Mild sensorineural loss may remain hidden because classrooms rarely become quiet enough. A normal result must therefore never cancel a parental or teacher concern. Excessive output is prevented by hardware limiting. The device will probably be regulated as an audiometer or hearing device, depending on jurisdiction. Raw audio should be discarded after level extraction, with consent and local storage protecting children's health data.

## Open Questions & Future Research Directions

Key questions are how *K* varies with age, babble modulation and binaural listening, and whether counting is reliable below five years. Studies should quantify week-to-week coupling variation, actual class-reference bias, and agreement between estimated *G* and clinical air-bone gaps. Optional extensions include closed-set word probes for younger children, left-right judgments to locate the affected ear, and a 2 kHz band once airborne leakage and fluid-related bone-threshold shifts are characterised. Passive scoring from ordinary lesson responses is attractive but confounded by language and attention, so it should remain experimental. Trials should measure lesson comprehension as well as detection accuracy.

## Novelty Threshold Justification

**Medium Novelty (cross-domain synthesis with an inverted measurement principle).** The closest delivery art is the [bone-conduction kit](https://www.medrxiv.org/content/10.1101/2021.01.21.21249496v1). The closest measurement art is Rainville/SAL masking and Convery et al. (2014), described in a [Pretoria paper](https://repository.up.ac.za/server/api/core/bitstreams/7ab1924a-0a2a-42ca-9d73-ee953c1d290c/content) as inferring air-bone gaps from air thresholds plus tone-in-noise testing. New relative to these is the combination of bone-conducted probes, uncontrolled classroom noise as a trial-by-trial measured masker, plateau-and-ramp separation of *T* and *G*, finger-closure cancellation of coupling error, and direct dosing from the same curve. The searches found no disclosure of this mechanism, but they were limited and reviewed excerpts, not full claims.

## References & Prior Art Checks

**From recall (not verified by search):**
- Rainville (1955), masking method for bone conduction.
- Jerger & Tillman (1960), SAL test.
- Cerrato & Blackmer (1990), corn nitrogen-response models.
- Raun et al. (2002), sensor-based nitrogen application.
- Holland & Schepers (2013), virtual-reference concept.
- ISO 389-3 and 389-7, reference hearing thresholds.

**Found by search:** items linked above, plus [DigiBel](https://www.medrxiv.org/content/10.1101/2023.04.11.23288179.full.pdf), self-administered air- and bone-conduction audiometry.

**Prior art searched:**
1. "bone-conducted tone threshold masked by ambient airborne noise to estimate air-bone gap conductive hearing loss screening without sound booth method patent". Used: US7695441B2 and the Pretoria paper.
2. "bone conduction headset glue ear children classroom teacher microphone hearing test app detect fluctuating hearing loss otitis media with effusion". Used: PMC6716182, medRxiv 2021.01.21.21249496 and PMC7594221.
3. "bone-conducted signal detection in air-conducted masking noise improves with conductive hearing loss, air-bone gap from signal-to-noise ratio, bimodal bone tone air noise test, Rainville, headset screening children". Used: DigiBel and the Pretoria paper; no direct match found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/classroom-noise-as-the-masker-for-bone-conduction-hearing-tracking-and-teacher-voice-delivery)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-classroom-noise-as-the-masker-for-bone-conduction-hearing-tracking-and-teacher-voice-delivery)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-classroom-noise-as-the-masker-for-bone-conduction-hearing-tracking-and-teacher-voice-delivery)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Classroom-Noise-as-the-Masker-for-Bone-Conduction-Hearing-Tracking-and-Teacher-Voice-Delivery.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Classroom-Noise-as-the-Masker-for-Bone-Conduction-Hearing-Tracking-and.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Classroom-Noise-as-the-Masker-for-Bone-Conduction-Hearing-Tracking-a.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/bf-dJnWpdvlva-KFYm1IOql6bEqrv7W7yU-cfJ9tyuM)
- [View Implementation Guide on Arweave](https://arweave.net/ASmAgzrnEVnx_nGTRpThO8-cy1I19_R0X-Zuylonojg)

**Suggested Citation:**
> Unpatentable.org (2026). *Classroom Noise as the Masker for Bone-Conduction Hearing Tracking and Teacher Voice Delivery.* Defensive Publication Series.
> https://unpatentable.org/innovation/classroom-noise-as-the-masker-for-bone-conduction-hearing-tracking-and-teacher-voice-delivery

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Educational Accessibility",
  "published": "2026-12-22",
  "arweave_main_tx": "bf-dJnWpdvlva-KFYm1IOql6bEqrv7W7yU-cfJ9tyuM",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "ASmAgzrnEVnx_nGTRpThO8-cy1I19_R0X-Zuylonojg",
  "value_unlocked": "$0.26B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
