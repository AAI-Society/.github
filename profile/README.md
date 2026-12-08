<p align="center">
  <a href="https://advancedaisociety.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AAI-Society/.github/main/profile/assets/advanced-ai-society-logo-offwhite.svg">
      <img alt="Advanced AI Society" src="https://raw.githubusercontent.com/AAI-Society/.github/main/profile/assets/advanced-ai-society-logo-black.svg" width="560">
    </picture>
  </a>
</p>

<h3 align="center">The alliance for verifiable AI.</h3>

<p align="center">
  <b>Our mission: to ensure the power to verify what AI does belongs to everyone.</b>
</p>

<p align="center">
  <a href="https://advancedaisociety.org"><img alt="Website" src="https://img.shields.io/badge/advancedaisociety.org-0A0A0A?style=for-the-badge&logoColor=CFFF04"></a>
  <a href="https://aai-society.github.io/demos/"><img alt="Watch the demos" src="https://img.shields.io/badge/watch%20the%20demos-CFFF04?style=for-the-badge&labelColor=0A0A0A"></a>
  <a href="https://advancedaisociety.org/join"><img alt="Get involved" src="https://img.shields.io/badge/get%20involved-0A0A0A?style=for-the-badge"></a>
</p>

---

AI agents now act and authorize each other beyond human oversight. The only security solution in an
autonomous world is open verification at machine speed: evidence of what an agent did that anyone can check,
without trusting the operator or an auditor.

We conduct AI security research, develop open standards, build tools, educate policymakers, and drive
adoption of open verification by enterprises and insurers. **There is no safe, responsible, or accountable AI
without verifiable AI.**

## What we do

| | Program | What it does |
| :-: | --- | --- |
| **Tech** | [Open Verification Lab](https://advancedaisociety.org/lab) | Builds open, public-goods infrastructure, including the Proof-of-Control standard. Everything on this page comes from the Lab. |
| **Policy** | [Verifiable AI Policy Institute](https://advancedaisociety.org/policy-institute) | Educates policymakers to make verifiable AI legally enforceable. |
| **Market** | [Verifiable AI Consortium](https://advancedaisociety.org/consortium) | Accelerates the market so enterprises can buy verifiable AI and insurers can cover it. |

## Keystone projects

<table>
<tr>
<td width="50%" valign="top">

### [Proof-of-Control](https://github.com/AAI-Society/ov-poc-standard)

The open standard for evidence that an AI agent stayed within the controls it was given.

**127 requirements · 6 domains · 4 Verifiability Tiers**

Written with more than 100 Founding Contributors, hosted as a lab at
[LF Decentralized Trust](https://github.com/LFDT-ProofOfControl/ov-poc-standard), free to implement.

[Read the standard](https://github.com/AAI-Society/ov-poc-standard) ·
[One-page explainer](https://github.com/AAI-Society/ov-poc-standard/blob/master/docs/one-pager.md) ·
[See it run](https://github.com/AAI-Society/demos/tree/main/demos/01-proof-of-control)

</td>
<td width="50%" valign="top">

### [VSLA](https://github.com/AAI-Society/vsla)

Graded, verifiable trust for vulnerability disclosures made by one machine to another, modelled on SLSA.

**3 levels · 2 tracks · 26 threats**

A ladder of levels, a provenance format, a threat model, a verification procedure and a trust score, with a
reference verifier.

[Read the spec](https://github.com/AAI-Society/vsla) ·
[Paper](https://github.com/AAI-Society/vsla/blob/main/paper/vsla.pdf) ·
[See it run](https://github.com/AAI-Society/demos/tree/main/demos/02-vsla)

</td>
</tr>
</table>

## See it work

<p align="center">
  <a href="https://github.com/AAI-Society/demos/releases/latest/download/aais-demo-reel.mp4">
    <img alt="Watch the three-minute demo reel" src="https://raw.githubusercontent.com/AAI-Society/demos/main/assets/reel-poster.png" width="760">
  </a>
  <br>
  <a href="https://aai-society.github.io/demos/"><b>Interactive demo site</b></a> ·
  <a href="https://github.com/AAI-Society/demos"><b>Eight working demos</b></a> ·
  <a href="https://github.com/AAI-Society/demos/releases/latest/download/aais-demo-reel.mp4"><b>Three-minute reel</b></a>
</p>

## The landscape

Our standards, tools, guides and open research questions, by domain of the Proof-of-Control standard.

<p align="center">
  <a href="https://github.com/AAI-Society/demos#the-landscape">
    <img alt="Open Verification Landscape" src="https://raw.githubusercontent.com/AAI-Society/demos/main/landscape/landscape.svg" width="100%">
  </a>
</p>

## Every repository

**Standards**

| Repository | What it is |
| --- | --- |
| [ov-poc-standard](https://github.com/AAI-Society/ov-poc-standard) | The Proof-of-Control standard: requirements, schema, reference implementation, attack harness, mappings to other frameworks |
| [vsla](https://github.com/AAI-Society/vsla) | VSLA: specification, schema, signed examples, reference verifier and paper |
| [openverification](https://github.com/AAI-Society/openverification) | Open verification use-case stories that calibrate the standard against real deployments |

**Research tools** — each ships with a paper and says plainly what it does not do

| Repository | Domain | The question it answers |
| --- | --- | --- |
| [transit](https://github.com/AAI-Society/transit) | Authorization | A signed capability binds the bytes of a request. Does it bind what the endpoint does with them? |
| [parallax](https://github.com/AAI-Society/parallax) | Security | Which parties must you still trust, and for how long would you not know? |
| [occultation](https://github.com/AAI-Society/occultation) | Identity | What does unlinkable agent identity cost per action, and what breaks when it runs out? |
| [spectrum](https://github.com/AAI-Society/spectrum) | Provenance | Can you commit to what an agent is made of, and what does that commitment miss? |
| [ephemeris](https://github.com/AAI-Society/ephemeris) | Evidence | What does an append-only evidence log defend against, and what does it not? |
| [poc-audit](https://github.com/AAI-Society/poc-audit) | Audit | What actually backs each claim in a Proof-of-Control evidence record? |

**Guides and roadmaps**

| Repository | What it is |
| --- | --- |
| [poc_guide](https://github.com/AAI-Society/poc_guide) | Proof-of-Control practitioner guide for CISOs and security teams, 32 pages |
| [poc-research-roadmap](https://github.com/AAI-Society/poc-research-roadmap) | The research agenda: 12 scoped papers across the six verification domains |
| [demos](https://github.com/AAI-Society/demos) | Runnable demos of everything above, the landscape, and the demo reel |

## Get involved

- **Organizations:** join the [Verifiable AI Consortium](https://advancedaisociety.org/consortium#membership)
- **Individuals:** become a [Founding Contributor](https://advancedaisociety.org/proof-of-control#founding-contributors) to Proof-of-Control, at no cost
- **Funders and partners:** [request a briefing](https://advancedaisociety.org/briefing) or [contact us](https://advancedaisociety.org/contact)
- **Builders:** pick an open question from the [research roadmap](https://github.com/AAI-Society/poc-research-roadmap), or open an issue on any repository

---

<p align="center">
  <sub>
    The Open Verification Lab and the Verifiable AI Policy Institute are programs of the Verifiable AI Foundation, a 501(c)(3) organization.<br>
    The Verifiable AI Consortium is run by Advanced AI Society for Verifiability, a 501(c)(6) industry association.
  </sub>
</p>
