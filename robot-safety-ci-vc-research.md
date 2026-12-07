# Continuous Safety Evidence for Robots Near PeopleT
**"If a release you passed hurts someone, are you liable?"**
We provide evidence and regression detection against scenarios the customer approved; we do not certify. Contracts and the record say so. Insurers partner with us precisely because residual risk remains and needs pricing.

**"Why will a startup customer survive long enough to pay you?"**
Per-robot pricing follows survivors; EU-bound makers have non-discretionary need; by year 2 the mix shifts to integrators and enterprises.

### Team

**"Why you?"**
Have a two-sentence answer ready that includes (a) production robotics experience with an incident you lived through, (b) a functional-safety credential on the team or as a cofounder, (c) design partners already signed to the audit. Without (b), expect this to be the question that ends the meeting.

---

## 15. Pitch skeleton (10 slides)

1. **Title**: Continuous safety evidence for robots near people. One line: *A safety check on every robot software release, with a record certifiers and insurers accept.*
2. **Problem**: behaviour changes every release; safety engineers scarce ($200K+); evidence is periodic and physical; standards and EU law tightening; incidents (Figure suit, Amazon injury rates).
3. **Why now**: dated list from §6.
4. **Product**: the picture in §3.2 and the four layers you own: scenario agent + approval, statistics engine, credibility engine, release ledger.
5. **Demo**: incident ticket → 400 approved variations → PR blocked with a clip → release record with clauses covered and credibility weights.
6. **Differentiation**: one-line table from §4.
7. **Moat**: credibility map, hazard library, ledger lock-in, two-sided acceptance.
8. **Market**: 700 makers × $55K now; 1–2M robots × $25–50/month by 2030; per-site and evidence on top; AV analogue.
9. **Business model and GTM**: audit → subscription → per-robot → per-site → evidence feeds; channels (Foxglove, NVIDIA, TÜV, MGAs).
10. **Traction, team, ask**: design partners, first gates live, hires (functional-safety lead), 18-month plan to 20–30 customers.

---

## 16. What to validate in the next 60 days (before the raise)

1. **Willingness to gate per PR**: 15 interviews with heads of autonomy at AMR/humanoid companies; ask what blocked a merge last quarter and what evidence they gave their last certifier/insurer.
2. **Replay sufficiency**: take two partners' last 10 incidents; measure what fraction of oracles can be evaluated on replay alone.
3. **Agent accuracy**: build 30 incident→scenario conversions; have a safety engineer grade them; publish the error rate internally.
4. **Certifier appetite**: one conversation each with TÜV SÜD (Physical AI Safety Suite team), TÜV Rheinland robotics, UL Solutions: what format would they accept as continuous evidence?
5. **Insurer appetite**: Koop, goodfault, Rhytor: would a release attestation change terms? What fields?
6. **Compute savings**: on one partner's suite, measure replicas saved by sequential testing alone (no credibility map yet). A 30–50% number is a strong slide.
7. **EU deadline pull**: how many of the 15 interviewees export to the EU in 2027 and what they plan to do about Annex I items 5–6.

---

## 17. Source list

Competitors: [SafeWorld](https://www.safeworld.ai/) · [TechCrunch on SafeWorld](https://techcrunch.com/2026/10/05/can-safeworld-convince-people-that-gen-ai-robots-wont-hurt-them/) · [FinSMEs](https://www.finsmes.com/2026/10/safeworld-raises-12-2m-in-seed-funding.html) · [a16z speedrun page](https://speedrun.a16z.com/companies/safeworld) · [SignalFlag](https://www.signalflag.ai/) · [ReSim→SignalFlag](https://www.signalflag.ai/blog/resim-is-now-signalflag) · [SignalFlag PitchBook](https://pitchbook.com/profiles/company/510246-28) · [Antioch](https://antioch.com/) · [Antioch Series A](https://antioch.com/blog/series-a) · [SiliconANGLE on Antioch](https://siliconangle.com/2026/09/08/antioch-raises-32m-to-move-robot-testing-into-simulation/) · [Applied Intuition Dana](https://www.appliedintuition.com/press-releases/applied-intuition-launches-dana) · [Sacra on Applied](https://sacra.com/research/applied-intuition-at-830m-year/) · [Foretellix + Halos SAFE](https://www.foretellix.com/nvidia-halos/) · [Foretellix physical AI](https://www.foretellix.com/what-is-physical-ai/) · [Foxglove Series B](https://foxglove.dev/blog/foxglove-series-b) · [Nominal](https://techcrunch.com/2026/03/05/hardware-testing-startup-nominal-hits-1b-valuation-raises-155m-in-10-months/) · [Fern](https://linkedin.com/company/fernbot) · [One Robot](https://www.ycombinator.com/companies/one-robot) · [Quilo](https://quilo.fun/) · [Robocurve](https://robocurve.org/blog/seed-raise/) · [Genesis World 1.0](https://roboticsandautomationnews.com/2026/06/04/genesis-ai-launches-simulation-platform-to-accelerate-robotics-development/102243/)

Standards and regulation: [ISO/CD 25785-1](https://www.iso.org/standard/91469.html) · [Embodied Wire humanoid standards](https://embodiedwire.com/humanoid-safety-standards) · [TÜV Rheinland ISO 10218:2025 update](https://www.tuv.com/landingpage/en/robotics/main/standard-update-alert/) · [A3 2026 standards update](https://www.automate.org/robotics/blogs/2026-robot-safety-standards-update-what-manufacturers-and-integrators-need-to-know) · [ANSI/A3 R15.06-2025](https://webstore.ansi.org/standards/ria/ansia3r15062025partspart) · [ANSI/A3 R15.08-3-2026](https://blog.ansi.org/ansi/machinery-safety/robots-artificial-intelligence/ansi-a3-r15-08-3-2026-industrial-mobile-robot/) · [EU Machinery Regulation 2023/1230](https://eur-lex.europa.eu/eli/reg/2023/1230/2023-06-29/eng) · [Jama on EU MR and Digital Omnibus](https://www.jamasoftware.com/blog/eu-machinery-regulation/) · [ASAM virtual homologation / credibility](https://www.asam.net/index.php?eID=dumpFile&f=9476&t=f&token=73d03cb1b64c2f6347e120fb61f36aa5b3b56358)

Certification and NVIDIA: [NVIDIA Halos for Robotics](https://nvidianews.nvidia.com/news/nvidia-announces-halos-for-robotics-the-industrys-first-full-stack-safety-system-for-physical-ai) · [ANAB accreditation](https://www.ansi.org/standards-news/all-news/6-22-26-anab-accredits-nvidia-halos-ai-inspection-lab) · [Halos SAFE architecture](https://docs.nvidia.com/halos-safe/technical-brief/our-architecture) · [TÜV SÜD + Accenture suite](https://newsroom.accenture.com/news/2026/tuv-sud-and-accenture-accelerate-certification-of-physical-ai-in-automated-factories-and-warehouses-with-nvidia-technologies-to-drive-manufacturing-productivity) · [TÜV SÜD + QuantPi](https://www.tuvsud.com/en/newsroom/press-releases/2026/october/quantpi) · [TÜV Rheinland robotics](https://www.tuv.com/landingpage/en/robotics/) · [CE cost/timeline](https://www.logifrontier.com/en/article/ce-certification-automation-equipment-europe-guide)

Market: [IFR service robots 2026](https://ifr.org/ifr-press-releases/news/global-sales-of-professional-service-robots-surge-24-percent) · [IFR executive summary (service)](https://ifr.org/img/worldrobotics/Executive_Summary_WR_2026_-_Service_Robots.pdf) · [Agility S-4 coverage](https://www.therobotreport.com/agility-robotics-reports-18m-revenue-ahead-of-humanoid-spac/) · [Humanoid deployment tracker](https://robottraining.jobs/research/humanoid-robot-deployments) · [L.E.K. humanoid note](https://www.lek.com/sites/default/files/2026-10/humanoid-robotics-assessing-where-value-may-accrue-in-physical-ai-ei.pdf) · [Tracxn US autonomous robotics](https://tracxn.com/d/explore/autonomous-robotics-startups-in-united-states/__SEqpSlK6rkuP_wUCZN7TAQ3GApaYMqml2Gmxr7hdhcU) · [Tracxn US robotics applications](https://tracxn.com/d/explore/robotics-industry-applications-startups-in-united-states/__7a3QI8hJVHPpSTPU6uUNIZvCH0FHRr7Nc9mOuOdZFVQ)

Insurance: [Koop In Bots We Trust 2026](https://www.koop.ai/reports/in-bots-we-trust-report-2026) · [Boop](https://www.trustboop.com/) · [YAS](https://www.yas.io/en/solutions/robotics) · [Rhytor](https://rhytor.com/) · [goodfault](https://goodfault.com/humanoid-insurance)

Safety evidence and incidents: [Figure complaint (N.D. Cal.)](https://storage.courtlistener.com/recap/gov.uscourts.cand.460223/gov.uscourts.cand.460223.1.0.pdf) · [CNBC](https://www.cnbc.com/2025/11/21/figure-ai-sued.html) · [OSHA inspection record](https://www.osha.gov/ords/imis/establishment.inspection_detail?id=1891079.015) · [Warehouse robotics and injuries (SSRN)](https://doi.org/10.2139/ssrn.4389032) · [SOC Amazon injury report](https://thesoc.org/resources/failure-to-deliver-amazon-falls-short-on-safety/) · [Safety-engineer pay](https://synapsescope.com/skills/robot-safety-assurance-and-functional-safety-engineering)

Research: [ChatScene](https://arxiv.org/html/2405.14062v1) · [Txt2Sce](https://arxiv.org/abs/2509.02150) · [LiOScen](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6000024) · [SoVAR](https://arxiv.org/pdf/2409.08081) · [Sim2Real predictivity / SRCC](https://doi.org/10.1109/lra.2020.3013848) · [SIMPLER](https://proceedings.mlr.press/v270/li25c.html) · [Real-to-sim reconstruction effects](https://arxiv.org/html/2610.00731) · [Sim-real correlation for VLA eval](https://arxiv.org/html/2606.10366v1) · [Waymo simulation (2018)](https://www.technologyreview.com/2018/10/10/139862/waymos-cars-drive-10-million-miles-a-day-in-a-perilous-virtual-world/)
