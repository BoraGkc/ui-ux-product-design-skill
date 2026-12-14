# Enterprise Systems and Delivery Case Study Lessons

Use this reference when a UI/UX task involves enterprise healthcare platforms, insurance claims or recovery workflows, complex internal tools, design-system governance, pattern libraries, agile UX delivery, design slicing and handoff, AI-assisted product creation, reflective or anonymous social products, AI wellbeing and journaling products, safety-by-design, lean UX measurement, or AI accessibility strategy.

Source creator: [Nate Bauer](https://nabauer.com/). Original pages remain authoritative for project roles and collaborators.

Sources:

- Centene recovery platform: https://nabauer.com/work/centene-recovery-platform
- Designing systems at scale: https://nabauer.com/work/designing-systems-at-scale
- Paper Boats (replaces Daily Noodle; the old URL redirects here): https://nabauer.com/work/paper-boats
- Daily Noodle (archived; now redirects to Paper Boats): https://nabauer.com/work/daily-noodle
- AI will revolutionize accessibility: https://nabauer.com/articles/ai-will-revolutionize-accessibility
- How UX fits in an agile framework: https://nabauer.com/articles/how-ux-fits-in-an-agile-framework
- Why build design systems: https://nabauer.com/articles/why-build-design-systems
- Slicing: https://nabauer.com/articles/slicing
- Lean UX, from canvas to iteration: https://nabauer.com/lean-ux

## Contents

- How to use these case studies
- Case 1: Centene recovery platform
- Case 2: K-T design system
- Case 3: Paper Boats
- Case 4: Daily Noodle (archived)
- Article lessons: AI accessibility, agile UX, design systems, slicing, lean UX
- Combined heuristics

## How to use these case studies

Use these as references for product operating model, enterprise complexity, and delivery structure. The strongest shared pattern is that product quality comes from aligning the team, reducing ambiguity, and making each increment understandable to users, stakeholders, designers, and developers.

Inspect visuals that show:

- Product canvas artifacts, team-role diagrams, dual-track agile cadence, and hypothesis prioritization.
- Claims dashboard, claim detail, audit log, saved filter setups, status pills, batch actions, and modal behavior.
- K-T atomic architecture, token/atom/molecule/organism model, naming conventions, governance model, maturity graph, and pattern library examples.
- Paper Boats lake scene, one-way letter flow, sheets over the lake, mobile postcard writing card, and privacy architecture.
- Slicing diagrams with numbered annotations, color-coded status, slice descriptions, approval states, and page naming.

Skip portfolio cover styling unless the task is specifically about case-study presentation.

## Case 1: Centene recovery platform

Source: https://nabauer.com/work/centene-recovery-platform

### Core lesson

Enterprise healthcare tools need alignment before interface polish. The Centene recovery platform started with a broken claims recovery process, then used product canvas alignment, dual-track agile, hypothesis prioritization, and design slices to evolve across many tested iterations.

### Design moves to reuse

- Start complex enterprise work with a shared product canvas: problem, business goals, users, user needs, questions, and success metrics.
- Make strategic focus explicit. Choose the narrow outcome that can create value quickly instead of trying to solve the entire system at once.
- Use hypothesis prioritization to connect user needs, proposed features, value, effort, and expected outcomes.
- Prefer a proven, data-heavy design system (PrimeReact here) when constraints include legal, maintenance, tech stack, and heavy data manipulation.
- In regulated enterprise work, slices can use high-fidelity mockups instead of wireframes. Keep outcome roadmaps separate from feature roadmaps for stakeholders.
- Keep high-volume analyst work centered on tables, filters, sorting, batch actions, status, history, comments, deadlines, and saved setups.
- Give records a small, fixed status set (Approved, Denied, On Hold, Pending here) and reveal stage detail on hover instead of adding more states.
- Put a visible deadline timer in the record header when work has a lookback or recovery window.
- Show prior comments in the record view so handoffs between analysts, managers, vendors, and health plans carry context.
- Let users name and reload saved filter sets, and keep a protected Default that cannot be overwritten.
- Preserve context for complex review work: use modals, audit logs, and detail views without making analysts lose their place in the queue.
- Track team health and delivery momentum in addition to user outcomes.

### Visuals worth inspecting

- Product canvas problem, goals, team, and user-needs boards.
- Dual-track agile and waterfall/agile timeline.
- Hypothesis prioritization board.
- Full design slice documentation.
- Analyst claims dashboard, claim detail page, audit log, and saved filters.
- Status pills, batch actions, confirmation modals, date picker, and processing modal.

### Red flags to catch

- Enterprise teams jump into screens before agreeing on the problem, users, success metrics, and current unknowns.
- A platform replaces a legacy tool but preserves the same manual prioritization, spreadsheets, or email handoffs.
- Users can act on a record but cannot see its history, current state, deadline, or reason for being in that state.
- Stakeholders cannot tell what has shipped, what is next, or what hypothesis each increment is testing.

Evidence on the page: about two years in, +34% claim processing speed, -62% data errors, and -17% reimbursement challenges, across 182 hypotheses tested, 31 iterations, and 64 usability tests. No baselines are given, so treat these as directional.

## Case 2: K-T design system

Source: https://nabauer.com/work/designing-systems-at-scale

### Core lesson

Enterprise design systems are alignment systems before they are component libraries. K-T responded to fragmented embedded teams by defining constraints, foundations, naming, governance, maturity, and a pattern layer above components.

### Design moves to reuse

- Use a design-system framework as a starting point, then adapt it to the organization's culture, constraints, tech stack, legal needs, accessibility expectations, and governance model.
- Audit real products before declaring core components; promote only repeated cross-product needs into the system.
- Separate core system primitives from one-off templates and product-specific patterns.
- Add tokens below atomic design so color, typography, spacing, shape, motion, grid, theming, and iconography scale predictably.
- Define naming conventions that work for both design and development, such as component, variant, action, size, type, and state.
- Document what each component is, when to use it, its visual examples, states, properties, and variants.
- Create a governance model so the system can evolve without depending on tribal knowledge.
- Measure design-system maturity and stay at the lowest maturity level that does not block progress.
- Keep templates and product-specific pages in a separate shared library outside the atomic core.
- Plan adoption as its own phase: training, workshops, office hours, adoption tracking, and a maintenance plan.

### Visuals worth inspecting

- Hybrid product-team structure and fragmentation problem.
- Federated-to-centralized system comparison.
- Design System in 90 Days adaptation and constraints list.
- Atomic model with tokens.
- Naming convention examples and definitions.
- 31 core components, documentation pages, governance model, pattern structure, maturity graph, and pattern examples.

### Red flags to catch

- Teams call a component library a design system before documenting purpose, usage, governance, and contribution rules.
- Designers solve the same problem in parallel because embedded team autonomy lacks a shared system.
- Product-specific templates enter the core design system too early.
- The system grows in maturity, complexity, or maintenance cost before the organization needs it.
- The system ships without an adoption plan and teams keep building their own components.

Evidence on the page: at one year, MVP delivery about 3x faster (roughly six weeks down to two), about 30% less average UI build time, and 200+ design hours saved a year.

## Case 3: Paper Boats

Source: https://nabauer.com/work/paper-boats

### Core lesson

People may want to be read more than they want to be reflected back. Paper Boats replaced an AI-reflection journaling predecessor with one human exchange: a daily shared question, answers floating as boats, and strangers able to send a single one-way letter. Safety is designed into the product's shape and enforced in the data layer, not moderated afterwards.

### Design moves to reuse

- Solve habit retention by changing product shape: one shared daily question, a tiny loop, and a reset each day instead of an endless feed.
- Design safety into the structure: one-way letters with no threads, no counts, names, or rankings, and answers that cannot be edited or deleted.
- Keep engagement mechanics only if they serve the core promise. Likes and follows were built here, then removed.
- Enforce privacy promises in the database (row-level security, views that never select the sender, narrow server functions), then test each promise from outside through the public guest path.
- Give writers minimal, content-free feedback, such as a signal that a letter was opened, so they feel acknowledged without exposing anyone.
- Block input at length limits instead of truncating it silently.
- Keep ambient scenery from looking like content or signal; decoration should never compete with people.
- Hold prompt banks to a quality bar: each question must invite a reply with a real purpose, not just praise.
- Let users experience value before signup; guests can write first.
- Use AI to build the product without putting it in the product when it does not serve the user's job.
- Validate honestly: state the open hypothesis, instrument for it, and do not invent numbers.

### Visuals worth inspecting

- Lake scene with boats, letters, and time-of-day and weather changes.
- Secondary pages opening as sheets over the lake.
- Mobile postcard writing card and thumb-reachable navigation.
- Privacy and data architecture.

### Red flags to catch

- A feature-rich AI layer still gives users no reason to come back.
- Social features add reply threads, counts, or public identity that open harassment or comparison paths.
- Privacy is promised in copy but not enforced in the data layer or tested from outside.
- Users can edit or delete posts in ways that let them deny what they sent.
- Long input is cut off silently.

Evidence on the page: the core hypothesis, that stranger letters bring people back better than AI reflection did, is explicitly unproven; the product is instrumented to test it. The build is reported as 886 commits, 97% paired with Claude Code, with the human owning product rules, the privacy model, the schema, the question bank, art direction, and every cut.

## Case 4: Daily Noodle (archived)

Source: https://nabauer.com/work/daily-noodle

Archive note: as of December 2026 this URL redirects to Paper Boats (Case 3), which replaced the app. These lessons come from the earlier public page and remain useful for AI wellbeing and journaling products.

### Core lesson

AI wellbeing products must make insight feel earned, private, and humane. Daily Noodle uses one daily question, instant save, time-capsule answers, mood family compression, and AI reflection to reduce journaling friction while building long-term self-understanding.

### Design moves to reuse

- Solve habit retention by changing product shape: remove the blank page, make the loop tiny, and let payoff compound over time.
- Use AI as an execution layer, but keep human judgment over direction, cuts, privacy, emotional tone, and quality.
- Compress emotional data for readability. Mood categories should scan quickly and carry meaning.
- Never make the user wait for reflection; use instant save, background classification, and progressive insight.
- Let users experience value before signup when possible, then preserve the unsaved entry through authentication.
- Make private the default and sharing explicit per entry.
- Keep personal AI grounded in the user's own words, limited in volume, and tied to concrete suggestions.
- Treat heavy emotional patterns responsibly by pointing toward real help rather than trapping the user in the app.
- Validate honestly: distinguish self-use, early signal, hypotheses, retention metrics, and future tests.

### Visuals worth inspecting

- One-question product loop diagram.
- Mood compression and 52-week heatmap.
- Today screen with past answers to the same annual question.
- Privacy/data architecture.
- AI pattern-analysis flow and observation cards.
- Reflect page, mobile reflect page, and optional community feed.

### Red flags to catch

- AI mental wellbeing output sounds generic, diagnostic, or magical rather than grounded in user writing.
- Journaling asks for too much setup before the first value moment.
- Community or sharing defaults pressure users into performing private reflection.
- Sensitive writing or API keys travel through the browser unnecessarily.

## Article Lessons

### AI accessibility

Source: https://nabauer.com/articles/ai-will-revolutionize-accessibility

The source argues AI may reduce accessibility friction, and even the need for some accessible design and assistive technology, by acting as an adaptive layer over imperfect products. This skill's position, not the source's: that is not permission to skip accessible design. Use AI to reduce learning curves, translate intent, operate existing interfaces, and augment assistive technology while still designing products to work with accessibility standards, assistive tools, and legal expectations.

Watch for teams using AI accessibility as an excuse to delay semantic structure, keyboard support, labels, contrast, captions, or inclusive testing.

### Agile UX

Source: https://nabauer.com/articles/how-ux-fits-in-an-agile-framework

Agile UX creates value earlier by focusing discovery, design, build, and testing on the highest-value slice first. Waterfall tries to get the full product right on the first try; agile tries to get the product right eventually through smaller releases and feedback.

Use agile when software can ship a useful partial experience. Avoid slicing so thin that no user value or learning remains.

### Design-system timing

Source: https://nabauer.com/articles/why-build-design-systems

Do not build a design system before the component library is creating friction. Start with local components, evolve into a library as screens multiply, then become a system when purpose, usage rules, shared patterns, and team scale require it.

Design systems are commitments. Build only the system the current product and team need, then let it mature as real duplication and inconsistency appear.

### Slicing

Source: https://nabauer.com/articles/slicing

Slicing turns design delivery into a single agile artifact for stakeholders, product, design, and development. A slice should show the design, describe functionality, number annotations, identify new/existing/review/remove changes, include a short objective, and communicate approval status.

Useful slice mechanics:

- Number annotations so documentation points to exact UI regions.
- Use color or status labels for new, existing, under-review, and removed elements.
- Keep previous context where it helps developers understand what changed.
- Put each slice on a numbered page so design and development can work at different stages.
- Add approval state to page names or slice headers.
- Use multiple slices to communicate product momentum and next problems being addressed.

### Lean UX

Source: https://nabauer.com/lean-ux

Run a short loop: align on a four-part canvas (problem, business goals, users, user outcomes), write each idea as a bet linking a goal, persona, outcome, and feature, prioritize on value and effort, ship the smallest slice that teaches something, and set the expected signal before launch. Then keep, refine, or cut each feature by measurement.

The worked example is an internal performance dashboard. A self-serve overview cut report requests to supervisors by 74% in three weeks and was kept. A leaderboard was refined because users needed to see the team behind each rank. A quadrant chart was cut after only 1 of 8 users read it correctly unprompted.

Watch for features shipped without a success signal, novel charts that never get an unprompted comprehension check, and rankings with no drill-down to the entity behind them.

## Combined heuristics

### Enterprise platforms

Design the operating model before the screen. Align roles, goals, users, hypotheses, cadence, and success metrics so the UI solves a known system problem instead of decorating process ambiguity.

### Healthcare and claims work

Design for evidence, history, status, deadline, and handoff. Analysts need to know what happened, why it is in this state, who touched it, what can be done next, and where the work goes after action.

### Design systems

Scale from need, not ambition. Components solve repetition; design systems solve shared decision-making; pattern libraries solve recurring domain structures above components. A system does not remove the speed/consistency tradeoff; it gives teams a shared place to make it explicitly.

### Agile delivery

Value should appear before the whole product is done. Slice around the highest-impact user outcome, test it, learn, and let future slices adapt.

### AI-assisted product creation

Execution getting cheaper makes product judgment more important. Use AI to accelerate exploration and implementation, but keep human responsibility over product shape, privacy, emotional tone, ethical boundaries, and when output is wrong. AI can belong in the build process without belonging in the product.

### Accessibility

AI can augment access, but accessible foundations still matter (the skill's guidance, not the source's claim). Treat semantic structure, standards, assistive-technology compatibility, and inclusive design as the base layer; use AI to reduce remaining barriers.
