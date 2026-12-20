<!--
author: Green Skills Compass Project Group (TVET Studies)
version: 1.0.0
language: en
narrator: UK English Male
licence: CC BY 4.0

comment: An AI-Supported Guidance Toolkit for TVET Counsellors covering Construction, E-Mobility, and Metalworking.

@onload
console.log("Green Skills Compass Toolkit v1.0 loaded");
@end
-->

# Green Skills Compass: An AI-Supported Guidance Toolkit for TVET Counsellors

**Toolkit Version 1** | *Prepared as a group project for TVET studies* | **Licence:** CC BY 4.0

Welcome to the **Green Skills Compass**, an interactive digital toolkit designed to help Technical and Vocational Education and Training (TVET) counsellors guide learners toward green careers while using Artificial Intelligence (AI) responsibly [0.1.2].

---

## 1. Toolkit at a Glance

| Dimension | Specification |
| :--- | :--- |
| **Core Themes** | Career guidance (main); Greening; Digitalization (AI use); Employment |
| **Primary Target Group** | TVET Guidance Counsellors |
| **Secondary Target Groups** | Teachers/trainers, TVET managers, learners, curriculum developers |
| **Sectors Covered** | Construction (primary); extendable to Automotive (e-mobility) & Metalworking |
| **Tool Types** | Self-assessment tools, checklists/worksheets, labour market data, training modules, case studies, operational guidelines, policy recommendations |
| **Regional Context** | Europe (examples from Germany/Austria dual-system & school-based TVET, adaptable globally) |
| **UN SDGs Addressed** | SDG 4, SDG 8, SDG 9, SDG 12, SDG 13 (optional: SDG 10) |
| **Formats & Licence** | Interactive LiaScript (`.md`) & Word/PDF — Openly licensed under **CC BY** |

---

## 2. The Problem & System Dynamics

### Why This Toolkit Matters

1. **Visibility Gap:** Green jobs are expanding rapidly in skilled trades such as construction, yet learners rarely encounter them during career counselling [0.1.2].
2. **Counsellor Knowledge Gap:** Guidance counsellors frequently lack up-to-date labour market data on emerging green occupations and required green competences [0.1.2].
3. **Unregulated AI Adoption:** Counsellors are beginning to experiment with generative AI tools without clear guardrails regarding algorithmic bias, data privacy, or factual accuracy [0.1.2].
4. **Consequence:** Persistent skills mismatches, low apprenticeship demand in green trades, and unequal access to high-quality career guidance [0.1.2].

> **Unique Value Proposition:** While the [UNESCO-UNEVOC TVETipedia / Toolkit Database](https://unesco.org) provides separate resources on greening TVET and AI in education, **Green Skills Compass** bridges both domains specifically for frontline career guidance practitioners [0.1.2].

---

### Causal Loop Analysis (LOOPY)

Explore the systemic feedback loops driving the problem and our proposed solution (built with [LOOPY](https://ncase.me)) [0.1.2]:

* **The Problem Loop (Vicious Cycle):**
  $$\text{Little green guidance} \rightarrow \text{Low learner awareness} \rightarrow \text{Few green applicants} \rightarrow \text{Shortage of green-skilled workers} \rightarrow \text{Low institutional pressure on schools} \rightarrow \text{Little green guidance}$$
* **The Solution Loop (Virtuous Cycle):**
  $$\text{Toolkit adoption} \rightarrow \text{Higher counsellor green knowledge} \rightarrow \text{Better career guidance} \rightarrow \text{More learners choose green paths} \rightarrow \text{Growing industry demand for green training} \rightarrow \text{Stronger institutional school support}$$

---

### Quantitative System Dynamics Simulation (Insight Maker)

To test the internal behaviour of the Solution Loop over a **36-month period**, a system dynamics simulation was developed in [Insight Maker](https://insightmaker.com) [0.1.4, 0.1.5].

* **3 Main Stocks:** `Counsellor Green Knowledge`, `Green Learners`, `School Support` [0.1.4]
* **4 Flows:** `Knowledge Gain`, `Knowledge Decay`, `New Green Learners`, `Support Growth` [0.1.4]
* **Key Variables:** `Learning speed`, `Forgetting rate`, `Conversion rate`, `Toolkit use`, `Total learners` [0.1.4]

#### Scenario Comparison at Month 36

| Indicator | Scenario A: Without Toolkit (`Switch = 0`) | Scenario B: With Toolkit (`Switch = 1`) | Simulated Effect |
| :--- | :--- | :--- | :--- |
| **Counsellor Green Knowledge** | Approx. `6.7` | Approx. `61` | Overcomes knowledge decay (~9.1x higher) |
| **Green Learners** | Approx. `247` | Approx. `520` | More than doubles green learner participation |
| **School Support** | `20` | Approx. `42` | Triggers institutional backing (~2.1x higher) |

> *Note: These figures represent illustrative model assumptions demonstrating internal system behaviour rather than empirical forecasts [0.1.5].*

!?[Green Skills Compass – Proposed Solution Model](https://insightmaker.com)

---

## 3. Target Users & Learning Outcomes

### Target User Context (Germany / Austria Dual & School-Based TVET)

* **Guidance Counsellors (Primary):** Conduct short 20–30 minute sessions per learner, possess varying levels of digital literacy, and have limited preparation time to research rapidly changing green occupations [0.1.2].
* **Teachers & Trainers:** Integrate green work-process knowledge directly into workshop and classroom instruction [0.1.2].
* **TVET Managers:** Establish institutional guidance policies, resource allocation, and regional employer partnerships [0.1.2].
* **Learners:** Use structured worksheets to evaluate personal interests and plan green trade specialisations [0.1.2].
* **Curriculum Developers:** Use competence profiles to modernize vocational training regulations [0.1.2].

### Counsellor Learning Outcomes

Upon completing this toolkit, a TVET counsellor will be able to:

1. **Identify** at least five green occupations in a target sector along with their core green skills and apprenticeship pathways [0.1.2].
2. **Facilitate** a structured green-skills interest and career-path check during a 20–30 minute learner consultation [0.1.2].
3. **Apply** generative AI responsibly to prepare guidance materials while identifying hallucinations, bias, and privacy risks [0.1.2].
4. **Formulate** a practical institutional action plan to embed green career guidance in their school or training centre [0.1.2].

---

## 4. Pedagogical & Theoretical Foundation

This toolkit is anchored in two established vocational education frameworks [0.1.2]:

### 1. Rauner’s COMET Competence Model
* **Concept:** Vocational competence develops across progressive levels—**functional competence**, **procedural competence**, and **holistic shaping competence** (*Gestaltungskompetenz*)—rooted in real work-process knowledge and sustainable design [0.1.2].
* **Application in Toolkit:** Defines what "green competence" means in daily trade work and structures the skill descriptors inside our Sector Labour Market Fact Sheets [0.1.2].

### 2. Ott’s Complete Action Model (*Vollständige Handlung*)
* **Concept:** Action-oriented vocational learning follows a six-phase cycle: **Inform $\rightarrow$ Plan $\rightarrow$ Decide $\rightarrow$ Carry Out $\rightarrow$ Check $\rightarrow$ Evaluate** [0.1.2].
* **Application in Toolkit:** Structures the learner worksheets and counsellor case exercises so both parties practice authentic, real-world career decision-making [0.1.2].

---

## 5. Practical Toolkit Components

### Component A: Counsellor Green-Guidance Readiness Self-Assessment

Rate your current readiness on a scale from **1 (Not yet)** to **4 (Well established)** before and after using the toolkit:

| Readiness Area | Self-Check Statement | Score (1–4) |
| :--- | :--- | :--- |
| **Sector Knowledge** | I can explain at least 5 green jobs and their training routes in construction/trades. | `[ ___ ]` |
| **Guidance Tools** | I use structured worksheets to explore sustainability interests with learners. | `[ ___ ]` |
| **Responsible AI** | I know how to write effective AI prompts without entering personal learner data. | `[ ___ ]` |
| **Employer Network** | I have up-to-date contacts with local companies offering green apprenticeships. | `[ ___ ]` |

---

### Component B: Labour Market Fact Sheet — Construction Sector

| Green Occupation | Core Green & Technical Skills (COMET-Aligned) | Typical Training Route (DE/AT Context) |
| :--- | :--- | :--- |
| **Solar / Photovoltaic Installer** | Electrical fundamentals, roof safety, energy yield & system planning, grid integration | Electrician (*Elektroniker/in*) or Roofer (*Dachdecker/in*) apprenticeship + PV specialisation [0.1.2] |
| **Heat Pump Technician** | Thermodynamics, heating hydraulics, refrigerant handling, energy efficiency optimization | Heating/Sanitary/HVAC (*Anlagenmechaniker/in SHK*) apprenticeship + certified heat pump training [0.1.2] |
| **Insulation & Energy-Retrofit Specialist** | Building physics, sustainable insulation materials, thermal bridge & moisture control | Masonry/Carpentry/Drywall apprenticeship + building energy retrofit module [0.1.2] |
| **Smart Building Energy Technician** | Building automation, smart metering, load management, energy monitoring | Electronics technician for energy & building technology + smart grid module |
| **Circular Construction & Deconstruction Specialist** | Material lifecycle assessment, selective deconstruction, timber/recycled material reuse | Construction trades apprenticeship + circular resource management certification |

*Extendable Sectors:*
* **Automotive (E-Mobility):** High-voltage battery diagnostics, charging infrastructure installation, electric drivetrain maintenance [0.1.2].
* **Metalworking:** Lightweight structural fabrication, wind turbine component manufacturing, energy-efficient CNC machining [0.1.2].

---

### Component C: Learner Worksheet — Green Career Path Planner (Ott Cycle)

Designed for a **20–30 minute counselling session** [0.1.2]:

1. **Inform:** Which climate or sustainability challenges in your trade interest you most (e.g., renewable energy, saving resources, renovating old buildings)?
2. **Plan:** Select **two** green specialisations from the Fact Sheet and list the apprenticeship or further training steps required [0.1.2].
3. **Decide:** Compare both options with your counsellor (work environment, physical demands, local training companies) and choose a preferred path.
4. **Carry Out:** Identify one concrete next step this week (e.g., booking a trial workshop day, researching a local green employer).
5. **Check:** Review whether your chosen company offers certified green training modules.
6. **Evaluate:** Reflect after your trial day or application—does this green specialisation match your strengths?

---

### Component D: Training Module — Using AI Responsibly in Career Guidance

#### Good Prompt Template for Counsellors
> *"Act as a vocational career advisor in [Germany/Austria]. List 3 emerging green tasks for a second-year [construction/HVAC] apprentice, including required technical skills and typical workplace tools. Present the answer in simple language for a 17-year-old learner."*

#### Four Rules for Safe AI Use
* **Data Protection (GDPR):** **Never** enter names, birthdates, grades, health details, or identifiable learner notes into public AI tools [0.1.2].
* **Verify Accuracy:** Always cross-check AI-generated training regulations and job titles against official national databases (e.g., BIBB, AMS, or chambers of crafts) [0.1.2].
* **Watch for Bias:** Check whether AI outputs reinforce gender stereotypes in technical trades or overlook inclusive pathways [0.1.2].
* **Human-in-the-Loop:** AI generates drafts and ideas; the professional counsellor makes every final recommendation [0.1.2].

---

### Component E: Human Approval Checklist ("AI Suggests, Counsellor Decides")

Before sharing any AI-assisted information with a learner, verify every box [0.1.2]:

- [ ] **Privacy Check:** Zero personal or identifiable learner data was entered into the AI prompt [0.1.2].
- [ ] **Factual Check:** Job titles, apprenticeship durations, and certifications match official national TVET standards.
- [ ] **Bias & Inclusion Check:** Language is inclusive, gender-neutral, and accessible to learners of all backgrounds.
- [ ] **Contextual Fit:** Recommendations match local labour market realities and the learner's individual goals.
- [ ] **Professional Sign-Off:** I have reviewed, adapted, and approved this guidance as a qualified counsellor [0.1.2].

---

### Component F: Practice Case Studies

#### Case Study 1: Construction Apprentice Choosing a Specialisation
* **Profile:** Lukas (18), second-year general building construction apprentice, unsure whether to stay in standard residential building or specialise in solar/energy retrofitting [0.1.2].
* **Counselling Intervention (25 mins):** The counsellor uses the **Construction Fact Sheet** and **Learner Worksheet** to compare standard masonry with **Insulation & Energy-Retrofit** and **Solar Installation** [0.1.2]. Together, they use an anonymized AI prompt to generate questions for Lukas's training supervisor about upcoming retrofit projects.
* **Outcome:** Lukas requests a rotation into his company's roof and thermal insulation team and enrolls in a certified energy-efficiency module [0.1.2].

#### Case Study 2: Metalworking Apprentice Transitioning to Renewable Infrastructure
* **Profile:** Amina (19), precision metalworking apprentice interested in climate action [0.1.2] but unaware of green careers in her trade.
* **Counselling Intervention:** The counsellor highlights wind turbine component fabrication and heat-exchanger manufacturing, connecting her with a regional green-tech employer network.
* **Outcome:** Amina completes her final apprenticeship project on sustainable material-saving CNC milling.

---

### Component G: Guidelines for TVET Managers & Policy Recommendations

#### Operational Guidelines for TVET Managers
1. **Allocate Prep Time:** Recognize green labour market research as part of counsellor workload [0.1.2].
2. **Establish Institutional AI Rules:** Adopt the *Human Approval Checklist* as school-wide standard practice [0.1.2].
3. **Connect Counsellors & Trade Teachers:** Hold semesterly exchange meetings between guidance staff and workshop trainers [0.1.2].
4. **Build Green Employer Partnerships:** Invite local solar, HVAC, and retrofit companies to school career days [0.1.2].

#### Policy Recommendations
* Integrate **green career guidance competences** into initial and continuing training for TVET counsellors [0.1.2].
* Fund regularly updated, open-access **regional green labour market dashboards** linked to vocational training pathways [0.1.2].
* Establish clear **ethical AI governance standards** for public educational and career guidance institutions [0.1.2].

---

## 6. UN Sustainable Development Goals (SDGs) Alignment

| UN SDG | Toolkit Contribution |
| :--- | :--- |
| **SDG 4: Quality Education** | Enhances counsellor professional development and equitable career guidance quality [0.1.2]. |
| **SDG 8: Decent Work & Economic Growth** | Connects young people with future-proof, skilled green employment opportunities [0.1.2]. |
| **SDG 9: Industry, Innovation & Infrastructure** | Supports sustainable building innovation alongside ethical digitalization (AI) [0.1.2]. |
| **SDG 12: Responsible Consumption & Production** | Promotes circular construction, energy efficiency, and resource-saving trade practices [0.1.2]. |
| **SDG 13: Climate Action** | Accelerates the workforce transition required to meet climate and energy targets [0.1.2]. |
| **SDG 10: Reduced Inequalities** *(Optional)* | Ensures all learners—regardless of background or digital literacy—access clear green career pathways [0.1.2]. |

---

## 7. Interactive Self-Check Quiz

Test your understanding of the **Green Skills Compass** principles [0.1.2]:

### Question 1: Core Principle of AI Use
What is the golden rule for using AI tools within the Green Skills Compass toolkit?

- [( )] Let AI automatically assign learners to green apprenticeships based on their grades.
- [(X)] AI suggests information and drafts, while the human counsellor verifies accuracy and makes the final decision [0.1.2].
- [( )] Enter full learner profiles into public chatbots to get personalized psychological assessments [0.1.2].
[[?]] Review Section 4 (Goal of the Toolkit) and Component E (Human Approval Checklist).
***
**Correct!** The toolkit follows a strict human-in-the-loop principle: AI supports preparation, but the counsellor verifies outputs, protects learner privacy, and makes all guidance decisions [0.1.2].
***

### Question 2: Pedagogical Frameworks
Which two theoretical models underpin the competence descriptions and learner worksheets in this toolkit?

- [( )] Bloom’s Taxonomy and Maslow’s Hierarchy of Needs
- [(X)] Rauner’s COMET competence model and Ott’s complete action cycle [0.1.2]
- [( )] Kolb’s Experiential Learning and Kirkpatrick’s Evaluation Model
[[?]] Check Section 4 (Pedagogical & Theoretical Foundation).
***
**Correct!** Rauner’s COMET model defines holistic green trade competences, while Ott’s complete action cycle (*inform, plan, decide, carry out, check, evaluate*) structures the worksheets [0.1.2].
***

### Question 3: System Dynamics Simulation
In the 36-month Insight Maker simulation, what happens when the **Toolkit Switch** is set to `1` (With Toolkit) compared to `0` (Without Toolkit)?

- [( )] Counsellor knowledge decays to near zero while learner numbers remain unchanged.
- [(X)] Counsellor green knowledge rises to ~61, green learner participation more than doubles (~520), and school support increases (~42) [0.1.5].
- [( )] School support decreases because AI replaces guidance counsellors.
[[?]] Review the Scenario Comparison table in Section 2.
***
**Correct!** Activating the toolkit overcomes knowledge decay and triggers the reinforcing Solution Loop across counsellors, learners, and school leadership [0.1.2, 0.1.4, 0.1.5].
***

### Question 4: Data Protection
Which of the following is safe to include in a prompt to a public generative AI tool?

- [( )] A learner's full name, age, and home address
- [( )] A scanned copy of a learner's school report card
- [(X)] An anonymized request asking for typical skills needed by a heat pump technician in Austria [0.1.2]
[[?]] Review Component D (Four Rules for Safe AI Use).
***
**Correct!** Never enter personally identifiable learner data into public AI systems; keep prompts focused on general occupational tasks and sector requirements [0.1.2].
***

---

## 8. Glossary, Evaluation & References

### Key Terms Glossary
* **Green Skills:** Technical knowledge, abilities, values, and attitudes needed to live in, develop, and support a sustainable and resource-efficient society.
* **Holistic Shaping Competence (*Gestaltungskompetenz*):** The ability to actively design and shape work processes in socially, economically, and environmentally sustainable ways (Rauner) [0.1.2].
* **Human-in-the-Loop:** An AI governance approach ensuring human professionals maintain oversight, verification, and final decision-making authority [0.1.2].
* **System Dynamics:** A modeling approach using stocks, flows, and feedback loops to understand how complex systems change over time [0.1.4, 0.1.5].

### Counsellor Feedback & Evaluation (Version 1 $\rightarrow$ Version 2)
After piloting this toolkit in a counselling session, please note your feedback to help improve Version 2 [0.1.2]:
1. Which tool (Fact Sheet, Worksheet, AI Prompt Guide) was most helpful in your 20–30 minute session [0.1.2]?
2. Which sector fact sheet should be developed next (e.g., e-mobility, metalworking, agriculture, hospitality) [0.1.2]?
3. What technical or institutional barriers did you encounter?

### References & Credits
* **UNESCO-UNEVOC:** *TVETipedia Glossary & Greening TVET / AI Toolkits Database* (https://unesco.org) [0.1.2]
* **Rauner, F.:** *COMET Competence Diagnostics and Development in Vocational Education and Training* (Springer) [0.1.2]
* **Ott, B.:** *Grundlagen des beruflichen Lernens und Lehrens* (Complete Action Model / *Vollständige Handlung*) [0.1.2]
* **System Dynamics Model:** *Green Skills Compass – Proposed Solution Model* (Insight Maker: https://insightmaker.com) [0.1.5]
* **Causal Loop Diagram:** *LOOPY Thinking Tool* (https://ncase.me) [0.1.2]
* **Project Management & Licensing:** Developed via Agile-Lite Sprints (Miro Kanban Workflow); released under **Creative Commons Attribution (CC BY 4.0)** [0.1.2].
