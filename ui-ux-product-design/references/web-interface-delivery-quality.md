# Web Interface Delivery Quality

Treat performance, accessibility, and production delivery as user-experience behavior. Use the target project's budgets and checks first; apply these defaults only when the project has none.

## Performance as UX

- Target field LCP at or below 2.5 seconds, INP at or below 200 milliseconds, and CLS at or below 0.1 at the 75th percentile of visits, assessed separately for mobile and desktop.
- Use TBT only as a rough lab proxy for INP, with below 200 milliseconds as a lab diagnostic target; never report it as field evidence.
- Distinguish Lighthouse's simulated lab result from CrUX or RUM data from real visits, and prioritize field data when the two disagree.
- Test INP with clicks, taps, and key presses during page load and along the primary flow; hover and scroll do not count as interactions.
- Diagnose with DevTools live metrics and performance-trace insights; guard fixes with Lighthouse CI and recurring field checks.
- Repeat noisy synthetic tests under the same conditions and use the median.
- Optimize a metric only after identifying the user-facing delay and its responsible resource or task.

## Critical rendering path

- Keep the LCP resource discoverable in initial HTML and give only that asset eager loading and high fetch priority.
- Break slow LCP into time to first byte, resource load delay, load duration, and render delay; fix the dominant part first.
- Limit high fetch priority to one or two images; lower it for hidden carousel slides.
- Preload an LCP image referenced only from CSS or JavaScript, and server-render or prerender LCP content instead of rendering it on the client.
- Do not lazy-load the LCP asset.
- Serve responsive modern images with correct intrinsic dimensions, `srcset`, and accurate `sizes`.
- Lazy-load secondary images and nonessential interface regions; use native `loading="lazy"` with explicit dimensions on offscreen iframes and leave above-the-fold iframes eager.
- Reserve image, video, iframe, and asynchronously inserted regions to prevent layout shift.
- Remove duplicate font sources and unnecessary render-blocking stylesheets before restructuring the whole style system.

## JavaScript and hydration

- Render static text, links, navigation, and content without client hydration.
- Hydrate immediately only when a control must work immediately.
- Hydrate secondary tools on visibility or interaction.
- Consolidate duplicate startup requests and reuse the first result.
- Trace forced reflow before editing. Batch layout reads and writes only when the trace identifies an attributable source.
- Do not add a dependency when native HTML, CSS, or browser APIs cover the behavior.

## Native platform features

- Follow the project's Baseline target or Browserslist; feature-detect newly available APIs and keep a working fallback.
- Prefer native `<dialog>`, `popover`, and `inert` over overlay libraries. `popover` adds no role, so supply dialog or ARIA semantics and keep it near its invoker in the DOM.
- Treat view transitions, scroll-driven animations, and anchor positioning as progressive enhancement, and honor reduced motion.
- Ship customizable `<select>` styling only as an enhancement over a working native select; verify the accessible value and server-rendered hydration.

## Third-party functionality

- Do not request players, portals, widgets, or their preconnects before user intent unless they are essential to the primary task.
- Use an accessible normal link as the no-JavaScript fallback for a click-to-load facade.
- Load only the provider or instance the user activates.
- Load optional membership or account portal code on first pointer or keyboard intent; keep fallback links and expose ready, disabled, failure, and retry states.
- Preserve loading, disabled, success, failure, retry, and keyboard states.
- Reserve the facade's dimensions so activation does not shift surrounding content.
- Verify facades and deferred embeds in the network trace; Lighthouse 13 no longer audits third-party facades or offscreen images.
- Do not remove security, membership, consent, or recovery behavior solely to improve an audit score.

## Accessibility and agent browsing

- Prefer native `hidden`, `inert`, or DOM removal for inactive interactive regions.
- Never place focusable descendants inside `aria-hidden="true"` content.
- Do not add `aria-hidden` to content already hidden by `hidden` or `display: none`; `aria-hidden="false"` cannot re-expose a hidden subtree.
- Give inert regions a visible inactive state; use `disabled` for single controls.
- Conform to WCAG 2.2 AA, including Redundant Entry, Accessible Authentication, Consistent Help, Dragging Movements, and Target Size (Minimum). Do not target WCAG 3 drafts.
- Keep duplicated marquees, tickers, carousels, and mobile menus out of the focus order when inactive or hidden.
- Preserve logical headings, landmarks, accessible names, contrast, focus order, and visible focus.
- Test the primary path with a keyboard and inspect the accessibility tree, not only the screenshot.

## Production and audit triage

- Test the final custom domain as well as localhost or a generated preview.
- Compare repository markup with the delivered response and network trace.
- Attribute injected scripts, deprecated APIs, headers, redirects, and `robots.txt` changes to the responsible application or edge layer.
- Fix an edge-generated failure at the edge; do not disguise it with unrelated application changes.
- Preserve correct high-DPR image selection when rendered size, device pixel ratio, `srcset`, and `sizes` justify the selected asset.
- Triage Lighthouse 13 insights such as LCP request discovery, LCP breakdown, layout-shift culprits, render blocking, image delivery, and third parties; ignore those with zero estimated savings unless a trace or real user problem supplies evidence.
- Confirm `robots.txt` returns no 5XX response, stays under 500 KiB, and uses only valid directives.
- Report what was measured, under which conditions, and what could not be verified.

## Authoritative references

- [Core Web Vitals workflows with Google tools](https://web.dev/articles/vitals-tools)
- [Optimize Largest Contentful Paint](https://web.dev/articles/optimize-lcp)
- [Lazy-load offscreen iframes](https://web.dev/articles/iframe-lazy-loading)
- [MDN: `aria-hidden`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-hidden)
- [Chrome Lighthouse: `robots.txt` is not valid](https://developer.chrome.com/docs/lighthouse/seo/invalid-robots-txt)
- [Web Vitals](https://web.dev/articles/vitals)
- [Interaction to Next Paint](https://web.dev/articles/inp)
- [Lighthouse 13 insight audits](https://developer.chrome.com/blog/lighthouse-13-0)
- [MDN: `inert`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/inert)
- [MDN: `popover`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/popover)
- [Baseline](https://web.dev/baseline)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
