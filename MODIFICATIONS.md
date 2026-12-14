# Correspondence with DISARM

STID is adapted from the [DISARM Framework](https://github.com/DISARMFoundation/DISARMframeworks) (DISARM Red Framework, tactics and techniques), licensed under CC BY-SA 4.0. This file indicates, for every STID tactic and technique, the DISARM entries it simplifies or regroups, as required by section 3(a)(1)(B) of the licence.

The same information is in `STID.json`, in the `disarm_relation` and `disarm_refs` fields of each object.

DISARM version compared: `main` branch of the DISARM repository, December 2026.

## Relations

- **Equivalent**: the STID entry covers the same behaviour as the DISARM entries listed, in simpler words or under a different name.
- **Partial**: the STID entry overlaps the DISARM entries listed, but is broader, narrower, or groups several of them.
- **No DISARM equivalent**: the STID entry was added for teaching purposes and has no counterpart in DISARM.

## Summary of changes

- DISARM's 16 tactics, organised by phase (Plan, Prepare, Execute, Assess), are regrouped into 13 thematic STID tactics.
- DISARM's techniques are reduced to 83 STID techniques, renamed and redescribed in plain language for a non-specialist audience.
- Each STID technique has added fields for teaching: `procedures` (examples of how the technique is carried out) and `objective_indicators` (what an investigator can observe).
- STID identifiers (`T1` to `T13`, `T1.001` and so on) are specific to STID and do not correspond to DISARM identifiers.
- STID is published as a STIX 2.1 bundle with custom object types (`x-stid-tactic`, `x-stid-technique`).

## Counts

| Relation | STID entries |
| --- | --- |
| Equivalent | 45 |
| Partial | 44 |
| No DISARM equivalent | 7 |

## T1 Strategic Planning and Objective Setting

| STID | Name | Relation | DISARM |
| --- | --- | --- | --- |
| T1 | Strategic Planning and Objective Setting | Partial | [TA01](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA01.md) Plan Strategy<br>[TA02](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA02.md) Plan Objectives<br>[TA13](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA13.md) Target Audience Analysis<br>[TA14](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA14.md) Develop Narratives |
| T1.001 | Goal Setting and Campaign Design | Partial | [TA01](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA01.md) Plan Strategy<br>[TA02](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA02.md) Plan Objectives<br>[T0074](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0074.md) Determine Strategic Ends |
| T1.002 | Target Audience Exploitation | Partial | [TA13](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA13.md) Target Audience Analysis<br>[T0072](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0072.md) Segment Audiences<br>[T0073](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0073.md) Determine Target Audiences<br>[T0081](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0081.md) Identify Social and Technical Vulnerabilities |
| T1.003 | Development of Master Stories | Equivalent | [T0082](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0082.md) Develop New Narratives |
| T1.004 | Leverage Mainstream Stories | Equivalent | [T0003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0003.md) Leverage Existing Narratives |
| T1.005 | Create Competing Stories | Equivalent | [T0004](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0004.md) Develop Competing Narratives |
| T1.006 | Erode Trust in Institutions | Partial | [T0135](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0135.md) Undermine<br>[T0075](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0075.md) Dismiss |
| T1.007 | Destabilize Social Structure | Partial | [T0079](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0079.md) Divide<br>[T0135.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0135.003.md) Subvert |
| T1.008 | Create Hostility | Partial | [T0140.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0140.003.md) Spread Hate<br>[T0135.004](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0135.004.md) Polarise |
| T1.009 | Create Fear | Partial | [T0078](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0078.md) Dismay<br>[T0140.002](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0140.002.md) Intimidate |

## T2 Development of Personas and Networks

| STID | Name | Relation | DISARM |
| --- | --- | --- | --- |
| T2 | Development of Personas and Networks | Partial | [TA15](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA15.md) Establish Assets<br>[TA16](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA16.md) Establish Legitimacy |
| T2.001 | Create Fake Social Media Profiles and Groups | Equivalent | [T0143.002](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0143.002.md) Fabricated Persona<br>[T0092.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0092.003.md) Create Community or Sub-Group |
| T2.002 | Create Fake Experts | Equivalent | [T0045](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0045.md) Use Fake Experts<br>[T0097.108](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0097.108.md) Expert Persona |
| T2.003 | Hijack Legitimate Accounts | Equivalent | [T0150.005](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0150.005.md) Compromised Asset |
| T2.004 | Use Concealment and Anonymity | Equivalent | [T0128](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0128.md) Conceal Information Assets<br>[T0129](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0129.md) Conceal Operational Activity<br>[T0130](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0130.md) Conceal Infrastructure |
| T2.005 | Honeypot | No DISARM equivalent | - |
| T2.006 | Luring Influencers | Equivalent | [T0039](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0039.md) Bait Influencer<br>[T0100.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0100.003.md) Co-Opt Influencers |
| T2.007 | Contact Structures | Partial | [T0129.005](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0129.005.md) Coordinate on Encrypted/Closed Networks |

## T3 Content Creation and Manipulation

| STID | Name | Relation | DISARM |
| --- | --- | --- | --- |
| T3 | Content Creation and Manipulation | Equivalent | [TA06](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA06.md) Develop Content |
| T3.001 | Generate Information Pollution | Equivalent | [T0049.008](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0049.008.md) Generate Information Pollution |
| T3.002 | Distort Facts | Equivalent | [T0023](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0023.md) Distort Facts |
| T3.003 | Create Fake Media | Equivalent | [T0086.002](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0086.002.md) Develop AI-Generated Images (Deepfakes)<br>[T0086.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0086.003.md) Deceptively Edit Images (Cheap Fakes)<br>[T0087](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0087.md) Develop Video-Based Content<br>[T0088](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0088.md) Develop Audio-Based Content |
| T3.004 | Leak Altered Documents | Equivalent | [T0089.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0089.003.md) Alter Authentic Documents |
| T3.005 | Memes and Viral Content | Equivalent | [T0086.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0086.001.md) Develop Memes<br>[T0115.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0115.001.md) Share Memes |
| T3.006 | Incorrect Title | Partial | [T0016](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0016.md) Create Clickbait |
| T3.007 | Unsubstantiated Accusations | Partial | [T0135.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0135.001.md) Smear<br>[T0140.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0140.001.md) Defame |
| T3.008 | Caption Inducing Incorrect Interpretation | Partial | [T0023.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0023.001.md) Reframe Context |
| T3.009 | Image Spin | Partial | [T0086.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0086.003.md) Deceptively Edit Images (Cheap Fakes) |
| T3.010 | Selective Copy | Partial | [T0023.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0023.001.md) Reframe Context |
| T3.011 | Timing Out of Context | Partial | [T0023.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0023.001.md) Reframe Context |
| T3.012 | Decontextualized Use of Reliable Sources | Partial | [T0023.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0023.001.md) Reframe Context<br>[T0042](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0042.md) Seed Kernel of Truth |
| T3.013 | Design/Style Impersonation | Partial | [T0097.202](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0097.202.md) News Outlet Persona<br>[T0143.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0143.003.md) Impersonated Persona |
| T3.014 | Reuse Existing Content | Equivalent | [T0084](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0084.md) Reuse Existing Content |

## T4 Exploitation of Platforms and Channels

| STID | Name | Relation | DISARM |
| --- | --- | --- | --- |
| T4 | Exploitation of Platforms and Channels | Partial | [TA07](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA07.md) Select Channels and Affordances<br>[TA09](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA09.md) Deliver Content |
| T4.001 | Manipulate Online Polls | Equivalent | [T0029](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0029.md) Online Polls |
| T4.002 | Backstop Personas | Equivalent | [T0144](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0144.md) Persona Legitimacy Evidence |
| T4.003 | Search Engine Optimization Manipulation | Equivalent | [T0046](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0046.md) Use Search Engine Optimisation |
| T4.004 | Platform Feature Abuse | Partial | [T0121](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0121.md) Manipulate Platform Algorithm<br>[T0131](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0131.md) Exploit TOS/Content Moderation |
| T4.005 | Use of Websites | Equivalent | [T0152.004](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0152.004.md) Website Asset<br>[T0149.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0149.001.md) Domain Asset |
| T4.006 | Use of Apps | Equivalent | [T0147.004](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0147.004.md) Mobile App Asset |
| T4.007 | Use of Physical Infrastructure | No DISARM equivalent | - |

## T5 Amplification and Suppression

| STID | Name | Relation | DISARM |
| --- | --- | --- | --- |
| T5 | Amplification and Suppression | Partial | [TA17](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA17.md) Maximise Exposure<br>[T0124](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0124.md) Suppress Opposition |
| T5.001 | Use Bots and Trolls for Amplification | Equivalent | [T0049.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0049.001.md) Trolls Amplify and Manipulate<br>[T0049.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0049.003.md) Bots Amplify via Automated Forwarding and Reposting |
| T5.002 | Flooding and Mobbing | Equivalent | [T0049](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0049.md) Flood Information Space<br>[T0049.005](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0049.005.md) Conduct Swarming<br>[T0048](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0048.md) Harass |
| T5.003 | Hashtag Hijacking | Equivalent | [T0049.002](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0049.002.md) Flood Existing Hashtag<br>[T0015.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0015.001.md) Use Existing Hashtag |
| T5.004 | Suppress or Censor Content | Equivalent | [T0124](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0124.md) Suppress Opposition<br>[T0123.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0123.001.md) Delete Opposing Content<br>[T0123.002](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0123.002.md) Block Content |
| T5.005 | Clickbait Announcement | Equivalent | [T0016](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0016.md) Create Clickbait |
| T5.006 | Non-Human Posting | Equivalent | [T0146.007](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0146.007.md) Automated Account Asset<br>[T0049.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0049.003.md) Bots Amplify via Automated Forwarding and Reposting |
| T5.007 | Exaggeration of Success | No DISARM equivalent | - |

## T6 Impersonation and Misrepresentation

| STID | Name | Relation | DISARM |
| --- | --- | --- | --- |
| T6 | Impersonation and Misrepresentation | Partial | [TA16](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA16.md) Establish Legitimacy<br>[T0143](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0143.md) Persona Legitimacy |
| T6.001 | Identity Theft | Equivalent | [T0143.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0143.003.md) Impersonated Persona |
| T6.002 | Impersonation | Equivalent | [T0143.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0143.003.md) Impersonated Persona<br>[T0097](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0097.md) Present Persona |
| T6.003 | Catfishing | Partial | [T0097.109](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0097.109.md) Romantic Suitor Persona<br>[T0143.002](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0143.002.md) Fabricated Persona |
| T6.004 | Create Fake Websites and News Sites | Equivalent | [T0098.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0098.001.md) Create Inauthentic News Sites<br>[T0149.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0149.003.md) Lookalike Domain |
| T6.005 | Breadcrumb Technique | No DISARM equivalent | - |
| T6.006 | Use of Screenshots | Partial | [T0086.004](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0086.004.md) Aggregate Information into Evidence Collages |
| T6.007 | First-Person Narratives | Partial | [T0097.100](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0097.100.md) Individual Persona |
| T6.008 | Compromised Social Media Accounts | Equivalent | [T0150.005](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0150.005.md) Compromised Asset |
| T6.009 | Website Defacement | Partial | [T0123](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0123.md) Control Information Environment through Offensive Cyberspace Operations |
| T6.010 | Email Compromise | Partial | [T0150.005](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0150.005.md) Compromised Asset |
| T6.011 | App Compromise | Partial | [T0150.005](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0150.005.md) Compromised Asset |

## T7 Exploitation of Divisive Issues

| STID | Name | Relation | DISARM |
| --- | --- | --- | --- |
| T7 | Exploitation of Divisive Issues | Partial | [T0079](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0079.md) Divide<br>[T0081.004](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0081.004.md) Identify Existing Fissures<br>[T0081.006](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0081.006.md) Identify Wedge Issues |
| T7.001 | Polarization | Equivalent | [T0135.004](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0135.004.md) Polarise<br>[T0079](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0079.md) Divide |
| T7.002 | Provocation | Equivalent | [T0138.002](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0138.002.md) Provoke<br>[T0115.002](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0115.002.md) Post Violative Content to Provoke Takedown and Backlash |
| T7.003 | Rumor Spreading | Partial | [T0044](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0044.md) Seed Distortions<br>[T0118](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0118.md) Amplify Existing Narrative |
| T7.004 | Discrediting Sources | Equivalent | [T0075.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0075.001.md) Discredit Credible Sources |
| T7.005 | Cancel Culture | Equivalent | [T0048.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0048.001.md) Boycott/"Cancel" Opponents |

## T8 Psychological and Social Manipulation

| STID | Name | Relation | DISARM |
| --- | --- | --- | --- |
| T8 | Psychological and Social Manipulation | Partial | [T0083](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0083.md) Integrate Target Audience Vulnerabilities into Narrative<br>[T0102](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0102.md) Leverage Echo Chambers/Filter Bubbles |
| T8.001 | Echo Chambers | Equivalent | [T0102](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0102.md) Leverage Echo Chambers/Filter Bubbles<br>[T0081.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0081.001.md) Find Echo Chambers |
| T8.002 | Social Proofing | No DISARM equivalent | - |
| T8.003 | Fear Appeals | Partial | [T0078](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0078.md) Dismay |
| T8.004 | Authority Fabrication | Partial | [T0045](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0045.md) Use Fake Experts<br>[T0143.002](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0143.002.md) Fabricated Persona |
| T8.005 | Pressure Policy Makers | Partial | [T0138](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0138.md) Motivate to Act |

## T9 Financial Incentivization and Coercion

| STID | Name | Relation | DISARM |
| --- | --- | --- | --- |
| T9 | Financial Incentivization and Coercion | Partial | [T0120](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0120.md) Incentivize Sharing<br>[T0137](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0137.md) Make Money<br>[T0017](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0017.md) Conduct Fundraising |
| T9.001 | Paid Promotion | Equivalent | [T0114](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0114.md) Deliver Ads<br>[T0018](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0018.md) Purchase Targeted Advertisements |
| T9.002 | Monetary Rewards for Sharing | Equivalent | [T0120](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0120.md) Incentivize Sharing |
| T9.003 | Economic Threats | Partial | [T0137.005](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0137.005.md) Extort<br>[T0139.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0139.003.md) Deter |
| T9.004 | Funding Unverified Claims | Partial | [T0017](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0017.md) Conduct Fundraising<br>[T0014](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0014.md) Prepare Fundraising Campaigns |

## T10 Cyber Operations Supporting Influence Operation

| STID | Name | Relation | DISARM |
| --- | --- | --- | --- |
| T10 | Cyber Operations Supporting Influence Operation | Partial | [T0123](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0123.md) Control Information Environment through Offensive Cyberspace Operations<br>[T0089](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0089.md) Obtain Private Documents |
| T10.001 | Hacking and Leaking | Equivalent | [T0089](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0089.md) Obtain Private Documents<br>[T0089.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0089.001.md) Obtain Authentic Documents |
| T10.002 | Phishing Campaigns | No DISARM equivalent | - |
| T10.003 | Malware Distribution | Partial | [T0147.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0147.003.md) Malware Asset |
| T10.004 | Denial-of-Service Attacks | Partial | [T0123.003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0123.003.md) Destroy Information Generation Capabilities |

## T11 Strategic Timing and Coordination

| STID | Name | Relation | DISARM |
| --- | --- | --- | --- |
| T11 | Strategic Timing and Coordination | Partial | [T0068](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0068.md) Respond to Breaking News Event or Active Crisis<br>[T0119](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0119.md) Cross-Posting |
| T11.001 | Timed Releases | No DISARM equivalent | - |
| T11.002 | Coordinated Campaigns | Partial | [T0119](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0119.md) Cross-Posting<br>[T0049.005](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0049.005.md) Conduct Swarming |
| T11.003 | Sleeper Accounts Activation | Equivalent | [T0150.002](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0150.002.md) Dormant Asset |
| T11.004 | Event Hijacking | Equivalent | [T0068](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0068.md) Respond to Breaking News Event or Active Crisis |
| T11.005 | Reviving Old Narratives | Partial | [T0003](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0003.md) Leverage Existing Narratives |
| T11.006 | Aligning with External Events | Partial | [T0068](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0068.md) Respond to Breaking News Event or Active Crisis |

## T12 Measure Effectiveness and Adaptation

| STID | Name | Relation | DISARM |
| --- | --- | --- | --- |
| T12 | Measure Effectiveness and Adaptation | Equivalent | [TA12](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA12.md) Assess Effectiveness |
| T12.001 | Monitor Behavior Changes | Equivalent | [T0133.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0133.001.md) Behaviour Changes |
| T12.002 | Message Reach Analysis | Equivalent | [T0134.001](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0134.001.md) Message Reach |
| T12.003 | Social Media Engagement Tracking | Equivalent | [T0134.002](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0134.002.md) Social Media Engagement |
| T12.004 | Post-Mortem Analysis | Partial | [T0133](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/techniques/T0133.md) Measure Effectiveness<br>[TA12](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA12.md) Assess Effectiveness |

## T13 Drive Offline Activity

| STID | Name | Relation | DISARM |
| --- | --- | --- | --- |
| T13 | Drive Offline Activity | Equivalent | [TA10](https://github.com/DISARMFoundation/DISARMframeworks/blob/main/generated_pages/tactics/TA10.md) Drive Offline Activity |
