# Foretell: EF investor question prep

Items in [brackets] need your real numbers or details before use.

---

## Our spike: Market (why now), backed by a product insight

**Why now.** Three things are hitting at once:
1. Robots now run on AI models that get retrained every week, and every update can change how they behave near people.
2. From January 2027, the EU Machinery Regulation requires an outside certifier to check AI that performs safety functions.
3. Humanoids are arriving, and they can't be made safe the old way (cut the power), because they fall.

**Product insight.** Nobody knows when a simulation result can be trusted. We measure it, so teams can test in simulation with confidence and only use real robots where they have to.

**Team.** A robotics autonomy engineer (Cornell, ROS 2 and lidar) plus an exited founder who built AI evaluation pipelines alongside Google Gemini's research lead.

---

# OPENING QUESTIONS

### "So, tell me what you're up to?"

Foretell is the safety layer for every robot software release. Robot companies now ship code and retrain AI models every week, but checking whether a change made the robot less safe around people is still done by hand, on real robots, often by one part-time safety engineer.

We run an automatic safety check on every code change. Our AI agent writes safety tests from past incidents and safety standards. We replay real robot recordings, run simulations, tell the team whether the simulation can be trusted, and send it to real hardware only when it can't. Every release gets a safety record that certifiers and insurers can use, so teams ship faster and get certified faster.

Chris lived this on Cornell's autonomous robot team: AI helped him write code fast, but every change still had to be tested by hand. Robots working near people are where that gap can hurt someone.

### "How can I help?"

- Introductions to CTOs and heads of safety at mobile robot and humanoid companies
- Introductions to certifiers (TÜV SÜD, UL, CertX, exida) and robot insurers (Koop)
- Feedback on our first paid pilot terms

---

# PRODUCT-RELATED QUESTIONS

## Problem / Solution

### What problem are you solving?

Robot companies can't tell quickly and reliably whether a software update made their robot less safe around people.

1. **Manual testing is the bottleneck.** Teams spend significant engineering hours testing every new model on real robots before it replaces the old one.
2. **Certification can't keep up.** It takes 8–20 weeks and €20–80K, and goes out of date with the next software change.
3. **Everyone now asks for proof.** Customers, insurers and, from January 2027, EU regulators want evidence that each release is safe.

### How do customers currently solve this problem?

- **Real-robot testing by hand.** An engineer runs the robot through a set of situations for hours or days before each release. A robotics engineer told us it takes many man-hours before a new version is safe enough to replace the old one.
- **Gut feel.** A humanoid company's job post says judging whether a change made the robot better is "still too often an engineer's opinion after a few runs."
- **A few simulation runs nobody fully trusts.** Most teams run benchmarks but can't say whether the simulator matched reality.
- **Consultants and spreadsheets for certification.** Evidence is rebuilt by hand for every certification project.
- **In-house scripts or general test tools** (like SignalFlag) that run tests but don't decide what a safety test is.

### What is the one main piece of value?

**We tell a robot team, on every code change, whether the robot is still safe around people, and prove it to the people who ask.**

### Why is it 10x better than what exists?

| Today | With Foretell |
|---|---|
| Hours to days of real-robot testing per release | Minutes, automatically, on every code change |
| A handful of hand-picked test situations | Thousands of variations written by our agent from incidents and standards |
| "It looked fine after a few runs" | Repeated runs with statistics that separate real regressions from noise |
| Simulation results nobody trusts | A measured trust score for each type of scenario |
| Certification evidence rebuilt by hand for each project | Evidence built up automatically with every release |

## Product

### Can you give me a demo?

Yes. Our first version is live. The demo:
1. An engineer opens a code change that raises the robot's top speed.
2. Foretell automatically picks the affected safety tests, like stopping distance, a person crossing, or a blind corner.
3. It replays real robot recordings and runs simulated variations.
4. A check appears on the code change: "Stopping distance got worse: 1.1 m → 1.6 m, above the 1.4 m limit. Simulation trusted for this scenario. Blocked."
5. The safety record updates, mapped to the relevant standard requirement.

[Adjust to what v1 shows today.]

### Talk me through the product roadmap.

| When | What we ship |
|---|---|
| **Now (v1)** | Log replay on every code change, with a safety check in GitHub |
| **Next 3 months** | Scenario agent (incidents and logs into safety tests), standards mapping, statistical checks (real failure or noise) |
| **3–6 months** | Simulation integration (Isaac Sim first, then MuJoCo or the customer's own) and sim trust scores |
| **6–12 months** | Hardware testing protocol, signed and tamper-proof release records, first certifier pilot |
| **12–18 months** | Per-site safety checks, insurer data partnership, humanoid-specific scenarios (falls, balance) |

### What IP does the company have?

- **Sim trust data:** where simulation matches real robots, by scenario type. It builds with every hardware run, and nobody else collects it across companies.
- **Safety scenario library:** tests that get better as engineers approve, edit and reject them, and as real failures come in.
- **Standards mapping:** each test linked to the requirement it proves (ISO 3691-4, ISO 10218, ANSI/A3 R15.08).
- **Statistical engine:** decides when a regression is real.
- We may file a provisional patent on the sim trust method. Our real protection is data and workflow, not patents.

## Customers and channels

### Who is the user? Who is the customer?

- **User:** robotics engineers, who see our check on every code change.
- **Customer (pays):** the CTO or VP of Engineering at smaller companies; the head of safety or engineering at larger ones.
- **Beachhead:** mobile robot companies with 20–500 robots near people in warehouses, factories and hospitals, in the US and Germany, that are getting certified or being asked for safety proof.

### Are they actively looking for a solution?

The ones with a trigger are: a recent incident, an EU launch, a certification project, or a customer or insurer asking for safety proof. CTOs we've spoken to said manual real-robot testing is a real pain, and that a trustworthy way to automate it would save a lot of time.

### What else are they using or considering?

Manual testing, in-house scripts, general test tools (SignalFlag), simulation platforms (Antioch), safety simulation labs (SafeWorld), and safety consultants for certification.

### Who is the buyer? What is their budget?

- **Small companies:** the CTO decides. Budget comes from engineering tools and certification spend.
- **Larger companies:** the head of safety or VP of Engineering, often with compliance involved.
- **Budget we replace or reduce:** €20–80K per certification project, part of a $200–400K safety engineer's time, and engineer hours spent on real-robot testing.

### Other stakeholders and their motivations

| Stakeholder | What they want |
|---|---|
| Engineers | Fast feedback, no noisy tests |
| Safety engineer | Less manual testing and paperwork |
| Sales team | Safety proof to close warehouse and factory customers |
| CFO | Lower insurance premiums, cheaper certification |
| Customers (warehouse operators) | Proof of safety for every change after deployment (required under ANSI/A3 R15.08-3) |
| Certifiers | Evidence they can trust, per requirement |
| Insurers | Visibility into safety before pricing a policy |

### Where does this sit on their priority list?

Near the top whenever there's a trigger: an incident, certification, an EU launch, or a big customer asking for proof. Without proof of safety, they can't sell into large warehouses and factories.

### Procurement process?

- **Small companies:** 2–6 weeks; the CTO signs.
- **Mid-sized:** 2–4 months, with a security review.
- **How we speed it up:** a paid pilot ($15–25K, results in 30 days), running in the customer's own cloud so logs never leave, and a security pack (SOC 2 later).

### How will you reach customers?

1. **Founder-led sales** to CTOs of robot companies; our first pilot (Tuesday Labs) came this way.
2. **Safety consultants and certifiers** as a channel, since they work with many robot companies.
3. **Insurers** like Koop, who can refer customers that need to show safety.
4. **Robotics community:** ROSCon, Automate, ProMat, IROS, and A3 membership.
5. **An open-source log replay tool** that brings engineers to the product.

### How do you keep customers?

- We run on every code change, so we become part of daily engineering.
- The safety record history goes to certifiers and insurers, so switching means rebuilding that history.
- Sim trust is calibrated to each customer's robot, and gets more accurate over time.
- The scenario library grows with their incidents.

### CAC and LTV? (estimates)

- **CAC:** about $10–15K (founder time, travel, pilot effort), largely covered by the $15–25K pilot fee.
- **Contract value:** ~$295K a year for a customer with 200 warehouse robots ($55K platform fee + $100 per robot per month), growing as their fleet grows.
- **Gross margin:** ~75–85%.
- **LTV:** ~$1M+ over 5 years for that customer, before fleet growth.
- **LTV:CAC:** well above 10x. Even with a much higher CAC for larger customers, it stays strong.

## Traction

### What traction do you have?

- **Product:** first version live
- **Pilot:** Tuesday Labs is interested in a pilot, and we're closing it now
- **Thesis validated with CTOs of robotics companies and safety experts:**
  - Manual testing is the bottleneck: significant engineering hours on real robots before each new model replaces the old one
  - Trusted simulation is the unlock: certifiers won't accept simulation results without proof they match reality
  - Certification is worth paying for, especially for legged robots and humanoids

### Who's signed up? Who's paying? Conversion rate?

[Tuesday Labs pilot status.] We're [15 days] in. Our goal is to convert pilots into annual contracts within 30–60 days.

### Engagement?

Our product runs on every code change, so active teams use it several times a day. We'll track checks run per week, the share of code changes checked, and how often a blocked change gets fixed.

### Other traction proxies?

- [Number] CTO conversations, [number] certifier and safety consultant conversations
- [Any letters of intent, advisors, accelerator or grant]

---

# MARKET-RELATED QUESTIONS

## Commercials

### What is your profit margin?

Target gross margin is 75–85%. Log replay is cheap. Simulation compute is metered, and charged as usage above an included amount. Sim trust scores cut compute over time, because we skip simulations we know aren't needed.

### What are your unit economics?

- **Pilot:** $15–25K, 30 days
- **Annual contract:** $55K platform fee + a per-robot fee, tiered by robot risk + per-site fees

| Robot class | Examples | Per robot per month |
|---|---|---|
| Low risk | Cleaning, delivery, small mobile robots | $50 |
| Core | Warehouse robots in mixed traffic | $100 |
| High risk | Autonomous forklifts, mobile manipulators | $200 |
| Highest risk | Humanoids | $400 |

- **Why $100 for our core customers:** it's about 3% of a $40K warehouse robot's price per year. Teams already pay $250–500 per robot per month for fleet software (Formant, InOrbit), and insurance savings alone could roughly cover it.
- **Average per robot:** ~$100 today (mostly warehouse robots), rising to ~$150 by 2030 as forklifts, manipulators and humanoids grow.
- **Example customer with 200 warehouse robots:** $55K + (200 × $100 × 12 = $240K) = **$295K a year**
- **CAC:** ~$10–15K; payback within the first contract

### What is your TAM? Is it growing?

**Bottom-up:**
- **2030:** 4.2M mobile robots in use (Interact Analysis) × ~$150 per robot per month ≈ **$7.6B a year**
- **2035:** 15M+ robots, including 13M humanoids (Morgan Stanley) × ~$150 ≈ **$27B a year** (conservative, since humanoids sit in the $400 tier)
- **Insurance upside:** commissions of ~$250–630M a year by 2030, growing to ~$2.5–3.8B a year as an MGA

It's growing fast: professional service robot sales grew 24% in 2025 (IFR), and Brain Corp's deployments grew 68% in a year.

**Path to revenue:**
- **$1M:** 18 customers × $55K a year. We start with paid pilots ($15–25K) for robot companies in the US and Germany, turning their last 10 incidents into a working safety check in 30 days, then convert them to annual subscriptions.
- **$100M:** 150 customers × $55K platform fee ($8M) + 50,000 robots × ~$150 a month ($90M) + per-site checks (~$3M). That's about 1% of the robots expected by 2030.
  - 10 large fleets × 2,500 robots = 25,000
  - 40 mid-size fleets × 450 robots = 18,000
  - 100 small fleets × 70 robots = 7,000
  - Fleets this size already exist: Brain Corp runs 50,000+ robots, Locus 22,000+. Revenue grows with customers' fleets, without selling again.
- **$1B:** our safety record becomes the standard. Once certifiers and insurers accept it, every robot near people needs one, like a car inspection. Then every robot pays a fee, every site pays for validation, and insurance adds a new line: first selling our data to insurers, then their policies, then pricing the risk ourselves, the way Coalition did in cyber.

**If asked "why $150 when today's customers run warehouse robots?":** $100 is the price today. Pricing is tiered by robot risk, and the average rises to about $150 as forklifts, manipulators and humanoids grow.

### Revenue over the next 18 months?

Target: Tuesday Labs plus 5–8 paid pilots, converting 4–6 into annual contracts. Early customers run smaller fleets (~50 robots), so each contract is about $55K + (50 × $100 × 12) ≈ $115K a year. That gives **~$500–700K in annual recurring revenue by month 18**, plus ~$100–150K of pilot revenue. [Adjust to your plan.]

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| **Certifiers don't accept our evidence** | The product is useful to engineers even without certification (faster releases, fewer bugs). We run certifier pilots early to find which requirements they accept. |
| **Simulation doesn't match reality** | That's why we measure sim trust per scenario type and send untrusted cases to real hardware. |
| **Well-funded competitors** (SafeWorld $12M, Antioch $40M, SignalFlag $10M) | We win where they aren't: inside engineering, on every code change, starting from logs on day one, with statistics, sim trust and standards mapping. We can run on top of their tools. |
| **Customers won't share logs** | We run in the customer's own cloud or on their servers, so data never leaves. |
| **Slow sales cycles** | Paid 30-day pilots with clear results, and targeting teams with an urgent trigger. |
| **Robot adoption slower than forecast** | Per-robot pricing means we grow with them, but our $100M plan needs only about 1% of the robots expected by 2030. |

### Regulatory risks?

Standards are still changing: the humanoid standard ISO 25785-1 is a draft, and the EU Machinery Regulation starts January 2027. This mostly helps us, because companies need help keeping up. We map each new standard once for every customer, instead of each company doing it alone.

### Product liability risks?

- **Risk:** a release we passed is later involved in an incident.
- **Mitigation:**
  - We provide test evidence, not certification. The robot maker stays responsible for its product, which is standard for testing tools.
  - Our contracts limit liability.
  - We carry professional liability (errors and omissions) insurance.
  - Our record shows exactly what was tested and how confident the result was, which protects both us and the customer.

## Competitors

### Three most relevant competitors and why we're better

1. **SafeWorld** ($12.2M seed): a safety simulation lab with lifelike human models, sold to safety leaders, focused on testing with reactive humans. **We** run in engineering on every code change, start from logs on day one, and tell you when the simulation can be trusted.
2. **SignalFlag** ($10.3M seed): test infrastructure that runs whatever tests you write, and charges for compute. **We** decide what a safety test is, whether a result is real or noise, and whether the sim can be trusted. We get paid for safety outcomes, and can run on top of them.
3. **Antioch** ($40.5M): calibrated digital twins on their own cloud simulator, mainly for sensors and perception. **We** work with any simulator, need no simulator setup in week one, and focus on safety around people.

### What distinguishes you, and how defensible is it?

**We know when simulation can be trusted, for each type of scenario.** Every hardware run teaches us whether the simulator got it right. Across many customers, this becomes data nobody else has. It saves compute, and it's what certifiers need to trust simulation evidence.

On top of that: tests that get better with every customer, release records that are hard to rip out once sent to certifiers and insurers, and the chance to become the standard format.

### Why won't larger players copy you?

- **NVIDIA:** its safety work (Halos) covers NVIDIA's own stack. Customers want a neutral tester that works with any hardware and simulator.
- **Certifiers (TÜV, UL):** they must stay independent, so they can't build the tool they then certify against. They'd rather accept our evidence.
- **Applied Intuition and Foretellix:** focused on cars and large enterprises. Robots near people are a small market for them today.
- **Robot companies themselves:** small teams want to ship robots, not build safety infrastructure. They can't get cross-company data, and a third party is more credible to certifiers and insurers.

---

# TEAM-RELATED QUESTIONS

## Vision

### Why did you found this business?

Chris lived the problem on Cornell's autonomous robot team: AI helped him write code fast, but every change still had to be tested by hand, first in simulation, then on the robot. Granth saw at AmpUp that AI systems only became reliable once testing was automated. Robots working near people have the same gap, and there a missed bug can hurt someone.

### What's the grand vision?

Every robot that works near people ships with a live safety record, the way every car has an inspection certificate and every company has a credit score. Certifiers, insurers and customers trust it, and use it to approve, insure and buy robots. Over time we use that data to price robot risk ourselves, the way Coalition did in cyber insurance.

### How does this change the future?

Robots get safer with every release, not just at certification time. Robot companies ship faster because safety stops being a bottleneck. Workers can trust the robots next to them, and robots get deployed into many more places.

## Team

### Who are you?

- **Granth Jain (CEO):** BITS Pilani. Exited founder: scaled SpeechBuddy to 11K users before it was acquired. As founding engineer at AmpUp.ai, built production AI systems and evaluation pipelines alongside Google Gemini's research lead.
- **Chris Zhang (CTO):** Cornell CS. Built ROS 2 and lidar autonomy software on Cornell Nexus, backend systems for hyperscale cloud providers at IBM, and a multi-agent system that automates AI model compression.

### How did you meet?

We were introduced by a mutual connection six months ago, explored several ideas together, and started Foretell [15 days] ago when we saw the same testing gap from both sides: robotics and AI evaluation.

### Roles?

- **Granth (CEO):** customers and sales, certifier and insurer partnerships, fundraising, product direction
- **Chris (CTO):** product and engineering: the robotics stack, simulation, replay and infrastructure

### Where do you disagree?

[Use a real example. A common one for this idea: how early to lead with certification versus pure engineering value. One of you wants to prove certifier acceptance first; the other wants to win engineers with replay and fast feedback first. We resolved it by leading with engineering value and running certifier pilots in parallel.]

### Why are you the best team?

Robots near people need both robotics and automated AI testing. Chris built robot autonomy software and felt the manual testing pain. Granth built AI evaluation pipelines at production scale, and has already built and sold a company.

### Who do you need to hire?

1. **Robot safety engineer** with functional safety and certification experience (ISO 13849, ISO 3691-4), to give the standards mapping credibility with certifiers
2. **Simulation engineer** (Isaac Sim, MuJoCo), to build sim trust measurement
3. Later: a founding sales lead for robot companies in the US and Germany
