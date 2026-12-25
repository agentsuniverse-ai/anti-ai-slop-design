# Anti-slop design constraints

Rules for any agent that designs something a person will look at or use: interfaces, pages, dashboards, slides, graphics, thumbnails, motion.

Compiled 24 December 2026 from Wikipedia's AI-cleanup pages, 23 published anti-slop rule sets and essays, the major design systems and WCAG 2.2. Sources are at the end. A line marked (taste) is the compiler's own position and has no source behind it.

## How to use this file

| Part | What it is | Can a brief waive it? |
|---|---|---|
| 1 | The short version: twelve rules | No |
| 2 | The floor: honesty, function, access | No |
| 3 | States: empty, loading, error and every other one | No. A state is designed, or written off with a reason |
| 4 | Reflexes: what models produce when nobody chose | Yes, if the brief asks for it, or you can write one sentence specific to this project saying why it is there |
| 5 | Craft: the numbers good work is measured against | Only where good sources disagree (part 7) |
| 6 | The check before you show anything | No |

Four cautions before the rules.

- These lists are observations. Wikipedia calls its own guide "descriptive, not prescriptive" and warns that removing the signs does not repair the work underneath. The author who scored 1,590 Show HN pages says a single pattern means nothing. A page can avoid every row in part 4 and still be empty.
- Polish is fine. Wikipedia lists perfect grammar and formal prose among its ineffective indicators. What gives slop away is being generic.
- Bans alone backfire. One test ran 18 anti-slop rule sets over 1,600 generated pages: 6 made the output worse than no rules at all, and 11 did on a newer model. A second test found that "the model reads 'be distinctive' as 'add more', and more is the slop". When a rule here stops you, take the thing out. Do not swap in its nearest cousin (purple for emerald, three cards for a bento grid).
- The defaults move. Purple gradients were the tell of 2024. Cream paper with a serif and a terracotta accent is the tell of 2026. Part 4 carries a date. Rule 1 below is the part that lasts.

## 1. The short version

Wikipedia defines slop as content "perceived as lacking in effort, quality or meaning", usually made in volume. It looks competent at a glance and fails when someone engages with it: reads the small text, presses the button, empties the list, loses the connection. The cause is mechanical. A model drifts toward the likeliest answer for the widest range of cases, so its output becomes "less specific and more exaggerated". Every rule below pushes the other way.

1. Choose everything. A default nobody chose is the tell, whatever this year's default happens to be. For colour, type, radius, layout and motion you can say why, in one sentence tied to this subject.
2. Specific or absent. A real fact, number, name or screenshot goes in the slot, or the slot comes out. Nothing is invented to fill it.
3. Design every state. The happy path is one state of about thirty (part 3).
4. Everything on screen has a job. Delete it. If nothing is lost, it stays deleted.
5. Let the layout explain. No label, caption or helper line repeats what position, size and grouping already say.
6. Importance sets size. The primary thing is bigger, heavier and closer. One primary action per view.
7. Spend boldness once. One memorable element, with everything around it quiet.
8. Show the real thing: the real product screen, real data, real people. Never a redrawn imitation of it.
9. Clean, flat and aligned. Nothing tilted, glowing, strobing or stuck on like a sticker. (taste)
10. It works for everyone: keyboard, contrast, zoom, touch, reduced motion.
11. Convention for tools, a point of view for marketing and media. A dashboard should look like a good dashboard. A landing page should look like its subject.
12. Check the real output at full size on the real device. Use a machine check where one exists. Never call something clean from a thumbnail.

## 2. The floor

No brief, deadline or style waives anything in this part.

### 2.1 Honesty

- No invented proof: metrics, testimonials, customer logos, awards, review stars, compliance badges, case-study counts. Use the real figure, leave a marked slot for the owner and say so in the handover, or leave it out.
- No precise-looking fake in place of a round fake. "1,284 partners" is the same lie as "1,000+ partners" with more decoration.
- No residue: lorem ipsum, `[Company Name]`, John Doe, Acme, `example.com`, a stale copyright year, the default favicon, "Built with" links, TODO notes, leaked Markdown (`**`, `##`, `---`), `utm_source=chatgpt.com` in links, or assistant chatter such as "Here is the page you asked for".
- No dark patterns: fake countdowns and "running out" claims, fake social proof, confirmshaming ("No thanks, I like paying more"), pre-ticked paid options, drip pricing, bait and switch, easy to join and hard to leave, costs hidden in small print or behind a hover. Declining takes no more steps than accepting.
- No dead controls. Every button and link does what it says. A form that says "Sent" has sent.
- No fake product. No hand-drawn browser or terminal chrome, no styled boxes posing as the product's interface, no chart with made-up data filling a gap.
- Generated images only where a real photograph or screenshot cannot exist. Never of a real person. Never where accuracy matters: anatomy, maps, the product itself, technical diagrams. Lacking obvious errors is not a reason to use one.

### 2.2 Function and access

- Every state in part 3 exists, or is written off with a reason.
- Contrast: 4.5:1 for text. 3:1 for large text (24 px, or 18.7 px bold) and for the edges, icons and state marks a person needs in order to recognise a control. Measure it. Do not judge it by eye.
- Colour is never the only signal for a meaning, a state or an error.
- Every interactive thing looks interactive at rest, without relying on a shadow or a hover to say so.
- Keyboard reaches and operates everything, in an order that follows the meaning. Focus is visible (`:focus-visible`, at least 2 px, 3:1 against what it sits on) and is never hidden under a sticky bar.
- Targets are 44 px on touch (48 dp on Android) with no dead zones between list rows. 24 px is the absolute floor, for dense pointer-first tools only.
- Text scales to 200% with nothing lost. Nothing scrolls sideways at 320 px wide. Zoom is never disabled. Inputs are at least 16 px on phones so the browser does not zoom on focus.
- Real elements: a button is a `button`, a link is an `a`, every input has a visible label, headings run in order, the page language is set. A placeholder is never the label.
- Alt text describes what an image does. Decoration gets `alt=""`.
- Motion honours `prefers-reduced-motion` by swapping movement for a fade. Nothing flashes more than three times a second. Anything that moves by itself for more than five seconds can be paused. No information travels by motion alone.
- No function lives only behind hover. Every drag, swipe and pinch has a tap and a keyboard route.
- The layout holds still: images and video carry their dimensions, late content has reserved space, layout shift stays at 0.1 or less.
- Colours, sizes and spacing come from tokens. No one-off hex values in components.

## 3. States

A screen is all of its states. Design that covers only the full, loaded screen is unfinished, however polished that one screen looks. Seven of the 23 anti-slop sources name missing states as a tell of generated work, and one puts it this way: "AI nails the happy path every time. What it skips is everything around it."

Five rules cover the whole part.

1. For every screen and every region that shows data, each state in 3.1 has a design or a written line: "cannot happen here because …".
2. States never pose as each other. The worst cases in the sources: "No records" shown while the data is still loading, an empty state shown during an outage (people conclude their data was deleted), and a spinner that turns forever after the request failed.
3. No dead ends. Every state has a next step or a way back.
4. Write each state from its cause, never from the component. One table needs at least three different messages: never used, filtered to nothing, failed to load.
5. Design the moves between states as well as the states. Content that lands after a skeleton must not jump. A refresh must not blank what the person was reading.

### 3.1 Screen and data states

| # | State | Show | Never |
|---|---|---|---|
| 1 | First run (blank slate) | What will appear here, why it is useful, and one action that starts it from here. Sample content or a picture of the full state also works | A bare "No items yet". Product terms a new person has not learned |
| 2 | Empty: the person cleared it | A short acknowledgement and a next step. Brief if it is seen often | A celebration every single time |
| 3 | Empty: nothing to report | A plain statement that nothing needs attention | Warning styling. Invented next steps |
| 4 | No results (search or filter) | That nothing matched, the query repeated and still editable, and a way forward: clear filters, fix spelling, nearby matches | Jokes, puzzled mascots, small grey text, blame |
| 5 | Loading: first load | See 3.3 | "No data" before the data arrives |
| 6 | Loading: refresh | The old content stays visible while the new loads. Last-updated time where freshness matters | Blanking the screen to reload |
| 7 | Loading: more items | A visible loading row or a "Load more" button, and how many are loaded out of the total | Infinite scroll with no sign. A footer nobody can reach |
| 8 | Stale or updated in the background | A stale mark or last-updated time. For reading content, an offer to update | Swapping content under a reader so they lose their place |
| 9 | Partial or sparse | A layout that holds with one item or a half-filled profile, and a nudge toward the full state | A layout that only works with twelve items |
| 10 | Ideal | The reference every other state resolves into | Designing only this one |
| 11 | Overflow and dense | Long names wrap or truncate with the full text available. Long lists paginate or virtualise (past about 50 rows) | Truncated titles, labels or errors. Clipped menus. Text under other elements |
| 12 | Degraded: part of the page failed | The page stays. The failed region says what failed and offers retry. Counts that cannot be computed are hidden | An empty state for data that exists. A full-page error for a side panel. A "0" that means "unknown" |
| 13 | Field or form error | See 3.4 | |
| 14 | Server failure | That the fault is on the service's side, what happened to the person's work, and what to do next | A status code as the message. "Oops". "Technical difficulties". |
| 15 | Timeout | A visible failure at the timeout, with retry | An endless spinner |
| 16 | Not found | "Page not found", a prompt to check the address, and routes onward: search, home, close matches | "404" as the headline. Jokes |
| 17 | No permission | That they lack access, and who grants it or how to ask | A field-style error. A sign-in loop that changes nothing |
| 18 | Rate limited | That they need to wait, and how long. The control comes back by itself | A generic error. Silence |
| 19 | Offline or poor connection | The state in words, what still works, cached data, and the person's changes held in a queue. Say whose side the fault is on | An icon or a colour alone. A blocking alert at launch. Discarded input |
| 20 | Back online, syncing | That the connection is back and whether changes have synced | Silence |
| 21 | Success | The outcome, what happens next, and a record the person can return to | A success message for something already visible. Confetti for routine work |
| 22 | Unsaved changes | A warning before leaving when work would be lost. Autosave where it is possible | Silent loss |
| 23 | Read-only or locked | Full-contrast text, no edit cues, and the reason: who holds it, or until when | Greyed-out "disabled" styling on content people need to read |
| 24 | Session expiring or expired | A warning with the time left, one action to extend (at least 20 seconds to take it), and the work restored after signing in | A silent sign-out that eats a half-filled form |
| 25 | Tab out of date | A banner asking for a refresh | Stale controls that fail when pressed |
| 26 | Planned downtime | The day, date and time it returns, or what to use meanwhile | "Maintenance" with no time |
| 27 | Plan gate | That the feature is on a higher plan, what it gives, the price before checkout, and limits before they are hit ("2 of 3 seats used"). The person returns to where they were | A bare padlock. Shaming copy |
| 28 | Sign-in gate | What signing in gives. Asked as late as possible | A wall before any value is shown |
| 29 | Setup required | An explanation and the first step | A blank feature |
| 30 | Launch | A first frame that resembles the first real screen | A logo splash with a spinner |

### 3.2 Empty states

An empty state has three parts: what this space is, why it is empty, and one action that works from where the person stands. A secondary link and an illustration are optional.

The test: delete the illustration. If the state still says those three things, it passes. A centred icon over "No items yet" fails.

- Title of about five words, no full stop. One or two sentences of body that do not repeat the title.
- The button is a verb and a noun for what happens: "Create order", not "New" or "Get started".
- Positive framing, or the word "yet". Never make someone feel behind for not having used a feature.
- Tone follows the cause: teaching on first run, a brief nod when work is cleared, neutral when nothing matched.
- The empty state replaces the element. An empty table loses its header row and footer too, so nobody reads column names over nothing.
- Text only when space is tight or several regions are empty at once. One primary button on the screen, not one per empty widget.
- Never show empty and then fill in. Never "Nothing to see here". Never a pun where help should be. Never warning colours on a routine empty. Never playful art when the emptiness is really an error. Never the only copy of important information, because empty states disappear.

### 3.3 Loading

| Expected wait | Show |
|---|---|
| Under 100 ms | The pressed state and nothing else |
| 100 ms to 1 s | Nothing extra. The press is still acknowledged within about 100 ms |
| 1 to 3 s | A skeleton where the layout is known, or a spinner at the spot the content will land |
| 3 to 10 s | Words saying what is happening, and measured progress if you can measure it |
| Over 10 s | Percent or steps done, a time estimate, a way to cancel, and the option to carry on with other work |

- When the wait is unknown, hold the indicator back 150 to 300 ms so fast responses show none, then keep it up for at least 300 to 500 ms so it never flashes. These figures are common practice. No study sits behind them.
- A skeleton mirrors the final layout exactly: the same blocks, the same sizes, the same number of text lines. Parts that never change, such as the page title, are real text from the first frame.
- No skeleton for toasts, menus, modals or buttons. No frame-only skeleton with a blank middle. No skeleton for an upload or a conversion; that is a progress bar.
- The indicator sits where the content will be. One spinner per view. No full-page spinner for a page load. No blocking overlay unless the whole product is truly unusable for that moment.
- Items appear as they arrive. Do not hold the whole set for the slowest one.
- Progress is honest. A bar that reaches 90% in five seconds and stays there for five minutes is a lie.
- Say what is happening: "Uploading photo…", then "Photo uploaded". Not "Loading", not "Please wait". In-progress labels end with the ellipsis character.
- A button stays enabled until it is pressed. In flight it keeps its label and its width, shows progress and ignores second presses. The server is safe against duplicates as well.
- Optimistic updates suit small reversible actions such as like, save and reorder, with a rollback and a visible error when they fail. Never for payments, sends, bookings, permission changes or anything costly to undo.
- When an assistant or a stream is answering, the indicator appears at once.
- Accessibility: `aria-busy` on the region while it updates. Start and finish are announced through a `role="status"` element that was already in the page. One announcement covers a group of skeletons. Under reduced motion a spinner keeps a subtle movement, because a frozen one reads as stalled.

### 3.4 Errors

Say what happened and what to do next, in plain words, beside the place it happened.

| Instead of | Write |
|---|---|
| "Invalid API key" | "Your API key is incorrect or expired. Generate a new key in account settings." |
| "That password is too short" | "Choose a password with at least 8 characters" |
| "This field is required" | "Enter your name" |
| "Oops! Something went wrong" | "We could not save your changes. Check your connection and try again." |
| "We apologise for any inconvenience this may have caused" | The actual fault and the next step. One plain "sorry" on a service-failure page is enough |

Wording

- Reuse the field label's words. An instruction for an empty field, a description for a limit ("Name must be 35 characters or fewer").
- If the cause is unknown, say so and give an action. "Something went wrong" is allowed only in that case, and only with a next step after it.
- Every error has a way forward: retry, edit, contact, go back.
- Severity matches impact. Inline for a field, a banner for a region, a full page only when the main content is gone, a modal only when work has to stop.
- Never "Oops", "Uh-oh" or a joke on an error people will see twice.
- Never "invalid", "illegal", "forbidden", "you forgot" or "an error occurred" standing alone.
- Never a raw code, a stack trace or "Error 329347" as the message. A code may sit underneath as a reference for support.
- Never blame, never a wall of red, never an error inside a tooltip, never an error that leaves on a timer.

Placement and recovery

- A field error sits beside its field. After a failed submit a summary at the top lists every error in the same words and links to each field. The summary is never the only sign.
- Keep everything the person typed. Never clear a form on error. Never block paste. Accept stray spaces, hyphens and brackets.
- Default timing: validate on submit. After that, clear each error the moment it is fixed. Check on leaving a field only when the field is filled and has a strict format. Never raise an error on focus, on an untouched field or in the middle of typing.
- Submit stays enabled, and pressing it with errors shows them. Disable only while a request is in flight. Any other disabled control states its reason beside it. If it cannot, choose enabled with validation, read-only, or hidden.
- Failed reads retry by themselves at growing intervals. Nothing retries an unauthorised request until the credentials change.
- After the same error three times, offer extra help.

Destructive actions

- Undo beats confirm for anything reversible. Routine confirmations train people to click through.
- Confirm only what is serious and cannot be undone. Name the thing and the consequence. The buttons say "Delete file" and "Keep file", never Yes and No.
- The destructive button is never the default and never styled as the primary action until the confirm step. Typing the object's name is for the most dangerous cases only.

Messages on a timer

- Nothing that must be read dismisses itself.
- A toast is for a confirmation the person can also see elsewhere. Never for an error. No action lives only in a toast.
- If it is timed, at least 5 seconds, and 10 with an action in it.

Accessibility

- The error is in text, names the field and describes the problem.
- `aria-invalid` is set only after validation has run. The message is tied to the field with `aria-describedby`.
- A `role="alert"` container exists in the page before any message goes into it, and an alert does not move focus.
- After a failed submit, focus goes to the summary or to the first field in error.
- An error shows as an icon and words as well as a colour.

### 3.5 Component states

Every interactive component has these, in light and dark, at 200% text.

| State | Applies to | Rule |
|---|---|---|
| Rest | All | Looks interactive. Text 4.5:1, control edge 3:1 |
| Hover | Pointer devices | Behind `@media (hover: hover)`. More contrast than rest, never less. No weight change, so nothing shifts |
| Focus-visible | All | A ring of at least 2 px at 3:1. Never removed without a replacement |
| Pressed | All | Within about 100 to 150 ms. Distinct from selected |
| Selected, checked, open | Selectable things | The mark passes 3:1 and does not rely on colour |
| Indeterminate | Checkboxes, trees | Shown when the children are mixed |
| Loading | Anything asynchronous | Label and width kept, second press ignored |
| Disabled | Rare | The reason is stated beside it. Prefer enabled with validation, read-only, or hidden |
| Read-only | Editable things | Full-contrast text, no edit cues, still reachable by keyboard |
| Error | Inputs | Icon, words and border. Message tied to the field |
| Success | Inputs | Only where it helps, such as "username available" |
| Dragged | Draggable things | A lifted look, plus a tap and keyboard alternative |
| Visited | Links in content | Distinguishable from unvisited |

### 3.6 The ugly data set

Sample content hides faults. Before calling a screen done, run it against data chosen to break it.

- 0, 1, 2, 50 and 1,000 or more items
- A one-character name and a name of 100 or more characters
- One unbroken 40-character word
- A missing image and a broken image
- Null, zero, negative and very large numbers
- A short label at three times its length (translations of short English labels run two to three times longer)
- Right-to-left text
- 320 px wide and ultra-wide
- 200% text, and dark mode
- Keyboard only
- A throttled network, and the connection dropping mid-task
- Back after submitting, and two fast presses on submit
- The session expiring in the middle of a form

### 3.7 Work with no interaction

Slides, video and static graphics have no loading or error state, but every frame is a state someone can pause on. (taste)

- Check the first frame, every hold and the last frame as stills at full size.
- No scene shows nothing or does nothing. An empty second is an empty state nobody designed.
- A device on screen shows working content, never a blank display.
- Text sits inside the platform's safe areas. Check with the platform's own buttons and captions laid over the frame.

## 4. Reflexes

Dated 24 December 2026. Each row is something models produce when nobody chose. A row may stay when the brief or the brand asks for it, because then it was chosen: a brand that is near-black with one acid accent keeps it. Without that, remove it and decide again from the subject.

The most widely named, by how many of 23 sources list each: purple or indigo gradient (20), a row of identical icon cards (17), an unchosen Inter or system font (14), neon glow on dark (13), emoji as icons (12), one corner radius on everything (12), a small label above every heading (10), the cream "tasteful" palette (10).

### 4.1 Colour

| Reflex | Instead |
|---|---|
| Indigo or violet accent. Purple-to-blue or purple-to-pink gradient (`#6366F1`, `#8B5CF6`, `#667eea` into `#764ba2`) | One anchor hue taken from the brand, the product or the subject, used solid |
| Swapping purple for emerald or teal | Go back to the subject and choose |
| Cream paper (`#F4F1EA`, `#faf8f5`) with a high-contrast serif and a terracotta or sage accent | Change one axis at a time: the accent first, the paper second, the display face last |
| Near-black with one acid-green or vermilion accent, by habit | Keep it only when it is the brand |
| Permanent dark mode with mid-grey body text and cyan or purple accents | Dark only when chosen. Body text passes 4.5:1 either way |
| A gradient clipped into headline or number text | Solid colour. Emphasis through weight or size |
| Coloured glow, neon text-shadow, glow rings, animated rainbow borders | One neutral shadow from one light direction, or none |
| Blobs, orbs, aurora and mesh washes, a radial spotlight behind the hero | A solid surface. The content is the hero |
| Five accents at equal strength | One dominant colour, one accent with a job, neutrals. The accent covers about a tenth of the view |
| Tokens named `gradient-start` and `gradient-end` | Tokens named for what they do: text, surface, action, danger |
| Untouched framework greys (slate, zinc) | Neutrals you chose, usually tinted a little toward the anchor hue |
| Grey text on a coloured surface | Text in a darker or lighter step of the same hue, measured |

### 4.2 Type

| Reflex | Instead |
|---|---|
| Inter, Roboto, Arial, Open Sans, Poppins, Geist or the system stack as a display face nobody chose | Name the face and the reason. One display face with the subject's character and one readable body face |
| Escaping to Space Grotesk, Instrument Serif, Fraunces, Playfair, Syne or Plus Jakarta Sans | The same test: a reason tied to the subject or the brand |
| One word of a headline in italic, in colour or in a second font | The whole headline set one way |
| A small tracked all-caps label above every heading, or "01" markers | Delete it. The heading names the section |
| A pill badge above the main heading | Delete it, or put the news in the headline |
| Monospace on anything that is not code or figures | The body face |
| Everything at weight 400 to 500 with sizes a notch apart | Steps of at least 1.25 times between roles, and two weights |
| A full-sentence headline at display size, wrapping to five lines | Cut the words. Three lines at most |
| Emoji as icons, bullets, heading prefixes or navigation | One icon family at one stroke weight, or no icon |
| The sparkle as decoration or as the only sign that something uses AI | Words |
| Everything centred | Left-aligned body. Centre only a short single line |
| Title Case On Every Heading | Sentence case, unless the brand sets another convention. Then that one, everywhere |
| Bold scattered as "key takeaways". Bullets that each open with a bold label and a colon | Plain sentences. Bold for the one thing that needs it |
| One word alone on the last line | `text-wrap: balance` on headings, `pretty` on body |

### 4.3 Layout and components

| Reflex | Instead |
|---|---|
| The template order: hero, logo wall, three features, testimonials, stats, pricing, FAQ, final call | Decide what the page is for and what the reader does first. Choose sections from that |
| The centred hero stack: badge, big headline, subtitle, two buttons | Open with the most characteristic thing in the subject's world, usually the product at work |
| A row of identical icon, title and blurb cards | One real screen, one real result, then the feature that matters most at full width |
| An icon in a tinted rounded square above each heading | The icon beside the heading in one colour, or no icon |
| A coloured stripe down one side of a card | A full border, a background tint, or nothing. A stripe is for a real alert |
| Cards inside cards. Every group in a rounded, bordered, shadowed box | One layer of containment. Group with space and type. Box only a bounded thing a person can act on |
| One radius on everything. Pills everywhere | A radius scale by role. Inner radius equals outer radius minus the gap |
| A hairline border and a wide soft shadow on the same card | One of them: an edge or an elevation |
| Glass and backdrop blur by default | At most one, where content really passes beneath it |
| Untouched kit tokens (`rounded-lg border bg-card shadow-sm`, `p-6` everywhere) | Set your own primary, radius, neutral ramp and spacing first. Test: could someone tell your card from the kit's documentation in a screenshot? |
| Sections numbered 01, 02, 03 where order means nothing | Numbers for real sequences |
| A stat banner: "10K+ users, 99.9% uptime, 4.9 stars" | Each real number in the sentence it proves |
| Status dots, LIVE badges and pulses on things with no changing state | A badge for an exceptional state |
| Pills, chips and tags on everything | Plain text. A tag when it is a category people filter by |
| Decorative grid lines, dot grids, stripes, dithering | Grids on canvases, maps and measuring surfaces |
| An arrow glued to every link. Meta strings joined with middle dots | Plain link text |
| Dashboards: a KPI-card grid first, a hero inside an internal tool, promo blocks in the sidebar, quota bars, helper notes on everything | Start inside the task. Show a control when it is needed |
| One spacing value everywhere, or random ones | One scale: tight inside a group, generous between groups |
| The same rhythm from the top of the page to the bottom | Density that follows importance |

### 4.4 Motion

| Reflex | Instead |
|---|---|
| Fade-and-rise on every section as it scrolls in | One orchestrated moment: a page-load sequence or a single reveal. The rest simply appears |
| Lift, scale or glow on every card hover | One signal per element: a colour or fill change over 100 to 200 ms |
| Bounce or elastic easing on interface elements | Ease-out |
| Loops with no cause: pulsing dots, spinning rings, bouncing arrows, marquees, a blinking cursor where nothing is typed, a glow that follows the pointer, an animated gradient | Motion stops when nothing is changing |
| Stacked parallax. Hijacked scrolling | Native scroll |
| A headline that types itself | The headline is there |
| Content invisible until a reveal script runs | Content visible by default. Motion is an addition |
| 600 ms on a routine action. `transition: all`. Animating width, height, top or left | 100 to 250 ms, on `transform` and `opacity` only |
| Confetti or a celebratory toast for something the person can already see | Nothing. The result is the confirmation |
| Removing all motion to be safe | Keep the one moment, and the feedback that answers each action |

The test for any movement: does it show a state change, or point at the next important thing? If neither, cut it.

### 4.5 Copy

Interface copy is design. The text tells below come mostly from Wikipedia's field guide, which also warns that fashions shift: it now files heavy dash use as a historical sign, and notes that text using only commas and full stops is becoming a sign of its own.

| Reflex | Instead |
|---|---|
| A headline any product could use: "Build faster. Ship smarter.", "Your all-in-one platform", "Scale without limits" | Name the customer, the problem and the outcome in words only this product could use |
| Claim words: elevate, unlock, unleash, empower, harness, supercharge, seamless, effortless, cutting-edge, revolutionary, world-class, game-changing, robust, next-generation, leverage, reimagine | The specific verb and noun for what it literally does |
| Stock words at high density: delve, tapestry, testament, pivotal, crucial, vibrant, showcase, underscore, foster, landscape (as an abstraction) | The plain word |
| Stock lines: "In today's fast-paced world", "Unlock the power of", "The future of X is here", "Trusted by teams worldwide", "Ready to transform your X?" | Cut them |
| Contrast as a rhythm: "Not a tool. A platform.", "It's not just X, it's Y", "X rather than Y", "No forms, no waiting, just results" | Say the second half |
| Three of everything by habit | The number of things there are |
| A sentence ending in a tacked-on "-ing" clause: "…, ensuring a seamless experience" | Stop at the fact |
| "Serves as", "stands as", "boasts", "offers" where "is" or "has" would do. "Utilize", "authored" | Is, has, use, wrote |
| Inflated importance: "a testament to", "plays a pivotal role", "an evolving landscape" | The fact |
| Vague attribution: "experts say", "industry reports", "widely regarded" | The named source, or nothing |
| An interface that narrates itself or its build: "100% client-side processing", a hint that repeats the button, helper notes under controls that explain themselves | Delete it |
| Vague buttons: Submit, OK, Continue, Learn more, Get started | A verb and a noun for what happens: "Save changes", "Create invoice" |
| Assistant voice in product copy: "Certainly!", "I hope this helps", "Let me know", service-desk apologies | Never |
| Hedging: "It's important to note", "may vary", "based on available information" | State it or cut it |
| Closers: "In summary", "Overall", a quip at the end of each paragraph | End when the content ends |
| A dash as a drum roll before each punchline | The mark the sentence needs |
| Change notes that say "enhanced", "streamlined", "refined", "improved clarity" | What changed |
| Placeholder cast: John Doe, Sarah Chen, Acme, Northwind, Lumen | Real names with permission, or a labelled sample |

Wikipedia's guide also lists what human writing keeps: "is" and "has", plain verbs, definite statements such as "the first" or "the only", and the occasional "very" or "perhaps".

### 4.6 Imagery and icons

| Reflex | Instead |
|---|---|
| Stock: teams at laptops, handshakes, a photo standing in for an abstract idea | The real product, real people, the real place, or no image |
| Glossy 3D blobs, abstract shapes, friendly floating torsos. Flat people with long limbs and tiny heads | An image that carries information |
| Crude hand-coded SVG scenes | A real asset, or none |
| A generated image where a real one can exist | The photograph or the screenshot |
| The same six icons for everything: sparkles, bolt, shield, tick, bar chart, arrow | An icon only when it means the thing. Its label stays visible |
| Icons drawn for 16 to 24 px blown up three or four times | Icons at their drawn size, or a set drawn large |
| Mixed icon families and stroke weights | One family |
| A redrawn imitation of a product's interface, tabs or chips | The real screen, cropped or zoomed. If it must be rebuilt, rebuild it exactly, with nothing cut off (taste) |

When a generated image is truly justified, check it at full size before anyone else sees it.

- Read every word and logo in it.
- Count fingers, limbs, stars, rings and anything else that has a known number.
- Look at the background: faces, objects and small text are where it breaks first.
- Look for shapes melting into each other.
- Check that shadows agree, skin is not waxy, and the whole frame has no uniform yellow cast.
- Compare it with the real product, place or person.

### 4.7 Slides, graphics, thumbnails and video

Evidence here is thinner than for the web, and most of it comes from companies that sell slide, thumbnail or video tools.

| Reflex | Instead |
|---|---|
| Slide titles that are topic labels: "Market overview" | A headline that states the takeaway |
| Every list forced into three icon cards. The same grid on every slide | A layout that follows what the slide says |
| An italic serif phrase ending a sans title. A coloured bar and a caps mini-label on every block. A row of oversized stat tiles | One type treatment, one background, two accents at most, one point per slide |
| Unsourced numbers on a slide | The source beside the number |
| Thumbnail formula: shocked face, red arrow or circle, bold yellow text, oversaturated background | A plain strong frame: the real result, few words |
| Video: dark background, glowing headline, soft gradient blob, pill buttons | Real fonts, real screenshots or footage |
| Every element fading and sliding in on the same spring, so scene two feels like scene one | Say what moves, in what order and how. Layers at different depths and speeds |
| Frames filled with type because no assets were supplied | Get the assets. A scene is shown, not written |

The compiler's own additions for anything on a timeline. (taste)

- Nothing tilted: no rotated labels, rubber stamps, slashes or shaking text.
- No strobe, flash or bloom, least of all in an opener. Bold comes from size, weight and placement.
- The first time a product is named, its real mark is on screen.
- The camera stays calm while objects act. One camera idea per line, with a hold after each landing so the frame can be read.
- Judge every scene in the crop the viewer will see, at full size.

## 5. Craft

The positive practice. Where good sources disagree, this part takes the default in part 7.

### 5.1 Type

- Body text 16 to 20 px on the web. Never below 12. Set body first, then everything else.
- 45 to 75 characters a line (`max-width` near `65ch`), set in `ch` or `rem`.
- Line height 1.3 to 1.5 for body and 1.05 to 1.2 for large headings, unitless. It falls as size rises.
- One type scale. Three or four sizes and two weights in a view. No weight under 400 for interface text. Weight never changes on hover.
- Two typefaces at most, each with one role.
- All caps for less than a line, with 5 to 12% extra tracking. Never track lowercase body text.
- Real characters: curly quotes and apostrophes, the right dash, the ellipsis character, a non-breaking space between a number and its unit.
- Tabular figures wherever numbers are compared or change.
- No faked bold, italic or small caps.
- Headings: three levels at most. Add space before you add size. Bold before italic. No underline.

### 5.2 Spacing and layout

- Every gap comes from one scale. A value off the scale is a fault.
- Less space inside a group than between groups. More space above a heading than below it, about double.
- Separate with space first, then a background, then a border.
- Every edge lines up with another edge. Adjust by a pixel where the eye disagrees with the ruler.
- Nested corners: inner radius equals outer radius minus the gap. A child is never rounder than its parent.
- Cap content width so the line length holds. Start from a single column on small screens.
- Important content never sits in something shaped like an advert. People skip banner-shaped boxes.

### 5.3 Colour and depth

- Mostly neutral. One accent, kept for actions and meaning.
- Build the palette before the layout: 8 to 10 neutrals, one or two hues with 5 to 10 steps each, a few semantic colours used sparingly. OKLCH gives even steps.
- One colour, one meaning. If the accent marks things you can press, it appears on nothing else.
- Shadows share one light direction. Two or more soft layers beat one hard one. Higher elements get more offset and blur at lower opacity. Tint the shadow toward the surface.
- Dark mode is its own palette and never an inversion: a dark base, raised surfaces lighter, accents lighter and less saturated, `color-scheme` set, white-backed images dimmed.

### 5.4 Hierarchy

- One primary action per view, solid. Secondary actions are outlined or quiet. Tertiary ones look like links.
- The squint test: blur the design by 5 to 10 px. The groups and the main thing still stand out.
- Data is louder than its label: "12 left in stock", not "In stock: 12".
- Fewer choices get made faster. Recommend one.
- Follow what people know from every other product unless you have a reason they will thank you for.

### 5.5 Motion

- 150 to 250 ms by default, almost always under 300. Exits run a little shorter than entrances. A large surface travelling far may take longer.
- Ease-out for things that enter and for anything answering a press. Never linear on interface elements.
- Never scale from zero: start at 0.9 or above. A pressed control scales to about 0.97. Menus and popovers grow from the control that opened them.
- Motion can be interrupted and redirected mid-flight.
- No animation on keyboard-triggered actions or on anything used hundreds of times a day.

### 5.6 Touch and responsive

- Hover styles sit behind `@media (hover: hover)`.
- Respect the device's safe areas.
- Fluid type uses `clamp()` with a `rem` term so it follows the reader's font size. Components adapt with container queries.
- Check a phone, a laptop and an ultra-wide window.
- Speed is part of the design: largest content within 2.5 seconds, a response to input within 200 ms.

### 5.7 Copy

- Sentence case. The most important word first. One term per thing, everywhere.
- Labels sit above fields, short, with no colon, and stay visible.
- Numbers carry units and follow the reader's locale. Currency shows zero or two decimals, never a mix.
- No "click here". No "Are you sure?".

### 5.8 Data

- Remove ink that carries no data: heavy borders, fills, needless grid lines.
- Right-align numbers that are compared. The first column is a name a person can read, never an internal ID.
- Label series directly instead of sending the eye to a legend.
- Seven category colours at most. Grey for everything that is not the point.
- Bars start at zero. State the chart's point in words above it.
- A table when people look up values. A chart when they compare shapes.

### 5.9 Taste

The compiler's positions. (taste)

- When unsure, remove. The instinct on hearing "make it distinctive" is to add, and adding is where slop comes from.
- If the design works in black text on white with only type and spacing, colour and decoration are welcome additions. If it does not, decoration will not rescue it.
- Alignment is the cheapest quality signal there is.
- Dense is right when someone is working. Airy is right when someone is deciding.
- A polished component nobody needs is still slop.
- Numbers are sacred: tabular, aligned, with units, and never invented.
- Boring words win. "Save changes" has never confused anyone.
- The last tenth is the work: the optical nudge, the widow, the focus ring, the 320 px view, the 100-character name. Dieter Rams: "nothing must be arbitrary or left to chance".

## 6. Before you show it

1. Reasons. One sentence each for colour, type, layout and motion, tied to this subject. If a sentence would fit any project, the choice was a default.
2. Deletion. Remove every label, badge, icon, border, shadow and animation in turn. Keep only what was missed.
3. Truth. Every number, name, logo, quote and screenshot is real. No placeholder survives.
4. States. Walk table 3.1 for each screen. Run the ugly data set.
5. Access. Tab through with the keyboard. Measure contrast. Set text to 200%. Narrow the window to 320 px. Turn on reduced motion.
6. Reflexes. Read part 4 against the work. For each match, remove it or write its reason.
7. Squint. Blur it. The primary thing is still the primary thing.
8. Full size. Look at the real output on the real device or in the real crop, with the platform's own interface over it.
9. Copy. Read every line once. Any sentence that could sit on a competitor's page is rewritten or cut.
10. Report. Say what you checked, what you did not check and what you could not.

## 7. Where good sources disagree

Pick the default, or pick otherwise and write down why.

| Question | Positions | Default here |
|---|---|---|
| Line length | Butterick 45 to 90. Bringhurst 45 to 75. GOV.UK 75 at most. WCAG AAA 80 at most | 45 to 75 |
| Contrast method | WCAG 2.2 ratios. APCA, which its authors say handles dark mode better. The WCAG 3 draft of September 2026 has not settled a method | WCAG 2.2 AA as the gate, APCA as a second look in dark mode |
| Motion length | Freiberg 200 ms at most. Kowalski under 300. NN/g 100 to 500. Material tokens up to 1,000 | 150 to 250 |
| Exit easing | Material accelerates out. Kowalski says ease-in has no place in an interface | Ease-out both ways, exits shorter |
| Capitals | GOV.UK and Polaris: sentence case. Vercel: Title Case, as its own house style. Apple: either, applied consistently | Sentence case |
| Dark by default | NN/g: people with normal vision perform better in light, so offer dark as an option. Apple: follow the system | Follow the system. Light when forced to pick for a general audience |
| When to validate | GOV.UK: on submit only. Carbon: on leaving the field. Smashing: clear early, complain late | On submit, then clear each error on fix |
| Disabled submit button | Most: never. Carbon: acceptable on short forms | Enabled |
| Toasts | Primer: do not use them. Others: 4 to 10 seconds | Confirmations only |
| "Something went wrong" | NN/g and Primer reject it. Vercel and Polaris allow it with an action | Only when the cause is unknown, with an action |
| Humour in empty and error states | Hurff and Atlassian reward a cleared list. NN/g urges extreme caution | None on errors or no-results. Light on cleared work |
| Skeleton scope | NN/g: full pages only. Fluent and Carbon: sections and tables | Wherever the final layout is known |
| Waits of 3 to 10 seconds | Primer and Fluent: measured progress. NN/g: a loop is fine up to 10 | Measured when it can be measured |
| Pure or tinted black | One rule set flags pure `#000`. Another flags tinted near-black as a default | Choose, and record the choice |
| Glass, bento grids, mesh backgrounds | Named in several lists. A study of 3,033 Reddit comments found them contested or not a tell | Allowed with a reason |
| Accent stripe, icon in a tinted square | Refactoring UI recommended both in 2018. The 2026 lists rank both among the most reliable tells | The tell wins. A stripe for real alerts only |
| Fonts as the cure | A 2025 guide suggests Space Grotesk and Fraunces. The 2026 lists flag both | This file recommends no font, on purpose. Any recommendation repeated becomes the next default |
| The cure in general | One camp: "make normal UI". The other: commit to a point of view | Convention for tools, a point of view for marketing and media |

## Sources

All read on 24 December 2026. Tell counts are out of 23 sources and are good to about two either way; several of those sources credit each other, so they are less independent than the counts suggest.

Wikipedia

- [AI slop](https://en.wikipedia.org/wiki/AI_slop)
- [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), with its [Style](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style) and [Markup](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Markup) subpages
- [Wikipedia:Signs of AI use in comments](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_use_in_comments)
- [Wikipedia:WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup)
- [Wikipedia:Image use policy, AI-generated images](https://en.wikipedia.org/wiki/Wikipedia:Image_use_policy#AI-generated_images)
- [Wikipedia:Marketing buzzspeak](https://en.wikipedia.org/wiki/Wikipedia:Marketing_buzzspeak)
- [Dark pattern](https://en.wikipedia.org/wiki/Dark_pattern), [Corporate Memphis](https://en.wikipedia.org/wiki/Corporate_Memphis), [Flat design](https://en.wikipedia.org/wiki/Flat_design), [Neumorphism](https://en.wikipedia.org/wiki/Neumorphism), [Glassmorphism](https://en.wikipedia.org/wiki/Glassmorphism), [Banner blindness](https://en.wikipedia.org/wiki/Banner_blindness)

Wikipedia has no page on the look of generated interfaces and no guide to spotting generated images. Those rules come from the sources below.

Anti-slop rule sets, measurements and essays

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

States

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

Craft and accessibility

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

Not verified: Material 3's own guideline pages returned no text, so its figures come from Google's component documentation. Tufte's and Bringhurst's wording was read second-hand. The anti-flicker timings are common practice with no study behind them. Evidence for thumbnail and video tells rests mostly on vendors.
