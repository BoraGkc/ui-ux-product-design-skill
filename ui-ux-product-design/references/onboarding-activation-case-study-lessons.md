# Onboarding and Activation Case Study Lessons

Use this reference when a UI/UX task involves B2B or SaaS first-run experiences and activation, consumer mobile onboarding, permission priming (notifications, location), personalization quizzes or setup questions, deciding when to ask for sign-up, KYC or identity verification, the first run of an AI product or agent, or supply-side onboarding for a marketplace (seller or contractor applications, review, first sale).

Source creators: multiple independent designers, product leads, design teams, and consultancies, listed per source below. Original pages remain authoritative for project roles and collaborators. Listing a source here does not imply endorsement by its creator, company, or client.

Sources:

Section A, B2B and SaaS activation:
- Ben Shih — Lokalise: Redesigning User Onboarding: https://www.benshih.design/case-study/onboarding
- Michael Joyce (Whalepop) — Formative teacher onboarding: https://www.whalepop.com/casestudy1
- Masaki Haruta — Shisho Cloud trial setup rebuild (Japanese): https://note.com/hrtnde/n/na1b2be0c4632
- Alberto Manassero (Rows) — Experimenting with questions and hints in the user onboarding: https://rows.com/blog/post/experimenting-with-questions-and-hints-in-the-user-onboarding
- Kate Syuma with Kyle Poyar (Growth Unhinged) — The evolution of Miro's user onboarding: https://www.growthunhinged.com/p/the-evolution-of-miros-user-onboarding

Section B, consumer mobile onboarding:
- Janita Da-Costa — The Guardian progressive notification onboarding: https://janitadacosta.com/notification-onboarding
- Irrational Labs with Headspace and Purchasely — Headspace doubled course starts: https://irrationallabs.com/case-studies/headspace-doubled-course-starts/
- Alice Muir Kocourková (RevenueCat) — Everlove onboarding experiment: https://www.revenuecat.com/blog/growth/everlove-onboarding-experiment/
- Kate White (Happy Places NY) — Ellevest case study: https://happyplacesny.com/ellevest-case-study
- NetForemost — Mobile app onboarding redesign (anonymous client): https://netforemost.com/resources/mobile-app-onboarding-redesign
- Plotline Experiment Engine (Aarzu Kedia, Aditya Bhattacharyya, interviewing Shrenik Surana) — How Swiggy redefined its onboarding: https://newsletter.plotline.so/p/how-swiggy-redefined-its-onboarding

Section C, trust-heavy onboarding:
- Joseph Cooper — Bó identity verification: https://josephacooper.github.io/case-studies/bo-identity.html
- Belindah Jones — Capital One commercial bank KYC portal: https://www.belindahjones.com/commercial-bank-know-your-customer-case-study
- Amy Lin (Amplitude) — AI chat box tests: https://amplitude.com/blog/ai-chat-box-tests
- Jacob Newman (Amplitude) — Default prompts and agent retention: https://amplitude.com/blog/default-prompts-agent-retention
- Pooja Dhaka and Garima Sikdar (Microsoft Design) — Designing the first five minutes: https://microsoft.design/articles/designing-the-first-five-minutes/
- Nathan Ford — Creative Market seller success: https://www.artequalswork.com/selected-problems/sellersuccess/
- Kyra Assaad — Overpass onboarding redesign: https://www.kyraassaad.com/case-study/onboarding-redesign

## Contents

- How to use these case studies
- Section A: B2B and SaaS activation (Cases 1–5)
- Section B: Consumer mobile onboarding (Cases 6–11)
- Section C: Trust-heavy onboarding (Cases 12–17)
- Combined heuristics
- Onboarding audit checklist

## How to use these case studies

Treat these as reasoning sources, not style kits. Borrow the diagnosis and the mechanism (why a change should move behavior), then design for the product in front of you. Skip portfolio layout and hero visuals.

Evidence grade: most outcomes are self-reported, before/after, or relative-only, and few are randomized. Only Headspace (five-arm experiment) and Everlove (A/B, about 24k users) report controlled comparisons with significance. Several cases report no numbers at all. Prefer the case's mechanism over its headline number, carry each caveat forward when citing a result, and never quote a lift as a benchmark for another product.

## Section A: B2B and SaaS activation

## Case 1: Lokalise

Source: https://www.benshih.design/case-study/onboarding

### Core lesson

Diagnose the biggest drop between setup steps before designing. Lokalise found its leaks at sign-up to project creation and project creation to file import, then replaced a blocking checklist modal with a passive checklist built from real activation steps.

### Design moves to reuse

- Pair funnel analysis with exit interviews: data locates the leak, interviews explain it.
- Swap blocking welcome modals for a checklist users can ignore while they keep working.
- Make each checklist item a real activation step (create project, import file, download output).
- Cut competing CTAs on first-run screens; keep one primary action.
- Treat the homepage and sign-up page as part of onboarding, framed around the user's job.

### Red flags to catch

- A modal asks for commitment before the user has any context.
- Activation is reported under shifting labels, so the metric definition is unclear.

Evidence on the page: activation 3% to 12.7% (also labeled "sign-up to AHA rate", so the definition may differ), sign-ups +37%, and the checklist alone +18% projects created and +15% translation downloads. Trial-to-customer is stated inconsistently ("+200%" and "doubled"). Self-reported, no controlled experiment, baselines mostly missing. Two of four workshop concepts have no documented outcome.

## Case 2: Formative

Source: https://www.whalepop.com/casestudy1

### Core lesson

Decorative first-run layers do not move activation. Three welcome variants (infographic, CEO video, modal plus auto-expanding checklist) left activation near 3%. Replacing the empty dashboard with a filtered library and showing live results inside onboarding did.

### Design moves to reuse

- Measure every welcome modal, video, and checklist against the activation metric.
- Replace the empty dashboard with a choice: start from a library or template, or start from scratch.
- Ask profile questions only when answers filter what the user sees next (grades and subjects filtered the library).
- Offer a sandbox path (guest or ghost student) so users reach the payoff before involving real collaborators.
- Show the outcome during onboarding, such as a ghost answer appearing live.

### Red flags to catch

- Onboarding iterations ship with too little research time and get judged by feel.
- New users land on an empty state that demands building from scratch.

Evidence on the page: activation 3.28% to 26.38% after release (target about 20%), later holding at 24.7% to 30%+. Self-reported on the studio's own page. Only about one third of the designed flow shipped, some tooltips were incomplete, and post-release testing was qualitative.

## Case 3: Shisho Cloud

Source: https://note.com/hrtnde/n/na1b2be0c4632

### Core lesson

When value is locked behind an integration, the connection step is the onboarding. Shisho Cloud's vulnerability scanner needed users to connect their app and its authentication before any scan, so the redesign targeted that setup and learned from live support sessions.

### Design moves to reuse

- Design from the engineering data model so fields and branches match what the system needs.
- Test with internal near-target users first; if they fail, external users will too.
- Sit in on support sessions as live usability tests, and fix observed issues the same day.
- Ship the smallest setup release, then fix what real configurations break.

### Red flags to catch

- Static mocks hide the variety of real configurations (here, many authentication methods).
- Engineers absorb support load that the setup UI should prevent.

Evidence on the page: qualitative only. Questions in support sessions fell about three weeks after they began, more users finished setup alone, and engineer support load dropped. No metrics. Empty states, import, and invites are not covered.

## Case 4: Rows

Source: https://rows.com/blog/post/experimenting-with-questions-and-hints-in-the-user-onboarding

### Core lesson

Setup questions earn their place only when answers change what users see. Rows tied each question to a hypothesis and KPI, made answers drive a live product preview, and dropped a question whose top answer was "Not sure/Other".

### Design moves to reuse

- Write a hypothesis and KPI for each onboarding change before shipping.
- Use split-screen questions where the answer updates a product illustration, so questions also teach.
- Nudge conditionally: show the work-email prompt only when a personal domain is detected.
- Preview collaboration in the invite step (avatar in the top bar, highlighted cells).
- Measure invites over days, not only inside the flow.

### Red flags to catch

- A question's most common answer is an escape option, so the data is unusable.
- Friction is added for everyone when only a segment needs it.

Evidence on the page: non-randomized 4-week before/after, sample size not reported, changes shipped together. Conversion held at 5–6% while work-email sign-ups rose 33%. Use-case question completion 91% vs 93% (inconclusive). About 1% of sign-ups invited from the new step; invites per sign-up 0.01 to 0.03; multi-member workspace size +14%. The author calls the invite effect modest. Handling of Google sign-in users in the email test is unspecified.

## Case 5: Miro

Source: https://www.growthunhinged.com/p/the-evolution-of-miros-user-onboarding

### Core lesson

Positive feedback and tutorial starts are not activation. Miro's interactive sign-up drew praise but lowered invites, role completion, and template starts; a simulated collaboration tutorial raised starts without moving Aha. A small "Say Hi" reaction tip for invitees worked on its second iteration.

### Design moves to reuse

- Define Setup, Aha, and Habit milestones from retention data before designing flows.
- Strip decorative interactivity from setup; anything clickable gets clicked and distracts.
- Design separately for creators and invitees, giving invitees a tiny first collaborative action.
- Avoid long simulated tutorials; users arriving with a task skip them.
- Plan 1–3 iterations per experiment and list theories when version 1 is flat.

### Red flags to catch

- A redesign ships with a rebrand and is judged by qualitative delight.
- A tutorial loses many users at step 2 and the team keeps polishing it.

Evidence on the page: company-reported, mostly directional, no sample sizes. Phase 1 fell on all three metrics; about 25% started the tutorial and MVP2 doubled starts, with no Aha gain; the Say Hi tip reached the predicted Aha uplift after two changes (darker tip background, reacting directly from the tip). An OpenView copy of the article served the firm homepage when fetched.

## Section B: Consumer mobile onboarding

## Case 6: The Guardian

Source: https://janitadacosta.com/notification-onboarding

### Core lesson

Reframe permission work from "raise opt-in" to "help people make an informed choice at the right moment". Readers wanted confidence, control over notification types, and relevance, so the team added priming, type choice, and contextual second chances.

### Design moves to reuse

- Show an education screen before the OS prompt; never let the OS prompt be the first ask.
- Offer notification types, each with a stated purpose and frequency, defined with content owners first.
- Treat skip as "not yet": re-ask in context (inline toggle card in an article or section) or at launch under rules.
- Cap prompt frequency across sessions.
- Match dismissal copy to the real re-ask policy ("Not now" vs "No thanks").

### Red flags to catch

- A catch-all notification category that means nothing specific.
- "No thanks" that silently means "never ask again", or re-asks that feel nagging.

Evidence on the page: Android opt-in 15% to 18.5% within 30 days against a pre-launch baseline; iOS 17% with no baseline, so not comparable; contextual prompts reached about 20.8% of Android MAU. Self-reported, no significance testing. The OS-denied path is not detailed.

## Case 7: Headspace

Source: https://irrationallabs.com/case-studies/headspace-doubled-course-starts/

### Core lesson

A short "is this for me?" quiz can lift first actions even when the recommendation is the same for everyone. Perceived fit roughly doubled course starts, but no arm changed active meditation days.

### Design moves to reuse

- Put the target first action inside onboarding, while motivation is high.
- Test personalized matching against a strong default; flawed matching can lose to none.
- Audit answer-to-recommendation rules so one answer cannot override the main need.
- Design the return visit: make the committed next step one tap from launch.
- Measure habit behavior, not just starts.

### Red flags to catch

- Any sleep-related answer triggered a sleep course, overriding the more common stress and anxiety needs.
- Returning users landed on a busy Today page where their course was hard to find.

Evidence on the page: five-arm in-app experiment; sample size and duration not reported. Course starts 31.25% (control) to 62.97% (perceived fit); perceived fit beat default-to-Basics by 7.6pp (significant). Precommitment raised app opens 7.5% and unique open days 4%, fading after about 2–3 days. No significant difference in active days for any arm, an honest null on the habit metric.

## Case 8: Everlove

Source: https://www.revenuecat.com/blog/growth/everlove-onboarding-experiment/

### Core lesson

Shorter onboarding raised reach and lowered commitment. Cutting 28 steps to 19 lifted completion and paywall reach but cut trial starts per paywall viewer.

### Design moves to reuse

- Find the leak (onboarding or paywall) before changing onboarding length.
- For each question, check whether the user understands why it is asked at that point; if not, move it after first value or cut it.
- Track completion and conversion per paywall viewer together; opposite movements are normal.
- Ask removed profiling questions later (progressive profiling).

### Red flags to catch

- Adopting generic "longer converts better" or "shorter converts better" advice without testing.
- Celebrating a completion gain without checking downstream conversion.

Evidence on the page: A/B with about 24k users, one variable changed, timed to avoid a concurrent paywall test. Completion 78.1% to 86.7%; paywall reach 74.3% to 83.9%; trial starts per paywall viewer 3.83% to 3.13% (-18% relative), all strong. Initial conversion flat (not significant); LTV per registered user +36.9% (weak, p=0.093); partner-join rate flat. US sample too small for top-of-funnel significance.

## Case 9: Ellevest

Source: https://happyplacesny.com/ellevest-case-study

Attribution caveat: the page names Kate White as author, while the site's homepage presents her as founder of the studio Happy Places NY and an illustrator. Check the original page for her role on this project.

### Core lesson

When years of A/B patching stall, rebuild the flow around the whole product and explain every personal-data ask. The old flow served only robo-investing and asked about goals, children, and education without saying why.

### Design moves to reuse

- Batch data requests and pair each with brief "why we ask" copy.
- Order the flow: value, how it works, personal info, goals, what you get, plan, payment, confirmation.
- Offer a lower-friction alternative to a hard-sell step (card and mobile pay beside bank link).
- Survey people who drop off to learn why.

### Red flags to catch

- Personal questions with no visible reason.
- One required step (bank link) with no alternative path.

Evidence on the page: Day-1 conversion +17%, checkout completion +15%, email collection +30%, registration +4%, later slightly better ARR for $125K+ earners and more booked calls. All relative, no baseline, sample size, or significance. Self-reported.

## Case 10: Anonymous subscription app (NetForemost)

Source: https://netforemost.com/resources/mobile-app-onboarding-redesign

### Core lesson

Sign-up gains do not fix week-one retention. Cutting required steps, photos, and manual location entry raised iOS sign-ups, while 7-day usage stayed flat and Android was unchanged because acquisition, not the flow, was its constraint.

### Design moves to reuse

- Instrument the old funnel and keep it live as a baseline before redesigning.
- Replace error-prone manual input with detection (location).
- Cut required profile assets to the minimum and let users finish later.
- Put the paywall at the end of onboarding, after value.
- Check per platform where the constraint is.

### Red flags to catch

- Manually typed data triggers automated penalties (here, bans).
- Screens break on some devices and nobody measures it.

Evidence on the page: vendor's own account, anonymous client, unverified, before/after, not randomized; the vendor says the iOS old and new flows were not measured identically, so results are directional. iOS sign-up completion 48 to 70 per 100 starters, accounts per 100 downloads 42 to 69, next-day return 28 to 33 per 100, 7-day usage 8.3 to 7.7. iOS crashes rose from about 7.4 to 9.4 per day.

## Case 11: Swiggy

Source: https://newsletter.plotline.so/p/how-swiggy-redefined-its-onboarding

### Core lesson

Value-first deferral is not universal. Interviews showed Swiggy's users were comfortable signing up early with a mobile number, so sign-up moved earlier, while location priming explained that access covers an area, not an address.

### Design moves to reuse

- Before asking for location, say what the permission does and does not reveal.
- Validate whether your audience accepts early sign-up; low-friction identity like a phone number changes the math.
- Provide a skip path for exploratory users.
- Add a verification fallback channel (WhatsApp OTP) for poor networks.

### Red flags to catch

- A permission request users read as exposing their home address.
- Permission-denied, wrong-location, and unserviceable-area states left undesigned (not covered here).

Evidence on the page: PM interview, no numbers. Location grants rose "significantly", sign-up success improved, onboarding-to-home drop-off fell, and OTP success rose for poor-network users. Self-reported, no baseline. The multi-step vs single-step sign-up test result is not stated.

## Section C: Trust-heavy onboarding

## Case 12: Bó (NatWest)

Source: https://josephacooper.github.io/case-studies/bo-identity.html

### Core lesson

In KYC, deliberate friction before capture beats rejection after submission. ID verification was Bó's biggest drop-off; checkbox gates, a capture template, and a mandatory self-review cut support referrals.

### Design moves to reuse

- Keep the CTA disabled until users confirm they read the instructions, with an example photo on that screen.
- Use a full-screen camera with a placement template and an explicit "flip your ID" state for two-sided documents.
- Confirm capture with animation, haptics, and sound.
- Require a review screen with per-photo confirmation before submit.
- State processing time so a long wait does not look frozen.
- Treat "no ID with me" and "not somewhere private" as normal exits with resume.
- Record what the KYC vendor blocks (voice or video selfie, live quality gating).

### Red flags to catch

- Processing over 24h with no feedback.
- Selfie steps that are embarrassing or inaccessible.

Evidence on the page: support referrals down 67% (self-reported, no baseline); first-time pass rate "much higher" with no number. Short run before wind-down, so no long-term data. Explicit rejected, pending, and retry screens are not shown.

## Case 13: Capital One Commercial Banking

Source: https://www.belindahjones.com/commercial-bank-know-your-customer-case-study

### Core lesson

B2B KYC is a three-sided service. Clients, service associates, and KYC operations had to be designed as one system, with status visibility replacing phone-and-email chasing.

### Design moves to reuse

- Blueprint the ops back office and the client front end together.
- Show a persistent step tracker (7 steps) and per-item status.
- Make save and exit the default when users gather documents from others.
- Classify or validate documents at upload to cut incomplete loops.
- State how sensitive data is protected at the point of upload.
- Build separate micro-flows for edge identities (non-citizen executives, beneficiaries).

### Red flags to catch

- Sign-ups drop after a new consent or legal screen and nobody is watching.
- Legal copy changes stall in multi-team sign-off.

Evidence on the page: onboarding time down 76% from a 30-day baseline; "internal process efficiency" up 83% with no baseline and an undefined metric. Both self-reported.

## Case 14: Amplitude Global Agent

Source: https://amplitude.com/blog/ai-chat-box-tests (companion: https://amplitude.com/blog/default-prompts-agent-retention)

### Core lesson

New users do not trust a blank AI box. Role-based starter prompts and prompts about the user's own data beat feature-tour prompts, and AI placed inside the workflow beat AI in a corner or an empty state.

### Design moves to reuse

- Seed onboarding with prompts personalized by job title and role.
- Anchor prompts to the user's data (what changed in key metrics this week), not "explain what you can do".
- Optimize for the second message: make the first answer useful.
- Place AI at the workflow step ("Build this chart with AI"), not in a corner icon.
- Give existing users a visible way back to the old view, and remember dismissals.

### Red flags to catch

- A small chat box on Home that almost nobody uses.
- Empty-state chat that underperforms despite prominence.
- Limits and failure answers left undesigned (not covered here).

Evidence on the page: company-reported product A/B tests, sample sizes and durations not reported. Persona prompts converted new users at 2x control; chat-first Home +55% agent engagement (stated as significant), under 3% switched back; sidebar beat corner icon by 16.6%. Messages 13x and weekly senders 6.52x since Dec 2025 overlap with other launches, so not attributable. Companion: first-week retention 14% for feature-tour starters vs 34% for data-anchored starters, correlational, with selection effects acknowledged; no post-change result.

## Case 15: Microsoft sales agent

Source: https://microsoft.design/articles/designing-the-first-five-minutes/

### Core lesson

Reorder agent setup so value appears first. Required knowledge sources and all-at-once configuration came before any output, and users expected general chatbot behavior from an email-drafting agent.

### Design moves to reuse

- Produce a baseline draft from minimal input, then show how added sources improve it.
- Allow partial completion and save-and-resume; show what is done and what is next.
- Use plain-language progress cues and rough time estimates during long operations.
- Name end states: finished, partial, needs input, failed.
- Ask for context only when it visibly changes output, and prove it with before/after.
- Show example tasks in action language, including what the agent is not for.

### Red flags to catch

- Simulations with no progress signal, so users re-send prompts.
- Long onboarding conversations before any output.

Evidence on the page: qualitative findings from observational research; participant count and format not stated; no quantitative outcomes. Failed and needs-input states are named, not detailed; permissions and hard limits are not discussed.

## Case 16: Creative Market

Source: https://www.artequalswork.com/selected-problems/sellersuccess/

### Core lesson

Supply-side onboarding runs from a findable entry point through review to first sale. A longer form with structured fields converted better than open textareas, and review turnaround became part of the UX.

### Design moves to reuse

- Put the seller entry point back in main navigation.
- Replace free-text questions with structured fields; more steps can still convert better.
- Design the application to give reviewers the signal they need to decide fast.
- Set and meet a review-time promise.
- Fast-track applicants already vetted elsewhere, with abuse monitoring.
- Measure success at first-month sales, not approval.

### Red flags to catch

- Open textareas that demand strong English from a growing non-native applicant base.
- Seller onboarding with no event tracking.

Evidence on the page: self-reported, relative only, absolute chart deliberately obscured. New sellers +600% YoY, applications +80% YoY, first-month sales +40%, review response 5–7 days to under 24h on average, form completion "almost double".

## Case 17: Overpass

Source: https://www.kyraassaad.com/case-study/onboarding-redesign

### Core lesson

Reviewed marketplaces need structured, evidence-linked profiles and a non-linear path. Overpass replaced free-form bios and a forced walkthrough with job-grounded fields, a dynamic checklist, and auto-submit.

### Design moves to reuse

- Attach skills and industries to specific past jobs so reviewers can trust claims.
- Bias role choices toward experience without locking out newcomers.
- Auto-submit for review when required fields are done; session replays showed users do not self-review.
- Use a dashboard where sections can be done in any order, trimmed to next steps, tips, and jobs.
- Show real jobs before the profile is complete, with Apply disabled.

### Red flags to catch

- In-review and rejected states undesigned in a reviewed marketplace (missing here).
- A walkthrough that asks for effort before showing value.

Evidence on the page: baseline only (23% of sign-ups submitted a profile, 41% of submitted profiles approved, 40% added work history). No post-launch outcomes; improvements are framed as hypotheses. Usability tests were scripted but not finished.

## Combined heuristics

### Time to first value

Get users to a real output before asking for full setup: a draft (Microsoft), a live result (Formative), a scan once connected (Shisho Cloud). For integration-gated products, treat the connection step itself as the onboarding.

### Defaults instead of empty states

Replace blank dashboards and blank prompts with starting points: a filtered library or template beside "start from scratch", a guest or ghost participant, role-based starter prompts. A strong default can beat personalization (Headspace).

### Checklists over blocking tours

Prefer passive, non-blocking checklists whose items are real activation steps. Lokalise and Formative removed or outperformed blocking modals; Miro's long tutorial raised starts without moving Aha. Let people complete sections in any order (Overpass).

### Ask only for data you use, and say why

Keep a question only if its answer changes what the user sees or what reviewers need. Place "why we ask" copy beside personal questions (Ellevest). Cut questions dominated by "Not sure/Other" (Rows). Prefer structured fields to free text (Creative Market, Overpass).

### Permission priming and asking again in context

Explain value and scope before the OS prompt, including what is not shared (Swiggy). Offer types, not all-or-nothing. Treat skip as "not yet", re-ask in context, cap frequency, and make dismissal copy honest (Guardian).

### Signup timing

Do not default to deferral or to early sign-up. Test with your audience: Swiggy moved sign-up earlier because phone-number identity was low-friction; the NetForemost client deferred profile completion. Always give exploratory users a skip path.

### Shorter is not automatically better

Fewer steps can raise completion while lowering commitment (Everlove: completion up, trials per paywall viewer down). A quiz can build investment even without real personalization (Headspace). A longer structured form converted better (Creative Market). Decide per question, and move profiling after first value when it does not earn its place.

### Verification and review states

Design pending (with expected time), needs input, rejected with a reason, retry, save and exit, and review-before-submit. Add friction where errors cost days (Bó). Show a tracker and per-item status (Capital One). Treat review turnaround as UX (Creative Market).

### AI first run

Never open with a blank box. Offer role-based starter prompts and prompts about the user's own data. Set capability and limit expectations with concrete example tasks, show progress during long runs, and name end states. Optimize for a useful first answer that earns a second message.

### Measuring activation honestly

Define the activation event from retention data (Miro's Setup, Aha, Habit). Instrument the baseline on every platform before shipping (Guardian iOS and NetForemost lacked one). Distinguish completion and first actions from retained behavior (Headspace active days, NetForemost 7-day usage). Watch funnels around new consent or legal screens. Report lifts with their method and caveats.

Known gaps: no public case reviewed here fully covered CSV or data import, prefilled sample data at depth, or rejected-and-retry screens with reasons and retry limits. Design these from first principles.

## Onboarding audit checklist

- Name the activation event and confirm it is instrumented on every platform, with a baseline.
- Locate the largest drop between setup steps before proposing changes.
- Check whether users reach real value before full configuration or profile completion.
- Replace any empty dashboard or blank AI prompt with a template, sample, or starter prompt.
- Flag blocking modals, videos, or tours that stand between the user and the first real action.
- For every question, name what it changes downstream; cut or defer the rest.
- Confirm personal or sensitive asks carry "why we ask" and protection copy at the point of entry.
- Verify a priming screen precedes each OS permission prompt and a contextual re-ask exists after skip.
- Check dismissal copy matches the re-ask policy and that prompts are frequency-capped.
- Confirm save and exit, resume, and a skip path for exploratory users.
- Check verification and review flows for pending with timing, needs input, rejected with reason, and retry.
- Confirm long operations show progress, rough timing, and named end states.
- Check that invitees or second users get their own first action.
- Verify success is measured past completion (retained behavior, first sale, second message).
