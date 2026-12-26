# Anti-AI-slop design guide

Design constraints for anything a person will look at or use: interfaces, web pages, dashboards, slides, graphics, thumbnails, and motion.

Compiled 24 December 2026 from Wikipedia's AI-cleanup pages, 23 published anti-slop rule sets and essays, major design systems, and WCAG 2.2. Sources are listed in section 9.

## How to use this file

| Section | What it covers | Can a brief waive it? |
|---|---|---|
| 1. Core principles | Twelve enduring rules | No |
| 2. My design taste | Default aesthetic, palette, type, materiality, motion, and voice for my work | Only when a project or client brand specifies a different system |
| 3. The floor (do and don't) | Honesty, function, and accessibility | No |
| 4. Do's: craft standards | Positive craft standards across colour, type, layout, motion, copy, and data | Only where good sources disagree (section 8) |
| 5. Don'ts: AI slop reflexes | Defaults models fall into when nobody chose (dated 24 December 2026) | Yes, if the brief asks for it or one project-specific sentence explains why |
| 6. Interactive states (do and don't) | All 30 screen and data states, empty, loading, errors, components, and media | No. Every state is designed or written off with a reason |
| 7. Pre-ship checklist | Ten checks before showing anything | No |
| 8. Where good sources disagree | Default calls on contested design questions | Yes, when the choice is recorded with a reason |

### Four cautions before reading

- These lists are observations, not cures. Wikipedia calls its own guide "descriptive, not prescriptive" and notes that stripping surface tells does not fix weak work underneath. The study that scored 1,590 Show HN pages found that a single pattern means nothing on its own; a page can dodge every item in section 5 and still be empty.
- Polish is fine. Wikipedia lists clean grammar and formal prose among its ineffective indicators. What gives slop away is being generic.
- Bans alone backfire. One benchmark ran 18 anti-slop rule sets across 1,600 generated pages: 6 made the output worse than no rules at all, and 11 did on a newer model. A second test found that models read "be distinctive" as "add more", and more is the slop. When a rule stops you, remove the thing. Do not swap in its nearest cousin (purple for emerald, three cards for a bento grid).
- Defaults drift. Purple gradients were the tell of 2024; cream paper with a serif and terracotta accent is the tell of 2026. Section 5 carries a date. Choosing deliberately (principle 1) is what lasts.

## 1. Core principles

Wikipedia defines slop as content "perceived as lacking in effort, quality or meaning", usually made in volume. It looks competent at a glance and fails the moment someone engages with it: reads the small text, presses a button, empties a list, or loses a connection. The cause is mechanical. A model drifts toward the likeliest answer across the widest range of cases, so its output grows "less specific and more exaggerated". Every principle below pushes the other way.

1. Choose everything. A default nobody chose is the tell, whatever this year's default happens to be. For colour, type, radius, layout, and motion, be able to state why in one sentence tied to this subject.
2. Specific or absent. Put a real fact, number, name, or screenshot in the slot, or remove the slot. Never invent content to fill space.
3. Design every state. The happy path is one state out of about thirty (section 6).
4. Everything on screen earns its place. Delete an element; if nothing is lost, it stays deleted.
5. Let the layout explain. No label, caption, or helper line should repeat what position, size, and grouping already say.
6. Importance sets size. The primary thing is bigger, heavier, and closer. Keep one primary action per view.
7. Spend boldness once. One memorable element per view, with everything around it quiet.
8. Show the real thing. Use the real product screen, real data, real logos, and real people. Never a redrawn imitation.
9. Clean, flat, and aligned. Nothing tilted, glowing, strobing, or stuck on like a sticker.
10. Work for everyone. Keyboard, contrast, zoom, touch, and reduced motion are baseline, not extras.
11. Convention for tools, point of view for marketing and media. A dashboard should look like a good dashboard; a landing page should look like its subject.
12. Check real output at full size on the real device. Run automated checks where they exist. Never call work clean from a thumbnail.

## 2. My design taste

This is my default visual direction across interfaces, tools, graphics, thumbnails, and motion. Use it directly on my own projects; on an external brand, swap the palette and display type to fit that subject while keeping the restraint, materiality, clarity, and honesty rules below.

### 2.1 Core aesthetic

- Engineered dark-studio minimalism paired with unboxed Swiss editorial restraint. Quiet, sharp, high-contrast, and built around real things.
- Monochrome structure test first: if a layout does not hold up in black and white using only typography, spacing, and alignment, colour and decoration will not rescue it.
- Plain-English visual clarity without dumbing down: every screen, label, and visual reads immediately to a smart non-developer (including at phone width) without hiding the real subject behind cartoon metaphors or leaving cryptic developer jargon untranslated.
- Two to four uncluttered elements per view with one unmistakable hero. When in doubt, remove rather than add.
- Density follows intent: compact and tight when someone is working; open and airy when someone is reading or deciding.
- The last tenth is the craft: optical alignment nudges, widow control, crisp focus rings, 320 px views, 100-character names, and checking the real output at full size. As Dieter Rams put it, "nothing must be arbitrary or left to chance."

### 2.2 Palette and surfaces

Dark obsidian studio is my default ground. Use warm alabaster light mode only when a project or user explicitly asks for light mode. Every colour carries one functional job; never tint panels decoratively.

| Role | Dark mode (default) | Light mode (opt-in) | Job |
|---|---|---|---|
| Studio ground | `#0d1018` → `#08090f` → `#050508` (flat `#111113`) | `#f6f5f0` → `#f0eee7` → `#e8e5dc` | Deep engineered backdrop with a subtle ~4–5% architectural line grid |
| Primary ink | `#f5f5f7` | `#101218` | Headlines, body text, and crisp structural hairlines |
| Secondary ink | `#8e8e96` | `#525866` | Supporting metadata, units, and quiet labels |
| Primary accent (acid lime) | `#d1ff6c` (`#0a0b1b` ink on lime) | `#d1ff6c` (`#0a0b1b` ink on lime) | Active state, primary action, confirmed or live status, single punch highlight |
| Danger accent (crimson) | `#ff4d5e` (`#f5f5f7` ink on red) | `#d92d40` (`#f5f5f7` ink on red) | Errors, warnings, failures, walls, and destructive states |
| Waiting accent (amber) | `#ffa630` | `#ffa630` | Paused or waiting state only, used sparingly |

### 2.3 Typography

- Use clean modern grotesque or geometric sans-serifs for display and UI (`Satoshi`, `Outfit`, or `Inter`), and `JetBrains Mono` strictly for real code, terminal lines, and small technical metadata.
- Set headlines, labels, and controls in sentence case everywhere. Never use Title Case spam, all-caps body copy, or wide-tracked lowercase text.
- Emphasise through weight contrast and scale rather than boxes: lighter weight on connective words, heavy bold on key nouns, and at most one word or number highlighted in the accent colour (never a whole phrase, and never stacked pill + italic + glow).
- Design detail at two sizes: one large scannable anchor (number, headline, or state) paired with small, true detail around it (a unit, hairline ruler, or field name). Keep numbers tabular, aligned, and sourced.
- High-contrast italic serif display (`Playfair Display`) paired with a bold sans kicker belongs only to intentional editorial cover lockups, never inside product UI or body screens.

### 2.4 Layout, lighting, and materiality

- Zero-box default: put naked bold typography, `1px` hairlines, monumental numbers, real screenshots, and freestanding objects directly on open ground. Separate with space first, hairlines second, surfaces last.
- Single brightest focal spot: light the one active hero clearly with directional upper-left key light and a soft grounded shadow, letting secondary and settled elements sit quietly in lower contrast. Reject flat, uniformly lit layouts where every block shouts at the same level.
- Stick to three pure materials on open ground:
  1. Unboxed Swiss typography, `1px` hairlines, real app screens, and untouched official logos.
  2. Tactile warm-white paper sheets only when earned for real proof excerpts, templates, or checklists, lighting one real line at a time, never static multi-line text slabs.
  3. Sculpted zero-text 3D objects in real materials (matte black, grey, white, brushed metal, glass under the same upper-left key light) only when illustrating an invisible concept with no real screen. Every object must pass the label-strip test: erase every word on it and a first-time viewer still recognises what it means.
- Keep everything straight, flat, and aligned. No tilted stickers, rotated stamps, frosted-glass blobs, neon glow halos, or decorative chrome.

### 2.5 Motion and copy

- Use real physics over uniform linear motion: smooth spring curves, a brief anticipation cue before an impact, and subtle follow-through settle. Never use linear code pops, cartoonish elastic bounce, or idle bobbing, breathing, or pulsing loops.
- Keep the camera or viewport calm and let the content act: one purposeful move at a time, smoothly eased, settling dead flat with zero drift, wobble, or creep.
- Hand states across physically (spatial slides, shared-element transitions, hinged reveals, or crisp cuts) rather than fade-out/fade-in slideshows. Zero strobe, flash, or bloom.
- Write in a direct, honest builder voice: plain verbs, concrete facts, clear tradeoffs, boring unmistakable button labels ("Save changes"), zero corporate hype, and zero echo headlines repeating words already visible right above.

### 2.6 Taste summary

#### Do

- Open on the real thing: real app screens, real proof excerpts, untouched official logos, and real people.
- Put naked sentence-case typography, `1px` hairlines, and freestanding visuals straight on open obsidian (or opt-in alabaster) ground.
- Light one clear focal hero per view and let everything else step back.
- Reserve acid lime for active or confirmed states and crimson for danger or failure: one colour, one job.
- Make actions literal: show the real drag, real typing, real highlight sweep, or real state change instead of an abstract diagram or a wall of text.
- Keep views to 2 to 4 clean elements and check every frame at phone width and full size.

#### Don't

- Never wrap concepts, lists, or screenshots in bordered dark-mode SaaS cards, boxes inside boxes, bento grids, floating toast bars, or stacked `01/02/03` feature cards.
- No decorative uppercase eyebrow pills (`STEP 01`, `VERIFIED`, `LIVE`), circle status dots (`●`), or invented percentage gauges and progress bars.
- Never draw fake macOS `• • •` window bars on non-terminal views, fake phone mockups, dashed `"DROP FILE HERE"` placeholders, or static dark HTML cards posing as real documentation.
- No purple-to-blue gradients, cyan-on-dark cyber glows, neon halos, rainbow borders, aurora blobs, or tilted stickers.
- Never generate flat toy boxes, glossy plastic 3D shapes, or text baked into generated images.
- Never echo the same words twice on screen or fill space with hype copy and filler badges.

## 3. The floor

No brief, deadline, or visual style waives anything in this section.

### 3.1 Honesty

#### Do

- Use real figures, quotes, names, logos, and screenshots. When a real figure is not available yet, leave a clearly marked slot for the owner and flag it in handover, or omit the slot.
- Make every button, link, and form do literally what it says. A form that reports "Sent" has sent.
- Make declining an option take no more steps than accepting it.
- Use generated images only where a real photograph or screenshot cannot exist, and inspect them at full size (section 5.6).

#### Don't

- No invented proof: metrics, testimonials, customer logos, awards, review stars, compliance badges, or case-study counts.
- Never swap a round fake for a precise-looking fake. "1,284 partners" is the same lie as "1,000+ partners" with extra decoration.
- No residue: lorem ipsum, `[Company Name]`, John Doe, Acme, `example.com`, stale copyright years, default favicons, "Built with" links, TODO notes, leaked Markdown (`**`, `##`, `---`), `utm_source=chatgpt.com` query strings, or assistant chatter ("Here is the page you asked for").
- No dark patterns: fake countdowns, "running out" claims, fake social proof, confirmshaming ("No thanks, I like paying more"), pre-ticked paid options, drip pricing, bait and switch, easy-to-join / hard-to-leave flows, or costs hidden in small print or behind hover.
- No dead controls, hand-drawn browser or terminal chrome, styled boxes posing as the product's interface, or charts filled with made-up data.
- Never generate images of real people or use AI images where accuracy matters (anatomy, maps, the product itself, technical diagrams). Lacking obvious errors is not a reason to use one.

### 3.2 Function and accessibility

#### Do

- Design every state in section 6, or write off each excluded state with an explicit reason.
- Measure contrast instead of judging by eye: at least 4.5:1 for body text, and 3:1 for large text (24 px regular, or 18.7 px bold) plus control edges, icons, and state indicators.
- Make every interactive control look interactive at rest without relying on hover or a shadow to announce itself.
- Support full keyboard navigation in logical reading order, with a visible `:focus-visible` ring (at least 2 px, 3:1 contrast against its background) never obscured under sticky bars.
- Size touch targets to at least 44 px (48 dp on Android) with no dead zones between list rows. Treat 24 px as the absolute floor for dense pointer-first tools only.
- Scale text to 200% with nothing lost, reflow cleanly with zero horizontal scroll at 320 px wide, keep zoom enabled, and set mobile inputs to at least 16 px so browsers do not auto-zoom on focus.
- Use semantic HTML: a button is a `<button>`, a link is an `<a>`, every input has a visible `<label>`, headings run in order, and the page language (`lang`) is set.
- Write alt text describing what an image communicates, and set `alt=""` on purely decorative images.
- Respect `prefers-reduced-motion` by swapping spatial movement for a simple fade, and let anything that auto-moves for more than 5 seconds be paused.
- Give every drag, swipe, and pinch a tap and keyboard alternative.
- Reserve explicit dimensions on images, video, and late-loading regions so cumulative layout shift stays at or below 0.1.
- Pull colours, sizes, and spacing from design tokens.

#### Don't

- Never use colour as the sole indicator of meaning, state, or error.
- Never use a placeholder as a field label.
- Never flash anything more than three times per second, or carry information through motion alone.
- Never hide any function strictly behind hover.
- Never scatter one-off hex values or arbitrary pixel overrides inside components.

## 4. Do's: craft standards

Positive craft standards to build by. Where good sources disagree, this section uses the defaults in section 8.

### 4.1 Colour and depth

- Keep interfaces mostly neutral, with one primary accent reserved for actions and meaning.
- Build the token palette before designing layouts: 8 to 10 neutrals, one or two hues with 5 to 10 steps each, and a few semantic colours used sparingly. OKLCH gives even steps.
- Keep one colour bound to one meaning: if the accent marks clickable actions, keep it off non-interactive decoration.
- Cast all shadows from one shared light direction. Layer two or more soft shadows instead of one harsh drop shadow, increase offset and blur at lower opacity for higher elevations, and tint shadows subtly toward the surface beneath.
- Design dark mode as its own palette rather than an inversion: dark base, lighter raised surfaces, lighter and slightly less saturated accents, `color-scheme` declared, and bright white-backed images gently dimmed.

### 4.2 Typography

- Set web body text between 16 and 20 px, and never below 12 px anywhere. Establish body size first, then derive the scale.
- Keep reading lines between 45 and 75 characters (`max-width` near `65ch`), sized in `ch` or `rem`.
- Use unitless line-heights: 1.3 to 1.5 for body text and 1.05 to 1.2 for large headings (line-height tightens as size increases).
- Stick to one type scale with three or four sizes and two weights per view. Avoid weights under 400 for interface text, and never shift font weight on hover.
- Use at most two typefaces, each with one clear role.
- Restrict all-caps to short strings under one line with 5 to 12% extra letter-spacing. Never add tracking to lowercase body copy.
- Use real typographic characters: curly quotes and apostrophes, proper dashes, the ellipsis character (`…`), and non-breaking spaces between numbers and units.
- Use tabular figures (`font-variant-numeric: tabular-nums`) wherever numbers compare vertically or change over time.
- Load true font weights and italics rather than letting the browser synthesise faux bold, italic, or small caps.
- Keep heading depth to three levels at most. Separate headings with space before adding size, use bold before italic, and do not underline headings.

### 4.3 Spacing and layout

- Pull every gap and padding value from a single spacing scale; an off-scale value is a bug.
- Keep spacing tighter inside a group than between groups, and give headings roughly double the space above them as below them.
- Establish separation with space first, a surface shift second, and a border last.
- Align every edge to another edge, then nudge optically by a pixel where the eye disagrees with the ruler.
- Match nested corner radii mathematically: inner radius equals outer radius minus the gap. A child element is never rounder than its parent.
- Cap content width so line length stays readable, and design upward from a single column on small viewports.
- Never place important content inside a box shaped like a banner advert; users skip banner-shaped blocks automatically.

### 4.4 Hierarchy

- Keep one primary action per view (solid fill). Make secondary actions outlined or quiet, and tertiary actions look like plain links.
- Run the squint test: blur the view by 5 to 10 px and verify that groups and the primary focus still read immediately.
- Make data louder than its label: "12 left in stock", not "In stock: 12".
- Reduce choices so decisions happen faster, and clearly recommend one option where appropriate.
- Follow established UI conventions unless breaking them gives the user a clear benefit they will thank you for.

### 4.5 Motion

- Keep standard transitions between 150 and 250 ms, and almost always under 300 ms. Run exits slightly faster than entrances; only large surfaces travelling across the screen need longer.
- Use ease-out for entrances and responses to user input. Never use linear easing on interface controls.
- Never scale elements in from `0`: start at `0.9` or higher. Scale pressed controls subtly to around `0.97`, and grow menus or popovers from the control that triggered them.
- Make every transition interruptible and redirectable mid-flight.
- Skip animation on keyboard-triggered actions and on high-frequency controls used hundreds of times a day.

### 4.6 Touch and responsive

- Wrap hover rules inside `@media (hover: hover)` so touch devices never get stuck hover states.
- Respect hardware safe areas (`env(safe-area-inset-*)`) and platform UI overlays.
- Use fluid type via `clamp()` with a `rem` term so text scales with user browser preferences, and adapt components with container queries.
- Inspect every screen at phone, laptop, and ultra-wide widths.
- Treat speed as design: largest contentful paint within 2.5 seconds, and interaction response within 200 ms.

### 4.7 Copy

- Use sentence case, put the most important word first, and stick to one term per concept everywhere in the product.
- Place short labels above form fields, without trailing colons, and keep them visible at all times.
- Format numbers with explicit units in the user's locale, and show currency with either zero or two decimals consistently (never a mix).
- Replace vague links and prompts ("Click here", "Are you sure?") with concrete actions.

### 4.8 Data and tables

- Strip non-data ink: heavy borders, unnecessary fills, and noisy grid lines.
- Right-align numbers that are compared across rows, and make the first column a human-readable name rather than an internal ID.
- Label data series directly on the chart instead of forcing the eye back and forth to a separate legend.
- Cap categorical palettes at seven colours and put everything outside the main point in neutral grey.
- Start bar charts at zero, and state the chart's takeaway in plain words directly above it.
- Use a table when people look up exact values; use a chart when they compare shapes or trends.

## 5. Don'ts: AI slop reflexes

Dated 24 December 2026. Every row below is a reflex models produce when nobody chose. A pattern may stay only when the brief or brand explicitly asks for it (for example, a brand whose real identity is near-black with acid lime keeps it). Otherwise remove it and decide again from the subject.

Most frequently cited tells across 23 sources:

| Reflex | Sources citing it (of 23) |
|---|---|
| Purple or indigo gradient | 20 |
| Row of identical icon cards | 17 |
| Unchosen Inter or system display font | 14 |
| Neon glow on dark backgrounds | 13 |
| Emoji used as UI icons | 12 |
| One uniform corner radius on everything | 12 |
| Small tracked label above every heading | 10 |
| Cream "tasteful" paper + serif + terracotta palette | 10 |

### 5.1 Colour

| Don't (AI reflex) | Do instead |
|---|---|
| Indigo or violet accent; purple-to-blue or purple-to-pink gradients (`#6366F1`, `#8B5CF6`, `#667eea` → `#764ba2`) | Choose one anchor hue from the brand, product, or subject and use it solid |
| Swapping purple for emerald or teal by reflex | Return to the subject and make a real colour choice |
| Cream paper (`#F4F1EA`, `#faf8f5`) paired with a high-contrast serif and terracotta or sage accent by default | Change one axis at a time: the accent first, the paper ground second, the display face last |
| Near-black with an acid-green or vermilion accent by habit | Use it only when it is the chosen brand identity |
| Permanent dark mode with mid-grey body text and cyan or purple accents | Use dark mode only when chosen, and verify 4.5:1 contrast on body text either way |
| Gradients clipped into headline or stat text | Solid colour; build emphasis with size and weight |
| Coloured glows, neon text-shadows, glow rings, or animated rainbow borders | One neutral shadow from one light direction, or no shadow at all |
| Floating blobs, orbs, aurora or mesh washes, or a radial spotlight behind the hero | A solid, deliberate surface so the content is the hero |
| Five accent colours fighting at equal strength | One dominant ground, one accent with a clear job (~10% of the view), and neutrals |
| Colour tokens named `gradient-start` and `gradient-end` | Semantic tokens named for their role: `text`, `surface`, `action`, `danger` |
| Untouched framework greys (default Tailwind slate or zinc) | Chosen neutrals, subtly tinted toward the anchor hue where appropriate |
| Grey text sitting on a coloured background | A darker or lighter step of the same hue, contrast-measured |

### 5.2 Typography

| Don't (AI reflex) | Do instead |
|---|---|
| Inter, Roboto, Arial, Open Sans, Poppins, Geist, or the system stack used unthinkingly as a display face | Name the typeface and its reason: one display face with subject character and one readable body face |
| Reflexively escaping to Space Grotesk, Instrument Serif, Fraunces, Playfair, Syne, or Plus Jakarta Sans | Apply the same bar: tie the choice directly to the subject or brand |
| Highlighting one word of a headline in italic, a second font, or decorative colour | Set the whole headline cleanly one way unless a deliberate brand rule calls for a single-word accent |
| A small tracked all-caps eyebrow label or "01" marker above every heading | Delete it; let the heading name the section |
| A pill badge floating above the main hero heading | Delete it, or put the news directly into the headline |
| Monospace text on anything that is not code or figures | Use the body typeface |
| Uniform 400–500 weights with sizes only one notch apart | Clear steps of at least 1.25× between roles and two distinct weights |
| A full-sentence display headline wrapping to five lines | Cut words so display headlines stay within three lines |
| Emoji used as icons, bullet markers, heading prefixes, or nav items | One consistent icon family at one stroke weight, or no icons at all |
| Sparkle icons (`✨`) as decoration or as the only indicator of AI | Use plain words |
| Centring every heading, paragraph, and block | Left-align body copy; centre only short single lines where layout calls for it |
| Title Case On Every Heading | Sentence case everywhere, unless the brand locks another convention consistently |
| Scattered bold "key takeaways" or bullets all opening with a bold label and a colon | Plain, direct sentences; reserve bold for the one thing that truly needs it |
| A single orphan word sitting alone on the last line | Apply `text-wrap: balance` on headings and `text-wrap: pretty` on body copy |

### 5.3 Layout and components

| Don't (AI reflex) | Do instead |
|---|---|
| Default landing-page template order: hero, logo wall, three features, testimonials, stats, pricing, FAQ, final CTA | Start from what the page is for and what the reader needs first; choose only sections that serve that |
| Centred hero stack: pill badge, big headline, subtitle, two buttons | Open with the most characteristic thing in the subject's world, usually the real product at work |
| A row of identical icon + title + blurb cards | Show one real screen, one real result, and the feature that matters most at full width |
| An icon trapped inside a tinted rounded square above every heading | Place the icon beside the heading in one colour, or drop the icon |
| A coloured vertical stripe down one side of a card | Use a full border, a quiet surface tint, or nothing; reserve side stripes for real alerts |
| Cards inside cards, or putting every group inside a rounded, bordered, shadowed box | One layer of containment at most; group with space and type, and box only bounded actionable objects |
| One corner radius on every element, or pills everywhere | A radius scale by role, with inner radius equal to outer radius minus the gap |
| Pairing a hairline border and a wide soft shadow on the same card | Choose one: a crisp edge or subtle elevation |
| Glassmorphism and `backdrop-filter: blur` by default | Use at most once, only where real content scrolls beneath it |
| Untouched UI-kit defaults (`rounded-lg border bg-card shadow-sm`, `p-6` everywhere) | Define your primary, neutral ramp, radius, and spacing first so a screenshot does not look like kit docs |
| Numbering sections `01`, `02`, `03` where order does not matter | Reserve numbers for true sequences |
| Generic stat banners ("10K+ users, 99.9% uptime, 4.9 stars") | Put each real figure inside the sentence it actually proves |
| Status dots, `LIVE` badges, and pulsing rings on static content | Reserve badges for genuine exceptional states |
| Pills, chips, and tags attached to every item | Plain text; use tags only when users filter by category |
| Decorative dot grids, stripes, or dithering for texture | Keep grids strictly on canvases, maps, studio backdrops, or measuring surfaces |
| Gluing an arrow onto every link, or chaining metadata with middle dots | Plain, scannable link text and clean spacing |
| Dashboards opening with a KPI-card grid, an internal hero banner, sidebar promos, quota bars, or helper text on every control | Drop the user straight into the task and show controls only when needed |
| One uniform spacing value everywhere, or arbitrary unscaled gaps | One spacing scale: tight inside groups, generous between groups |
| Identical density and visual rhythm from top to bottom | Let density follow importance |

### 5.4 Motion

| Don't (AI reflex) | Do instead |
|---|---|
| Fade-and-rise scroll reveal on every section down the page | One orchestrated moment (a load sequence or a single key reveal); let the rest appear directly |
| Lift, scale, or glow on every card hover | One quiet signal per interactive element: a colour or fill shift over 100 to 200 ms |
| Bounce or elastic easing on interface controls | Clean ease-out |
| Causeless loops: pulsing dots, spinning rings, bouncing arrows, marquees, blinking cursors where nothing types, pointer-following glows, or animated gradients | Motion stops whenever nothing is changing |
| Stacked parallax or hijacked scrolling | Native browser scroll |
| A headline that types itself character by character | Render the headline immediately |
| Content hidden at `opacity: 0` until a reveal script runs | Keep content visible by default; motion enhances, never gates |
| 600 ms routine actions, `transition: all`, or animating `width`, `height`, `top`, or `left` | 100 to 250 ms animating GPU-composited `transform` and `opacity` only |
| Confetti or celebratory toasts for routine actions the user can already see | Nothing; the visible result is the confirmation |
| Stripping all motion out of fear | Keep the one purposeful moment and immediate feedback on user actions |

> **The motion test:** Does this movement communicate a state change or guide attention to the next important element? If neither, cut it.

### 5.5 Copy

Interface copy is design. Most patterns below come from Wikipedia's field guide, which notes that writing tells shift over time: heavy dash use is now a historical tell, while prose using only commas and full stops is emerging as a tell of its own.

| Don't (AI reflex) | Do instead |
|---|---|
| Interchangeable headlines ("Build faster. Ship smarter.", "Your all-in-one platform", "Scale without limits") | Name the user, the problem, and the concrete outcome in words only this product could use |
| Claim buzzwords: elevate, unlock, unleash, empower, harness, supercharge, seamless, effortless, cutting-edge, revolutionary, world-class, game-changing, robust, next-generation, leverage, reimagine | Use the specific verb and noun for what it literally does |
| High-density stock words: delve, tapestry, testament, pivotal, crucial, vibrant, showcase, underscore, foster, landscape (as an abstraction) | Use the plain everyday word |
| Stock openers and fillers: "In today's fast-paced world", "Unlock the power of", "The future of X is here", "Trusted by teams worldwide", "Ready to transform your X?" | Cut them completely |
| Formulaic contrast rhythm: "Not a tool. A platform.", "It's not just X, it's Y", "X rather than Y", "No forms, no waiting, just results" | State the second half plainly |
| Grouping everything into threes by habit | Use the actual number of items |
| Tacked-on `-ing` participle tails ("…, ensuring a seamless experience") | Stop at the concrete fact |
| Inflated verbs: "serves as", "stands as", "boasts", "offers", "utilize", "authored" | Use "is", "has", "use", and "wrote" |
| Inflated importance: "a testament to", "plays a pivotal role", "an evolving landscape" | State the plain fact |
| Vague attribution: "experts say", "industry reports", "widely regarded" | Name the source, or cut the claim |
| Self-narrating UI ("100% client-side processing"), hints repeating button labels, or helper text on obvious controls | Delete it |
| Vague buttons: Submit, OK, Continue, Learn more, Get started | Verb + noun naming the exact outcome: "Save changes", "Create invoice" |
| Assistant voice inside product copy: "Certainly!", "I hope this helps", "Let me know", or scripted service-desk apologies | Never |
| Hedging filler: "It's important to note", "may vary", "based on available information" | State the condition directly or cut it |
| Summary closers ("In summary", "Overall") or a tidy quip ending every paragraph | Stop when the information ends |
| Using a dash as a drum roll before every punchline | Use the punctuation the sentence actually calls for |
| Vague changelogs ("enhanced", "streamlined", "refined", "improved clarity") | Name specifically what changed |
| Placeholder cast: John Doe, Sarah Chen, Acme, Northwind, Lumen | Real names with permission, or clearly labelled sample data |

Wikipedia's field guide also notes what natural human prose keeps: plain "is" and "has", everyday verbs, definite claims ("the first", "the only"), and the occasional "very" or "perhaps".

### 5.6 Imagery and icons

| Don't (AI reflex) | Do instead |
|---|---|
| Generic stock photos: teams around laptops, handshakes, or metaphors standing in for abstract ideas | Show the real product, real people, real environment, or use no image |
| Glossy 3D blobs, floating abstract shapes, or flat Corporate Memphis figures with long limbs and tiny heads | Use an image only when it carries concrete information |
| Crude hand-coded SVG illustrations | Use a real asset, or omit it |
| Generating an AI image where a real photo or screenshot exists | Shoot the photograph or capture the real screen |
| Recycling the same six icons everywhere (sparkles, bolt, shield, tick, bar chart, arrow) | Use an icon only when it means that literal thing, with its label visible |
| Blowing up 16–24 px UI icons three or four times their drawn size | Use icons at their native optical size, or choose artwork drawn large |
| Mixing icon libraries and inconsistent stroke weights | Stick to one icon family throughout |
| Redrawn imitations of a product's UI, tabs, or chips | Crop or zoom the real screen; if it must be rebuilt for clarity, rebuild it faithfully with nothing cut off |

#### Full-size check for justified AI images

When a generated image is genuinely justified, inspect it at 100% scale before showing it to anyone:

- Read every piece of text and every logo rendered inside the image.
- Count fingers, limbs, stars, rings, and anything else with a known count.
- Inspect the background closely: small faces, objects, and background text fail first.
- Check for neighbouring shapes melting into one another.
- Verify that shadow directions agree, skin does not look waxy, and the frame carries no uniform yellow cast.
- Compare it directly against the real product, location, or subject.

### 5.7 Slides, graphics, thumbnails, and video

Evidence in this area is thinner than for web UI, and much of it comes from tool vendors.

| Don't (AI reflex) | Do instead |
|---|---|
| Slide titles written as bare topic labels ("Market overview") | Write a headline stating the concrete takeaway |
| Forcing every list into three icon cards or repeating one grid across every slide | Match each slide's layout to what it actually says |
| Italic serif tail on a sans title, coloured bar + caps mini-label on every block, or rows of oversized stat tiles | One type system, one background, at most two accents, and one clear point per slide |
| Unsourced numbers floating on a slide | Put the source right beside the number |
| Clickbait thumbnail formula: shocked face, red arrow or circle, bold yellow text, oversaturated backdrop | One clean strong frame showing the real result with minimal words |
| Generic AI video look: dark background, glowing headline, soft gradient blob, pill buttons | Real typography, real screenshots or footage, and grounded studio lighting |
| Every element fading and sliding in on the same spring so every scene feels identical | Choreograph what moves, in what order, and at distinct depths and speeds |
| Filling empty frames with big text because real assets were not gathered | Gather or build the real assets; a scene should be shown, not written |

#### Timeline rules for motion and video

- Keep elements straight and grounded: no tilted labels, crooked stamps, slashes, or shaking text.
- Avoid strobes, flashes, and bloom, especially in openers. Build impact through scale, weight, and placement.
- Show a product's real, untouched logo the first time it is named.
- Keep the camera calm while objects act: one camera move per beat, with a clean hold after landing so the frame can be read.
- Judge every scene at full size inside the exact crop and safe areas the viewer will see, with the platform's own overlay UI on top.

## 6. Interactive states

A screen is all of its states. Work that covers only the full, loaded screen is unfinished, no matter how polished that single view looks. Seven of the 23 anti-slop sources flag missing states as a prime tell of generated UI: "AI nails the happy path every time. What it skips is everything around it."

### 6.1 Core state rules

1. For every screen and data region, each state in section 6.2 either has a design or a written exclusion ("cannot happen here because…").
2. States never impersonate one another. Never show "No records" while data is still loading, never show an empty state during an outage (users assume their data was deleted), and never leave a spinner turning forever after a request fails.
3. No dead ends. Every state offers a clear next step or a way back.
4. Write every state from its cause, never from the component. One table needs at least three distinct messages: never used yet, filtered to zero matches, and failed to load.
5. Design the transitions between states as carefully as the states themselves. Content replacing a skeleton must not jump, and a refresh must never blank what someone is reading.

### 6.2 All 30 screen and data states

| # | State | Do | Don't |
|---|---|---|---|
| 1 | First run (blank slate) | Explain what will live here, why it helps, and offer one clear starting action (or sample/preview content) | A bare "No items yet", or product jargon a new user has not learned |
| 2 | Empty: user cleared it | Short acknowledgement and a logical next step; stay brief if seen often | A big celebration every single time |
| 3 | Empty: nothing to report | Plain statement that nothing needs attention | Warning styling or invented next steps |
| 4 | No results (search or filter) | State nothing matched, keep the query visible and editable, and offer clear routes forward (clear filters, fix spelling, close matches) | Jokes, puzzled mascots, faint tiny grey text, or user blame |
| 5 | Loading: first load | Follow section 6.4 | Showing "No data" before the response arrives |
| 6 | Loading: refresh | Keep existing content visible while refreshing; show last-updated time where freshness matters | Blanking the screen to reload |
| 7 | Loading: more items | Visible loading row or "Load more" button showing how many items are loaded out of the total | Unsignalled infinite scroll, or an unreachable footer |
| 8 | Stale or updated in background | Stale indicator or last-updated timestamp; for reading views, offer a manual refresh prompt | Silently swapping content mid-read so the user loses their place |
| 9 | Partial or sparse | Layout that holds up cleanly with one item or a half-filled profile, plus a gentle nudge toward completion | A layout that only looks right with twelve items |
| 10 | Ideal | Use as the reference state all other states resolve toward | Designing only this state |
| 11 | Overflow and dense | Wrap or truncate long names with full text accessible; paginate or virtualise past ~50 rows | Clipped menus, truncated titles/labels/errors, or overlapping text |
| 12 | Degraded: partial page failure | Keep the working page intact; mark only the failed region with what failed and a retry action; hide counts that cannot be computed | Showing an empty state for existing data, a full-page error for a side panel, or "0" when the count is unknown |
| 13 | Field or form error | Follow section 6.5 | Leaving errors vague or detached from fields |
| 14 | Server failure | State the fault is on the service's side, what happened to the user's work, and what to do next | Raw HTTP status codes, "Oops", or "Technical difficulties" |
| 15 | Timeout | Show a clear failure at the timeout limit with a retry control | An endless spinner |
| 16 | Not found | Plain "Page not found", prompt to check the URL, and routes onward (search, home, likely matches) | "404" as the only headline, or jokes |
| 17 | No permission | State clearly that access is missing and name who grants it or how to request it | Field-style validation errors, or a sign-in loop that changes nothing |
| 18 | Rate limited | Say they need to wait and for how long, then restore the control automatically | A generic error or silence |
| 19 | Offline or poor connection | State the offline status in words, show what still works and cached data, queue edits safely, and say whose side the fault is on | An icon or colour alone, a blocking launch alert, or discarded input |
| 20 | Back online, syncing | Confirm reconnection and clearly show whether queued changes synced | Silence |
| 21 | Success | State the outcome, what happens next, and give a record the user can return to | Redundant success banners for visible changes, or confetti for routine work |
| 22 | Unsaved changes | Warn before navigating away when work would be lost; autosave wherever possible | Silent data loss |
| 23 | Read-only or locked | Full-contrast readable text with no edit cues, plus the reason (who holds the lock or until when) | Faint grey "disabled" styling on text people need to read |
| 24 | Session expiring or expired | Warn with time remaining, offer a single extend action (at least 20 seconds to act), and restore unsaved work after re-signing in | Silent sign-out that wipes a half-filled form |
| 25 | Tab out of date | Show a clear banner prompting a refresh | Stale controls that silently fail when clicked |
| 26 | Planned downtime | Give exact day, date, and return time, plus any interim alternative | "Maintenance" with no timeframe |
| 27 | Plan gate | Explain the higher-tier feature, its benefit, the price before checkout, and current usage before hitting limits ("2 of 3 seats used"); return the user to where they started | A bare padlock or shaming upgrade copy |
| 28 | Sign-in gate | Explain what signing in gives, and ask as late in the journey as possible | A login wall before showing any value |
| 29 | Setup required | Explain why setup is needed and present the first step clearly | A blank broken feature |
| 30 | Launch | First frame resembling the real landing screen | A logo splash screen with a spinner |

### 6.3 Empty states

Every empty state answers three things: what this space is, why it is empty, and one working action from where the user stands. A secondary link and an illustration are optional.

> **The empty-state test:** Delete the illustration. If the state still states those three things clearly, it passes. A centred icon over "No items yet" fails.

#### Do

- Keep the title to about five words with no full stop, followed by one or two sentences that do not repeat the title.
- Label the button with a concrete verb and noun ("Create order", not "New" or "Get started").
- Frame copy positively or with "yet" so users never feel behind for not having used a feature.
- Match tone to cause: instructional on first run, a brief nod when cleared, neutral when nothing matched.
- Replace the whole empty element: an empty table drops its header and footer so users do not read column headers over nothing.
- Use text only when space is tight or several widgets are empty together, keeping one primary button on the screen rather than one per empty widget.

#### Don't

- Never flash an empty state before real data arrives.
- Never write "Nothing to see here" or use puns where helpful guidance belongs.
- Never apply warning colours to routine emptiness, or playful artwork when emptiness is actually an error.
- Never store the only copy of important instructions inside an empty state, because empty states vanish once used.

### 6.4 Loading states

| Expected wait | Show |
|---|---|
| Under 100 ms | The pressed control state and nothing else |
| 100 ms to 1 s | Nothing extra; still acknowledge the press within ~100 ms |
| 1 to 3 s | A skeleton when the final layout is known, or a local spinner where content will land |
| 3 to 10 s | Plain words stating what is happening, plus measured progress wherever measurable |
| Over 10 s | Percentage or steps completed, a time estimate, a way to cancel, and the ability to do other work |

#### Do

- When duration is unknown, delay showing an indicator by 150 to 300 ms (so fast responses stay clean) and keep it visible at least 300 to 500 ms once shown so it never flickers (common practice, not study-backed).
- Mirror the final layout accurately in skeletons: same blocks, sizes, and line counts, while rendering static chrome like page titles as real text from frame one.
- Place indicators directly where content will arrive, stream items in as they complete, and show honest measured progress.
- Describe the live operation in words ending with an ellipsis character ("Uploading photo…", then "Photo uploaded").
- Keep submit buttons enabled until clicked; while in flight, preserve label and width, show progress, ignore duplicate clicks, and guard duplicates server-side.
- Use optimistic updates only for small reversible actions (like, save, reorder) with clean rollback and visible error reporting on failure.
- Show an indicator immediately when an assistant or live stream begins responding.
- Set `aria-busy` on updating regions, announce start and completion via a pre-mounted `role="status"` node, group skeleton announcements into one, and retain subtle movement on spinners under reduced motion so they do not read as frozen.

#### Don't

- Never use skeletons inside toasts, menus, modals, or buttons; no frame-only shells with blank centres; and no skeletons for uploads or conversions (use progress bars).
- Never put multiple spinners in one view, full-page spinners on normal loads, or blocking overlays unless the entire app is genuinely unusable.
- Never hold back an entire list waiting for the slowest item, or fake progress bars that race to 90% and stall.
- No vague labels like "Loading" or "Please wait".
- Never use optimistic updates on payments, sends, bookings, permission changes, or anything costly to undo.

### 6.5 Error states

State what happened and what to do next, in plain words, right beside where it occurred.

#### Rewrite examples

| Don't write | Write instead |
|---|---|
| "Invalid API key" | "Your API key is incorrect or expired. Generate a new key in account settings." |
| "That password is too short" | "Choose a password with at least 8 characters" |
| "This field is required" | "Enter your name" |
| "Oops! Something went wrong" | "We could not save your changes. Check your connection and try again." |
| "We apologise for any inconvenience this may have caused" | The actual fault and next step (one plain "sorry" on a service-failure page is enough) |

#### Do: wording, placement, and recovery

- Reuse the exact words of the field label: an instruction for an empty field, and a concrete rule for a constraint ("Name must be 35 characters or fewer").
- Match severity to impact: inline beside a field, a banner for a region, a full page only when main content is unavailable, and a modal only when work must stop.
- Give every error a clear route forward: retry, edit, contact support, or go back. Use "Something went wrong" only when the cause is genuinely unknown, always paired with a next step.
- Place field errors right next to their fields. On failed submission, add a top summary listing every error in the same wording with links to each field, without relying on the summary alone.
- Preserve every character the user typed, allow pasting, and accept harmless stray spaces, hyphens, or brackets.
- Validate on submit by default, then clear each error the instant it is fixed. Validate on blur only when a filled field has a strict format.
- Keep submit buttons enabled so pressing them surfaces errors; disable only while a request is in flight. If any other control must be disabled, state why directly beside it.
- Retry failed reads automatically with backoff, never retry unauthorised requests until credentials change, and offer extra help after the same error occurs three times.

#### Do: destructive actions, timed messages, and accessibility

- Prefer undo over confirmation dialogs for anything reversible so users are not trained to click through warnings blindly.
- Reserve confirmations for serious, irreversible actions: name the exact object and consequence, and label buttons with explicit actions ("Delete file" / "Keep file", never Yes / No). Keep typed-name confirmation for the highest-risk actions only.
- Reserve toasts for non-critical confirmations also visible elsewhere. When timed, keep them visible at least 5 seconds, or 10 seconds if they include an action.
- Express errors in plain text naming the field and fault, paired with an icon and colour (never colour alone).
- Set `aria-invalid` only after validation runs, bind messages with `aria-describedby`, pre-mount `role="alert"` containers without stealing focus, and move focus to the summary or first invalid field after a failed submit.

#### Don't: error anti-patterns

- Never use "Oops", "Uh-oh", or jokes on errors users may encounter more than once.
- No bare jargon like "invalid", "illegal", "forbidden", "you forgot", or "an error occurred" standing alone.
- Never show raw status codes, stack traces, or "Error 329347" as the primary message (place reference codes quietly beneath for support).
- Never blame the user, create a wall of red, hide errors inside tooltips, or auto-dismiss errors on a timer.
- Never clear a form on error, block paste, or raise validation errors on focus, on untouched fields, or mid-keystroke.
- Never style a destructive button as the default primary action before the confirmation step.
- Never put required reading, errors, or exclusive actions inside auto-dismissing toasts.

### 6.6 Component states

Every interactive component requires these states in light and dark mode, verified at 200% text size.

| State | Applies to | Rule |
|---|---|---|
| Rest | All | Clearly looks interactive; text passes 4.5:1, control edge 3:1 |
| Hover | Pointer devices | Wrapped in `@media (hover: hover)`; higher contrast than rest; no weight shift that moves layout |
| Focus-visible | All | Visible ring at least 2 px wide at 3:1 contrast; never removed without an equal replacement |
| Pressed | All | Visual feedback within 100 to 150 ms; visually distinct from selected |
| Selected, checked, open | Selectable controls | Indicator passes 3:1 and never relies on colour alone |
| Indeterminate | Checkboxes, trees | Shown whenever child items are mixed |
| Loading | Async controls | Keeps label and width intact; ignores duplicate presses |
| Disabled | Rare | States the reason beside it; prefer enabled with validation, read-only, or hidden |
| Read-only | Editable controls | Full-contrast readable text, no edit cues, still keyboard-reachable |
| Error | Inputs | Icon, plain-English message, and border tied via `aria-describedby` |
| Success | Inputs | Used only when genuinely helpful (such as "Username available") |
| Dragged | Draggable items | Clear lifted appearance plus tap and keyboard alternatives |
| Visited | Content links | Visually distinguishable from unvisited links |

### 6.7 Ugly data test set

Clean sample content hides bugs. Test every screen against data built to break it before calling it done:

- `0`, `1`, `2`, `50`, and `1,000+` items
- A 1-character name and a `100+`-character name
- A single unbroken 40-character string
- A missing image and a broken image
- `null`, `0`, negative, and very large numbers
- Short labels stretched to 3× length (translated UI labels routinely run 2–3× longer than English)
- Right-to-left (RTL) text
- 320 px narrow viewport and ultra-wide desktop viewport
- 200% zoomed text and dark mode
- Keyboard-only navigation
- Throttled network and a connection drop mid-task
- Browser Back after form submission, and rapid double-clicks on submit
- Session expiration midway through completing a form

### 6.8 Non-interactive media (slides, video, and graphics)

Slides, video, and static graphics have no loading or error states, but any frame can be paused and read as a still:

- Inspect frame zero, every settled hold, and the final frame as full-size stills.
- Never leave an empty second where nothing appears or changes. A dead beat is an undesigned empty state.
- Show real working content on every device screen inside a frame, never a blank display.
- Keep all readable text inside platform safe areas, verified with the platform's own buttons and caption overlays drawn on top.

## 7. Pre-ship checklist

Run all ten checks before showing work to a user or reviewer:

- [ ] 1. **Reasons.** Write one project-specific sentence explaining colour, type, layout, and motion. If a sentence could fit any project, it was a default.
- [ ] 2. **Deletion.** Toggle off every label, badge, icon, border, shadow, and animation one by one; keep only what is genuinely missed.
- [ ] 3. **Truth.** Verify every number, name, logo, quote, and screenshot is real and no placeholder residue survives.
- [ ] 4. **States.** Walk all 30 states in section 6.2 for each screen and run the ugly data test set (section 6.7).
- [ ] 5. **Access.** Tab through by keyboard, measure contrast, scale text to 200%, narrow to 320 px, and enable reduced motion.
- [ ] 6. **Reflexes.** Audit the output against section 5; remove every match or write its project-specific reason.
- [ ] 7. **Squint.** Blur the view; confirm the primary element still dominates immediately.
- [ ] 8. **Full size.** Inspect real output on the target device or exact export crop with platform UI overlaid.
- [ ] 9. **Copy.** Read every string aloud once; rewrite or cut any sentence that could sit unchanged on a competitor's page.
- [ ] 10. **Report.** State plainly what you checked, what you did not check, and what you could not verify.

## 8. Where good sources disagree

Use the default in the third column, or pick another position and note why.

| Question | Positions | Default here |
|---|---|---|
| Line length | Butterick 45–90; Bringhurst 45–75; GOV.UK ≤75; WCAG AAA ≤80 | 45 to 75 characters |
| Contrast method | WCAG 2.2 ratios; APCA (stronger in dark mode); WCAG 3 Sept 2026 draft still unsettled | WCAG 2.2 AA as gate, APCA as second check in dark mode |
| Motion length | Freiberg ≤200 ms; Kowalski <300 ms; NN/g 100–500 ms; Material up to 1,000 ms | 150 to 250 ms |
| Exit easing | Material accelerates out; Kowalski argues ease-in has no place in UI | Ease-out both ways, exits slightly shorter |
| Capitalisation | GOV.UK and Polaris: sentence case; Vercel: Title Case house style; Apple: either consistently | Sentence case |
| Dark by default | NN/g: normal vision performs better in light, offer dark as option; Apple: follow system | Follow system; light when forced to pick for general audiences (obsidian dark for my own brand) |
| Validation timing | GOV.UK: submit only; Carbon: on blur; Smashing: clear early, complain late | Validate on submit, clear each error immediately on fix |
| Disabled submit button | Most systems: never; Carbon: acceptable on short forms | Keep enabled |
| Toasts | Primer: avoid completely; others: 4 to 10 seconds | Non-critical confirmations only |
| "Something went wrong" | NN/g and Primer reject it; Vercel and Polaris permit it with an action | Only when cause is unknown, always with a next step |
| Humour in empty/error states | Hurff and Atlassian reward cleared lists; NN/g urges extreme caution | None on errors or no-results; light at most on cleared work |
| Skeleton scope | NN/g: full pages only; Fluent and Carbon: sections and tables | Anywhere final layout is known |
| Waits of 3 to 10 seconds | Primer and Fluent: measured progress; NN/g: indeterminate loop acceptable up to 10 s | Measured whenever measurable |
| Pure vs tinted black | One set flags pure `#000`; another flags tinted near-black as an AI tell | Choose intentionally and record the token |
| Glass, bento grids, mesh fills | Cited across several lists; a 3,033-comment Reddit study found them contested | Allowed only with a concrete reason (off by default in my taste) |
| Accent stripe, icon in tinted square | Refactoring UI recommended both in 2018; 2026 lists rank both as strong tells | Treat as tells; side stripe for real alerts only |
| Fonts as the cure | A 2025 guide recommends Space Grotesk and Fraunces; 2026 lists flag both | No universal recommended font; repeated cures become the next default |
| General cure | One camp: "make normal UI"; the other: commit to a strong point of view | Convention for tools; point of view for marketing and media |

## 9. Sources

All sources read on 24 December 2026. Tell counts in section 5 are out of 23 sources and accurate to roughly ±2; several sources cite each other, so they are less independent than raw counts imply.

### Wikipedia

- [AI slop](https://en.wikipedia.org/wiki/AI_slop)
- [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), with its [Style](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style) and [Markup](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Markup) subpages
- [Wikipedia:Signs of AI use in comments](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_use_in_comments)
- [Wikipedia:WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup)
- [Wikipedia:Image use policy, AI-generated images](https://en.wikipedia.org/wiki/Wikipedia:Image_use_policy#AI-generated_images)
- [Wikipedia:Marketing buzzspeak](https://en.wikipedia.org/wiki/Wikipedia:Marketing_buzzspeak)
- [Dark pattern](https://en.wikipedia.org/wiki/Dark_pattern), [Corporate Memphis](https://en.wikipedia.org/wiki/Corporate_Memphis), [Flat design](https://en.wikipedia.org/wiki/Flat_design), [Neumorphism](https://en.wikipedia.org/wiki/Neumorphism), [Glassmorphism](https://en.wikipedia.org/wiki/Glassmorphism), [Banner blindness](https://en.wikipedia.org/wiki/Banner_blindness)

Wikipedia has no page on generated interface aesthetics or spotting AI-generated images; those rules draw from the sources below.

### Anti-slop rule sets, measurements, and essays

- [Anthropic frontend-design skill](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) and [Prompting for frontend aesthetics](https://github.com/anthropics/claude-cookbooks/blob/main/coding/prompting_for_frontend_aesthetics.ipynb)
- [Adrian Krebs, design slop on 1,590 pages](https://adriankrebs.ch/blog/design-slop/) and [Design Slop Cop](https://github.com/AdrianKrebs/design-slop-cop)
- [Impeccable](https://impeccable.style/slop) and its [rule file](https://github.com/pbakaus/impeccable/blob/main/crates/live/assets/antipatterns.json)
- [Hallmark gates](https://github.com/Nutlope/hallmark/blob/main/skills/hallmark/references/gates.md)
- [Taste Skill](https://github.com/Leonxlnx/taste-skill/blob/main/skills/taste-skill/SKILL.md)
- [Uncodixfy](https://github.com/cyxzdev/Uncodixfy/blob/main/Uncodixfy.md)
- [Tells mined from Reddit](https://github.com/JCarterJohnson/vibecoded-design-tells)
- [LLM UI smells](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb)
- [ux-skill ban list](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list)
- [Signs of AI design](https://github.com/febbhav/signs-of-ai-design)
- [Slop Bench: 18 rule sets over 1,600 pages](https://github.com/dailydotdev/slop-bench)
- [Solo Design, the tells](https://solodesign.cc/blog/ai-design-slop-the-tells/)
- [Supercharge Design, 60+ signs](https://supercharge.design/blog/60-signs-of-ai-slop-in-ui-design)
- [Fountain Institute, signs of a vibe-coded UI](https://www.thefountaininstitute.com/blog/signs-vibe-coded-ui)
- [Kosta Canatselis, Spot the slop](https://world.hey.com/kostac/spot-the-slop-a-ui-designer-s-guide-to-fixing-ai-defaults-4c448c9c)
- [Jim Nielsen, the AI aesthetic](https://blog.jim-nielsen.com/2026/ai-aesthetic/)
- [925 Studios](https://www.925studios.co/blog/ai-slop-design-tells), [Utsubo](https://www.utsubo.com/blog/built-with-ai-trust-signals-2026), [Built In](https://builtin.com/articles/ai-design-slop-era)
- [Web Almanac 2025, generative AI](https://almanac.httparchive.org/en/2025/generative-ai)
- [Adam Wathan on Tailwind's indigo](https://x.com/adamwathan/status/1953510802159219096)
- [Plus AI on slides](https://plusai.com/blog/how-to-make-ai-slides-that-dont-look-like-ai-slop/), [AutoAE on generated video](https://autoae.online/blog/claude-remotion-videos-look-flat)

### UI states and design systems

- [Scott Hurff, the UI Stack](https://www.scotthurff.com/posts/why-your-user-interface-is-awkward-youre-ignoring-the-ui-stack/)
- Nielsen Norman Group: [empty states](https://www.nngroup.com/articles/empty-state-interface-design/), [no results](https://www.nngroup.com/articles/search-no-results-serp/), [response times](https://www.nngroup.com/articles/response-times-3-important-limits/), [skeleton screens](https://www.nngroup.com/articles/skeleton-screens/), [progress indicators](https://www.nngroup.com/articles/progress-indicators/), [error messages](https://www.nngroup.com/articles/error-message-guidelines/), [form errors](https://www.nngroup.com/articles/errors-forms-design-guidelines/), [confirmation dialogs](https://www.nngroup.com/articles/confirmation-dialog/), [button states](https://www.nngroup.com/articles/button-states-communicate-interaction/)
- GOV.UK Design System: [error message](https://design-system.service.gov.uk/components/error-message/), [error summary](https://design-system.service.gov.uk/components/error-summary/), [validation](https://design-system.service.gov.uk/patterns/validation/), [page not found](https://design-system.service.gov.uk/patterns/page-not-found-pages/), [problem with the service](https://design-system.service.gov.uk/patterns/problem-with-the-service-pages/), [service unavailable](https://design-system.service.gov.uk/patterns/service-unavailable-pages/), [confirmation pages](https://design-system.service.gov.uk/patterns/confirmation-pages/)
- GitHub Primer: [loading](https://primer.style/ui-patterns/loading/), [empty states](https://primer.style/ui-patterns/empty-states/), [degraded experiences](https://primer.style/ui-patterns/degraded-experiences/), [forms](https://primer.style/ui-patterns/forms/overview/), [toasts](https://primer.style/accessibility/toasts/)
- [IBM Carbon patterns](https://github.com/carbon-design-system/carbon-website/tree/main/src/pages/patterns): empty states, loading, forms, read-only, disabled, overflow, notifications
- Atlassian: [empty state](https://atlassian.design/components/empty-state/usage), [error messages](https://atlassian.design/foundations/content/designing-messages/error-messages), [spinner](https://atlassian.design/components/spinner/usage), [skeleton](https://atlassian.design/components/skeleton/usage)
- [GitLab Pajamas, empty states](https://design.gitlab.com/patterns/empty-states/) and [destructive actions](https://design.gitlab.com/patterns/destructive-actions/)
- [Microsoft Fluent 2, wait UX](https://fluent2.microsoft.design/wait-ux)
- [Vercel Web Interface Guidelines](https://vercel.com/design/guidelines)
- [web.dev, offline UX](https://web.dev/articles/offline-ux-design-guidelines) and [layout shift](https://web.dev/articles/optimize-cls)
- [Adrian Roselli, Don't disable form controls](https://adrianroselli.com/2024/02/dont-disable-form-controls.html)
- Smashing Magazine: [live validation](https://www.smashingmagazine.com/2022/09/inline-validation-web-forms-ux/), [disabled buttons](https://www.smashingmagazine.com/2021/08/frustrating-design-patterns-disabled-buttons/)
- [W3C, text size in translation](https://www.w3.org/International/articles/article-text-size)

### Craft and accessibility

- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) and its [Understanding documents](https://www.w3.org/WAI/WCAG22/Understanding/)
- [APCA in a nutshell](https://git.apcacontrast.com/documentation/APCA_in_a_Nutshell.html)
- [Butterick's Practical Typography](https://practicaltypography.com/)
- [Refactoring UI](https://refactoringui.com/)
- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [Material Components documentation](https://github.com/material-components/material-components-android/tree/master/docs)
- [GOV.UK styles](https://design-system.service.gov.uk/styles/)
- [Laws of UX](https://lawsofux.com/)
- NN/g: [visual hierarchy](https://www.nngroup.com/articles/visual-hierarchy-ux-definition/), [animation duration](https://www.nngroup.com/articles/animation-duration/), [dark mode](https://www.nngroup.com/articles/dark-mode/), [icon usability](https://www.nngroup.com/articles/icon-usability/), [the sparkle icon](https://www.nngroup.com/articles/ai-sparkles-icon-problem/)
- [Rauno Freiberg, Web Interface Guidelines](https://github.com/raunofreiberg/interfaces)
- Emil Kowalski: [7 practical animation tips](https://emilkowal.ski/ui/7-practical-animation-tips), [You don't need animations](https://emilkowal.ski/ui/you-dont-need-animations)
- [Josh Comeau, designing shadows](https://www.joshwcomeau.com/css/designing-shadows/)
- [Evil Martians, OKLCH](https://evilmartians.com/chronicles/oklch-in-css-why-quit-rgb-hsl)
- [Datawrapper on tables, text and colour](https://www.datawrapper.de/blog/)
- [Dieter Rams, ten principles](https://www.vitsoe.com/us/about/good-design)

> **Verification note:** Material 3's own guideline pages returned no text, so its figures come from Google's component documentation. Tufte's and Bringhurst's wording was read second-hand. Anti-flicker loading timings are common practice with no formal study behind them. Evidence for thumbnail and video tells comes mostly from tool vendors.
