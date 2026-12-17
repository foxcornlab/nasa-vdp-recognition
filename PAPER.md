# Signal in the Silence

## A globe.gov misconfiguration, a NASA vulnerability disclosure, and a Letter of Recognition

**Author:** Vineeth Kumar (`foxcornlab`)  
**Affiliation:** Foxcorn Lab  
**Target:** https://www.globe.gov  
**Programme:** NASA Vulnerability Disclosure Policy, via Bugcrowd  
**Date:** 17 December 2026

> Research by `Vineeth Kumar` (`foxcornlab`).

---

## Abstract

In October 2026, a low-risk misconfiguration affecting `globe.gov` was reported to NASA through its Vulnerability Disclosure Policy programme on Bugcrowd. The report closed with no user data leaked. On 15 December 2026, NASA's Office of the Chief Information Officer issued a Letter of Recognition for the report, signed by Kelvin Taylor, Senior Agency Information Security Officer.

This paper gives an overview of that disclosure: the target, the finding at overview level, the timeline, the programme machinery behind the recognition, and the defensive lessons a low-risk misconfiguration still teaches. Technical specifics such as endpoints and reproduction steps are omitted. The overview is the disclosure.

**Keywords:** NASA, globe.gov, GLOBE Program, vulnerability disclosure, misconfiguration, Bugcrowd, Letter of Recognition, responsible disclosure, Foxcorn Lab

---

## 1. The target: globe.gov

`globe.gov` is the home of the GLOBE Program, the Global Learning and Observations to Benefit the Environment. GLOBE is an international science and education programme, sponsored by NASA with support from NOAA, the National Science Foundation, and the US Department of State. Students, educators, scientists, and citizen observers in more than 125 countries collect environmental observations, from rainfall and soil health to clouds and tree height, and contribute them to an open-access Earth science database holding hundreds of millions of observations gathered over three decades.

That context matters for security. A public science platform with a global community of contributors, many of them students and educators, runs on trust. The data is meant to be open. The accounts, the submission pipelines, and the infrastructure behind them are not. Protecting the boundary between open science and private systems is exactly the kind of quiet work a disclosure programme exists for.

`globe.gov` is explicitly listed in NASA's Vulnerability Disclosure Policy as an in-scope domain, alongside `nasa.gov`, `usgeo.gov`, `scijinks.gov`, and `nspires.nasaprs.com`. Testing it in good faith under the policy rules is authorised research, covered by NASA's safe harbour.

## 2. Finding overview

The finding was a misconfiguration on the `globe.gov` surface, rated **Low** risk, with a clear and bounded impact: **no user data was leaked**. The programme pays in recognition rather than cash, and recognition is what followed.

This paper stays at overview level on purpose:

- No endpoint, path, parameter, or configuration value is published here.
- No proof of concept or reproduction steps are included.
- No user data was accessed or exposed, and none is described.

What can be said at overview level is the shape of the issue. A misconfiguration is not a code flaw in the classic sense. Nothing was injected, bypassed, or broken. A system was set up in a way that exposed more than intended, and the fix is a configuration correction rather than a patch. That class of issue is easy to dismiss at Low severity and wrong to ignore, for three reasons:

1. **Configuration drift is continuous.** Every deployment, migration, and environment promotion can reintroduce a setting that was correct last month. A misconfiguration found once is a process signal, not just a one-off fix.
2. **Low-risk exposures chain.** A configuration weakness that leaks nothing on its own can still hand an attacker information, access, or a foothold that makes the next step possible. Severity is a snapshot. Attack paths are movies.
3. **Public platforms carry reputational weight.** For a programme built on schools, educators, and citizen scientists, even a minor exposure handled badly costs trust. Handled well, through a disclosure programme, it builds it.

## 3. Timeline

| Date | Event |
| --- | --- |
| October 2026 | Report submitted to the NASA VDP on Bugcrowd |
| October to December 2026 | NASA triage, validation, and remediation under the VDP |
| 15 December 2026 | Letter of Recognition issued by NASA OCIO, signed by Kelvin Taylor, SAISO |
| 17 December 2026 | This overview published |

About two months from submission to recognition. That pace is normal for a federal disclosure programme, where validation, system-owner coordination, remediation, and fix confirmation each take their turn. The letter at the end of it is the programme's formal unit of credit.

## 4. The programme behind the letter

NASA's Vulnerability Disclosure Policy, version 1.5, dated 31 January 2025, governs the programme. Bugcrowd is the official reporting channel. NASA commits to acknowledging reports within three business days, confirming findings, and maintaining an open dialogue during remediation.

The rules of engagement are strict and sensible:

- Test only in-scope targets.
- Avoid impacting the availability of production systems.
- Use exploits only to the extent necessary to confirm a vulnerability. No data exfiltration, no persistence, no pivoting.
- Stop and notify immediately if sensitive data is encountered.
- Keep vulnerability information confidential until NASA approves disclosure, and refrain from sharing reports for 90 days after submission unless coordinated with NASA.

In return, good-faith research under the policy is treated as authorised, with safe harbour across the Computer Fraud and Abuse Act, the Digital Millennium Copyright Act, and NASA's own terms.

Letters of Recognition sit at the top of that system. Under the published criteria, they are awarded exclusively for P1 to P4 rated reports that have been validated, accepted, and confirmed as fixed. Duplicates and previously known issues do not qualify. There is no cash bounty in the programme. The letter is the reward.

## 5. The recognition

The Letter of Recognition, dated 15 December 2026 and signed by Kelvin Taylor, Senior Agency Information Security Officer in the Office of the Chief Information Officer, recognises the identification of the submitted vulnerability and adherence to NASA's VDP policy and guidelines in reporting it. It states that the reporting facilitated NASA's awareness of otherwise unknown vulnerabilities and helped protect the integrity and availability of NASA information.

![NASA Letter of Recognition, 15 December 2026](assets/nasa-lor-2026-12-15.jpg)

Read precisely, the letter and the report record together establish:

- a real finding on an in-scope NASA domain, `globe.gov`;
- reported through the official channel in October 2026;
- rated Low risk, with no user data leaked;
- recognised formally by NASA OCIO on 15 December 2026.

They do not establish a high-severity compromise, access to mission systems, or any data exposure, and this paper claims none of those. A Low finding reported cleanly and recognised formally is worth exactly what it says. That precision is what makes the credential credible.

## 6. Defensive lessons

For teams running public platforms, this disclosure is a small case study with transferable lessons:

### 6.1 Treat configuration as code, and review it like code

Misconfigurations survive because settings change outside the review process that guards source code. Infrastructure as code, configuration baselines, and drift detection turn a silent setting change into a visible diff.

### 6.2 Inventory every environment, not just production

Status reasons that reference production-adjacent configuration point at a classic blind spot: staging, pre-production, and legacy surfaces that inherit production data, credentials, or trust without inheriting production hardening. If it resolves publicly, it is part of the attack surface.

### 6.3 Low severity is a triage result, not a dismissal

A Low rating means the direct impact was bounded. It does not mean the report was noise. The correct response, and the one NASA modelled here, is fix, confirm, and recognise.

### 6.4 Make the reporting door easy to find

`globe.gov` being named in the VDP scope, with Bugcrowd as the single official channel, is what turned an independent researcher's observation into a tracked, remediated, recognised report. Programmes get the reports they make it easy to file.

### 6.5 Recognition is a security control

No bounty changed hands. A signed letter from a senior official did. For mission agencies and public platforms alike, formal credit is a cheap, effective incentive that keeps good-faith researchers reporting instead of publishing first.

## 7. Lessons for researchers

- **Scope first.** Confirm the domain is listed before testing. `globe.gov` is named in the policy, which is what makes the research authorised.
- **Prove minimally.** A misconfiguration report needs enough evidence to triage and no more. No user data was touched, and the record says so.
- **Report through the channel.** The Bugcrowd submission is the auditable artifact behind the letter.
- **Respect the clock.** Validation and remediation take weeks. Recognition follows the fix, not the submission.
- **Publish the overview, protect the specifics.** This paper is the model: domain, class, severity, impact, timeline, and lessons, with endpoints and reproduction steps left out.

## 8. Conclusion

A low-risk misconfiguration on `globe.gov`, reported in October 2026, closed with no user data leaked, and recognised by NASA on 15 December 2026. That is the whole story, and it is enough.

The GLOBE Program asks millions of people around the world to observe the Earth carefully and report what they see. This disclosure followed the same discipline on the digital side: observe carefully, report through the right channel, and let the people who run the system fix it. The Letter of Recognition is NASA saying the observation counted.

---

## References

1. National Aeronautics and Space Administration, *Vulnerability Disclosure Policy*, version 1.5, 31 January 2025. https://www.nasa.gov/wp-content/uploads/2025/02/vulnerability-disclosure-policy-1-5.pdf
2. NASA Vulnerability Disclosure Program on Bugcrowd. https://www.bugcrowd.com/nasa-vdp
3. The GLOBE Program. https://www.globe.gov
4. NASA, *GLOBE: Global Learning and Observations to Benefit the Environment*. https://www.nasa.gov/get-involved/globe/
5. NASA Letter of Recognition to Vineeth Kumar, signed by Kelvin Taylor, SAISO, NASA OCIO, 15 December 2026. Scan preserved in this repository.

## Disclosure statement

This paper is an overview. It contains no endpoint, configuration value, proof of concept, reproduction steps, or non-public NASA information, and no user data was accessed or leaked in the underlying report. It is based on the author's report, the recognition letter issued to the author, and NASA's published policy.

## Copyright

Copyright 2026 Vineeth Kumar. NASA and GLOBE names, insignia, and letterhead remain the property of the National Aeronautics and Space Administration, and nothing in this repository implies NASA endorsement.

> Research by `Vineeth Kumar` (`foxcornlab`). Found an error or want a correction, open an `issue`.
