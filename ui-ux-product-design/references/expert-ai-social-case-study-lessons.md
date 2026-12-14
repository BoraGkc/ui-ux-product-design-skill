# Expert, AI, and Social Case Study Lessons

Use this reference when a UI/UX task involves expert productivity tools, scientific or industrial software, AI-assisted experiences, health-adjacent/wearable products, creative tools, or social coordination products.

Source creators: [Sanvithi Saya](https://sanvithi.com/) and [Amy La](https://amylalai.com/). Original pages remain authoritative for project roles and collaborators.

Sources:

- Explora: https://sanvithi.com/explora
- Mira.ai: https://sanvithi.com/miraai
- Manage: https://sanvithi.com/manage
- Untitled x Lyrics: https://amylalai.com/untitledlyrics-fromhome
- Play: https://amylalai.com/play-case-study (source no longer available, as of Dec 2026)
- Stitch: https://amylalai.com/stitch-fromhome/

## Contents

- How to use these case studies
- Case 1: Explora
- Case 2: Mira.ai
- Case 3: Manage
- Case 4: Untitled x Lyrics
- Case 5: Play
- Case 6: Stitch
- Combined heuristics

## How to use these case studies

Use these as product reasoning references, not visual themes to copy. The Sanvithi cases are strong for expert workflows, workspace consolidation, high-density UI, AI trust, and consent. The Amy La cases are strong for creative iteration, beginner storytelling, lightweight mobile flows, social confidence, and research-led participation design.

Inspect visuals that show:

- The primary work surface before and after redesign.
- Dense tools being consolidated into a single workspace.
- AI recommendations with explanation, control, or consent.
- Mobile flows that make private creation or social joining feel low-risk.
- Research artifacts that change the product direction.

Skip decorative portfolio covers unless the task is portfolio storytelling.

## Case 1: Explora

Source: https://sanvithi.com/explora

### Core lesson

Expert tools should reduce context switching before they add more features. Explora consolidates fragmented biotech workflows into an IDE-like environment so scientists can compare models, run simulations, and inspect results without jumping across legacy tools and spreadsheets.

### Design moves to reuse

- Treat the product as a workbench, not a collection of pages.
- Preserve the user's scientific or analytical context while switching between tools.
- Replace export-heavy workflows with direct comparison and visualization inside the product.
- Design for asynchronous processing: show ongoing tasks, let users continue working, and make processing state visible.
- Build a lean design system around repeated expert patterns rather than generic components.
- Use a split workspace that puts the inspection view (model viewer) beside the authoring view (code editor), so experts can check results while they write.
- Pair the ongoing-tasks panel with a view selector, so users can run several long jobs and move between active tools without losing track.

### Visuals worth inspecting

- Hero workspace showing model viewer, plotter, properties, and path-finding surfaces.
- Plotter view that overlays multiple model results.
- Ongoing-tasks/status treatment for asynchronous simulations.
- Any before/process diagrams showing legacy tool fragmentation.
- Conceptual AI assistant or conversational homepage, if the task involves AI expert support.

### Red flags to catch in future designs

- Expert users must copy, export, or re-render data in external tools to understand results.
- A workflow pauses while processing instead of allowing parallel work.
- Navigation consumes space that should belong to the primary canvas.
- A design system grows broad before it supports the most repeated expert tasks.
- Comparing runs depends on exporting to spreadsheets, which slows the insight cycle.

Evidence on the page: 9 legacy systems consolidated into 1 IDE (the page also says 9+ and 12+ elsewhere), about 1 hour per day saved per user, 12.5% less task time, 100% organization-wide adoption, and a design system of roughly 80 components.

## Case 2: Mira.ai

Source: https://sanvithi.com/miraai

### Core lesson

AI in sensitive health-adjacent products must be explainable, consentful, and grounded in the user's body/context. Mira.ai pairs a wearable and companion app, but the product value comes from plain-language reasoning, user approval, and careful boundaries around physiological intervention.

### Design moves to reuse

- Explain recommendations in plain language at the moment they appear.
- Make the system's input sources visible: symptoms, nutrition, prescriptions, wearable signals, history, and restrictions.
- Keep intervention controls simple, visible, and close to the moment of action.
- Treat privacy and local/on-device boundaries as part of the product UX, not backend trivia.
- Use AI to adapt and support, not to obscure responsibility.
- Model a sensitive intervention as Detect, Decide, Deliver: a passive notice, then an explicit Activate or Dismiss choice, then the action with a visible stop control.
- Prefer consent over automation in high-stakes health, even when automation feels smoother. Mira.ai first auto-started relief, then switched to a consent prompt for every intervention because the friction builds trust.
- Ground suggestions in a curated, safe dataset instead of free generation, and personalize from the user's own records (prescriptions, blood work, restrictions) rather than a generic profile.
- Decide what data the model needs and fetch the rest on demand; keep "why this changed" banners on by default.

### Visuals worth inspecting

- Apple Watch plus mobile companion screens.
- Nutrition recommendation screens that explain why a meal or supplement is suggested.
- Pulse/intervention state with a centered stop control.
- Bio-digital-twin or system-layer diagram.
- Prescription upload/context-aware AI concept.

### Red flags to catch in future designs

- AI recommendations appear without a reason the user can understand.
- Sensitive actions happen automatically without explicit consent or an obvious stop path.
- The interface uses magical language where user trust needs evidence.
- The product asks for intimate data without showing why it is needed and where it goes.

Evidence on the page: from user testing of the concept, not a shipped product, 15 of 15 testers reported more confidence and all preferred prescription upload with context-aware AI over traditional trackers.

## Case 3: Manage

Source: https://sanvithi.com/manage

### Core lesson

Operational enterprise tools should protect the workspace and reduce repetitive physical work. Manage's redesign centers the floor plan, collapses clutter, exposes critical fixture status, and replaces mouse-heavy right-click workflows with faster direct manipulation.

### Design moves to reuse

- Make the real-world object or canvas the center of the interface.
- Collapse navigation and inspection surfaces when they compete with the workspace.
- Surface status persistently when users must monitor many objects.
- Replace repeated right-click or menu-chain actions with batch actions, direct manipulation, drag-and-drop, or contextual panels.
- Design for field conditions: small trackpads, time pressure, visual scanning, and error avoidance.
- Replace repeated right-click grouping with modifier-drag selection: choose the group type, cmd/ctrl-drag over the sensors, then save.
- Use sticky guidance strips to enforce a required step before an action (a gateway filter before grouping) and to nudge users who stall.
- Remove manual coordinate entry where direct manipulation on the plan can supply the position.

### Visuals worth inspecting

- Floor-plan workspace with sensors/fixtures.
- Collapsible navigation and right-side detail/status panel.
- Before/after treatment of high-density data.
- Grouping or assignment interactions that replace repeated context menus.
- AI-assisted predictive grouping concept if the task involves automation for operations.

### Red flags to catch in future designs

- Critical state is visible only on hover.
- Users must repeat the same mouse-heavy interaction hundreds of times.
- Panels crowd the map, canvas, timeline, or other core work surface.
- Visual polish hides the fact that the interaction model is still slow.
- Users type coordinates or IDs by hand that the system could take from the canvas.

Evidence on the page: commissioning time fell from 5 days to 2 (about 60% faster) for a 5-floor building with 1,000+ sensors, the collapsible sidebar gave about 25% more screen space, and building managers adopted it fully. The page credits 100% commissioning accuracy to removing manual coordinates but gives no baseline.

## Case 4: Untitled x Lyrics

Source: https://amylalai.com/untitledlyrics-fromhome

### Core lesson

Creative AI should support the artist's existing practice instead of replacing authorship. The lyric feature starts from how musicians actually create: loop a section, improvise, record rough takes, then generate and tune lyric options from the artist's own material.

### Design moves to reuse

- Start from the user's natural creative ritual before adding AI. Here it is the "punch-in": artists re-record one section to work out flow and lyrics.
- Make experimentation private, reversible, and low-pressure.
- Let AI respond to the user's own input rather than creating from a blank prompt.
- Visualize uncertain product decisions as interface flows to reveal friction.
- Provide fine-tuning controls that preserve authorship and taste, as named, bounded choices (four rhyme styles: end, multi, internal, variance) rather than a free prompt.

### Visuals worth inspecting

- Loop creation and recording screens.
- Lyrics generation screen tied to the user's recorded take.
- Rhyme-style/fine-tuning controls.
- Flow showing "user creates loop -> records experiments -> generates lyrics -> edits."
- Research or learning sections about artist resistance to prompt-based AI.

### Red flags to catch in future designs

- AI takes the creative lead before the user has contributed meaningful source material.
- The user cannot compare, edit, or reject generated options. (Inferred: the page does not show these controls either way.)
- The interface makes rough drafts feel too public or final.
- The product copies a generic AI prompt flow instead of fitting the domain's practice.

## Case 5: Play

Source: https://amylalai.com/play-case-study (source no longer available, as of Dec 2026; the page returns 404). Lessons below are kept from the earlier public version.

### Core lesson

Social coordination products must reduce uncertainty before asking users to join. Play focuses on remote workers and hobby meetups, making events discoverable by interest, location, skill level, social context, and clear join/request flows.

### Design moves to reuse

- Show the social and logistical context before the call to action.
- Make joining feel reversible or request-based when social risk is high.
- Use research to choose the wedge: coordination difficulty, shared interests, remote-worker loneliness, and activity discovery.
- Support both discovery and confidence: map, recommendations, event details, host/group cues, and messages.
- Provide enough identity and safety signals without turning the flow into heavy onboarding.

### Visuals worth inspecting

- Event detail screen with location, time, players, skill level, and creator.
- Map/search discovery screen.
- Profile/upcoming events/activity history screen.
- User interview artifacts and ideation options.
- Final mobile navigation showing home, messages, gallery, and profile.

### Red flags to catch in future designs

- The user must commit before knowing who, where, when, skill level, or group norms.
- Discovery is only a feed, with no spatial or interest context.
- The product solves event creation but not social confidence.
- The UI treats joining strangers like a simple ecommerce conversion.

## Case 6: Stitch

Source: https://amylalai.com/stitch-fromhome/

### Core lesson

Beginner creative tools should help users find the story, not only cut clips. Stitch lets beginner vloggers dump raw media in one place and get an editable AI draft and script, instead of demanding a plan and perfect shots up front.

### Design moves to reuse

- Map the whole creator journey (idea, script, record, review, edit, share) and its pain points before picking where to intervene.
- Tolerate mistakes and imperfect takes; turn them into a draft rather than asking for a perfect capture.
- Offer several story framings of the same material instead of one answer.
- Give users an editable first script, and sync clips to script sections automatically.
- When there is not enough media for the story length, prompt for the missing piece (record a talking-head A-roll) instead of failing.
- Record why explorations were dropped: rigid fill-in templates broke when the story changed, an AI filming buddy clashed with fear of vlogging in public, an AI camera coach did not fit creators' workflow, and editing video through the script was not feasible to build.

### Visuals worth inspecting

- Creator journey map with pain points per step.
- Competitor audit across beginner, AI, and pro editing tools.
- Rejected exploration concepts with their reasons.
- Screens for the media dump, story framings, and editable script, where shown.
- Chapter, trim, and record flow (Amy La's part of the team project), including the short-media prompt.

### Red flags to catch in future designs

- The tool assumes users already know what story to tell.
- Imperfect takes are treated as failures instead of raw material.
- AI features are chosen for novelty rather than fit with the user's workflow.

Evidence on the page: no outcome metrics are reported, and states and accessibility are not covered.

## Combined heuristics

### Expert tools

Design for continuity of attention. Minimize tool-hopping, preserve the work canvas, support batch operations, expose status, and treat asynchronous processing as a first-class workflow.

### AI products

Design for earned trust. Show why a recommendation exists, what data it used, what the user can change, and where the boundary of automation sits. In high-stakes domains, prefer consent over automation and draw from curated data instead of free generation.

### Creative products

Design for authorship. Let users generate from their own material, iterate safely, compare alternatives, and keep final control. Accept imperfect input and turn it into an editable draft.

### Social products

Design for confidence. Before asking users to join, show enough logistics, identity, norms, and reversibility to reduce anxiety.
