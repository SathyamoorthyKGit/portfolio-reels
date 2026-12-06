# Reels editing portfolio

A one-page portfolio site for short-form / Reels editing work. Static HTML and CSS,
no build step and no runtime dependencies — open `index.html` in a browser, or serve
the folder with any static host.

## The live page

`index.html` is the **Prism** direction: a dark page with drifting ambient light,
a floating glass nav, an asymmetric service grid, stacking work cards and a
contact block. Styles live in `css/studio.css`. The design rationale is in
[DESIGN-PHILOSOPHY-PRISM.md](DESIGN-PHILOSOPHY-PRISM.md).

## Other concepts

Two earlier directions are kept for reference. Both are standalone and still work:

| File | Direction | Styles | Rationale |
|---|---|---|---|
| `index.html` | **Prism** — ambient light, depth, editorial italic accents | `css/studio.css` | [PRISM](DESIGN-PHILOSOPHY-PRISM.md) |
| `splice.html` | **Splice** — paper ground, timecode rails, edit-suite grammar | `css/site.css` | [SPLICE](DESIGN-PHILOSOPHY-SPLICE.md) |
| `feed.html` | **One Take** — full-screen snap sections, story progress bar | `css/feed.css` | [ONE TAKE](DESIGN-PHILOSOPHY-FEED.md) |

## Media

Five reels, each encoded into four tiers so the page stays light:

| Tier | Spec | Total | Loads |
|---|---|---|---|
| `reel-0N-poster.webp` | 540×960 still | 121 KB | on page load |
| `ring-0N.mp4` | 270×480, 8 s, silent | 546 KB | after `load`, desktop hero only |
| `reel-0N-preview.mp4` | 540×960, 8 s, silent | 1.7 MB | on hover, one at a time |
| `reel-0N.mp4` | 720×1280, H.264 + AAC, faststart | 65 MB | on click only |

The poster does double duty: the work card paints it through `poster=`, and the hero
ring paints the same file as a CSS background, so the ring costs no extra stills.

Sources live outside the repo (`~/Videos/My_Reels`); only the encodes are committed.

### The hero ring

The right half of the hero is a ring of five faces — one per reel — turning slowly on
its Y axis, 72° apart, one full turn every 46 s. **Every face plays its own loop.**
Nothing here needs interaction to move. Pointing anywhere on the ring slows it
(46 s → 150 s); picking a single card stops it outright while you look at it.

The rotation is **driven from JS**, not by a CSS animation, and it must stay that way —
see *Picking a card* below.

Each face is placed with:

```css
transform: translate(-50%,-50%) rotateY(var(--a)) translateZ(var(--ringR));
backface-visibility: hidden;
```

Hiding the backface is what makes it read cleanly. A face turns edge-on at exactly
90°, where its projected width is zero — so the moment it is culled is the moment it
is already invisible, and faces never pop in or out. Three of the five are front-facing
at any time: one square to the viewer and two narrow slivers flanking it.

**`--cardW` and `--ringR` are clamped as a pair and must stay that way.** A face's
widest projection is `|R·sin a| + (w/2)·cos a`, which peaks at `sqrt(R² + w²/4)` — but
that flat figure *understates the real envelope*, because perspective magnifies the
near side of the ring. At 1280px the flat arithmetic predicted a 358.0px span inside a
358.4px box and the ring still bled 3.4px past each edge, worst at 32–40° of rotation,
not at 90°. The shipped pair is scaled ~3% under the flat fit to absorb that.

Re-measure after any change to either value — do not trust the formula:

```js
// worst-case bleed, sampled through a full rotation
const ring = document.querySelector('.hero-ring'), stack = document.querySelector('.hero-stack');
ring.style.animation = 'none';
let l = 0, r = 0;
for (let a = 0; a < 360; a += 2) {
  ring.style.transform = `rotateY(${a}deg)`;
  const b = stack.getBoundingClientRect();
  for (const f of document.querySelectorAll('.hero-face')) {
    const q = f.getBoundingClientRect();
    l = Math.max(l, b.left - q.left); r = Math.max(r, q.right - b.right);
  }
}
ring.style.animation = ''; ring.style.transform = '';
[l, r];   // both must be <= 0
```

Both read 0 at 1280px and at 1100px. The ring also overshoots the stack box by ~16px
vertically (same cause), which is why `.hero-stack` carries `aspect-ratio:1/1.1` —
there is ~120px of slack to the bottom of `.hero`, so nothing is clipped.

#### The ring loops

`ring-01..05.mp4` are 270×480, 8 s, silent, 546 KB for all five — a quarter the size of
the card previews, because a face is only ~200px wide and five of them decode at once.

**Generate them from the previews, never from the sources**, so that each loop's frame 0
still matches the poster the face paints before the video arrives:

```sh
for n in 01 02 03 04 05; do
  ffmpeg -v error -i "media/reel-$n-preview.mp4" -an -vf "scale=270:480"     -c:v libx264 -preset slow -crf 31 -maxrate 200k -bufsize 400k     -pix_fmt yuv420p -movflags +faststart -y "media/ring-$n.mp4"
done
```

Nothing here reaches a phone:

- the stills are CSS `background-image`s inside `@media (min-width:1081px)`, so narrow
  screens never request them;
- the ring is `display:none` below 1081px and the script checks `offsetParent`
  before fetching any video;
- the fetch waits for `window.load`. Under `prefers-reduced-motion` the rotation stops
  at 0°, which leaves one reel square to the viewer and two flanking it — a composed
  still, not a broken one.

Measured at 375px wide: 9 requests, zero `ring-*.mp4`. The page weighs ~1.05 MB there,
of which **918 KB is the two TTFs** (`Inter-Variable.ttf` alone is 854 KB) and 121 KB is
the five work-card posters. Converting the fonts to WOFF2 is the one change that would
move that number.

**Starting playback is deliberately not immediate.** Assigning `src` begins a load that
aborts an immediate `play()`, so the script waits for `canplay` (and checks
`readyState` in case a warm cache beat it there). It also retries on
`visibilitychange`, because a page opened in a background tab has autoplay refused and
would otherwise sit paused once brought forward.

#### Picking a card

Hovering a single card dims the other four, dollies the picked one out of the ring,
blooms an ember/orchid glow around it and flies a light band across it.

**`:hover` cannot be used for this, and neither can `elementFromPoint`.** Chrome
hit-tests a `preserve-3d` ring in DOM order and ignores both 3D depth and
`backface-visibility`. Measured across 60 angles, pointing straight at the front card
selected the *last face in the markup* at 24 of them — a card turned away and
invisible. Two things that look like fixes are not:

- **`pointer-events:none` on the turned-away faces.** Culling the first face makes
  Chrome bail to the ancestor rather than fall through to the cards behind it, so
  across a 140° span *nothing at all* was selectable.
- **Rotating `.hero-ring` itself.** A rotated ring is a plane, and its own projected
  quad gates hit testing of everything inside: twice per turn it collapses to a ~37px
  sliver the front cards do not overlap. The spin therefore lives on the faces, as
  `--spin`, and `.hero-ring` is never transformed.

So the script works out the card geometrically — it projects each face's four corners
through the same `rotateY → translateZ → perspective` chain the stylesheet applies,
then does a point-in-quad test, preferring the card most squarely facing the viewer
and ignoring any whose normal points away. The winner gets `.is-hot`; the ring gets
`.has-hot`. All the hover CSS keys off those classes, never `:hover`. The projection
agrees with the browser's own `getBoundingClientRect` to within ~4px at the corners.

It is re-picked every frame, not just on `pointermove`, because the ring keeps turning
under a pointer that is holding still.

**Reading `--cardW` or `--ringR` back with `getPropertyValue` does not work.** A custom
property's computed value is the unresolved token stream, so you get the literal
`"clamp(163px,15.1vw,204px)"`, and `parseFloat` gives `NaN`. The script sizes a
throwaway hidden element by each one and measures it instead.

### If you renumber or replace a file in place

`mv` preserves mtime, and `python -m http.server` answers `If-Modified-Since` from it.
Rename `a.webp` to `b.webp` and a browser that already holds `b.webp` will keep serving
the old bytes — the page looks wrong while the files on disk are correct. `touch media/*`
after any rename, and hard-reload. Real static hosts use content hashes and don't have
this problem.

## Running it locally

Video will not load over `file://`. Serve the folder instead:

```sh
python -m http.server 5173
```

## Fonts

Self-hosted in `fonts/`, so the page has no external requests and renders offline.

- **Inter** (variable) — body and UI. SIL Open Font License.
- **Editorial Today** — the italic accent word in each headline. **Commercial font.**
  Self-hosting it on a public site needs a *webfont* licence, which is normally sold
  separately from a desktop licence. Confirm this is covered before going live.

The TTFs total ~1.1 MB. Converting them to WOFF2 would cut roughly 70% off that and
is the first thing to do for performance.

## Swapping in real content

Everything in `index.html` is placeholder. To make it real:

- **Name and handle** — `.nav-mark`, the page `<title>`, and the footer.
- **Work** — four `<article class="piece">` blocks. Replace each `.piece-media`
  placeholder with a `<video muted loop playsinline>` or a poster image, and update
  the title, description, tags and the `.piece-metric` result line.
- **Services** — five `.cell` blocks in the bento, including the price in the first one.
- **About** — the two paragraphs and the four `.step` items.
- **Contact** — the three `.link-card` hrefs: email, WhatsApp, Instagram.
- **Stats** — the four `.chips` in the hero.

Only claim numbers you can stand behind; the result lines under each piece are the
most persuasive part of the page and the easiest to get wrong.

## Card hover

Hovering a work card does four things at once, all pure CSS:

| Layer | Effect |
|---|---|
| card | lifts 6px and scales 1.018 |
| video | zooms to 1.075 over 0.8s, plus a touch of saturation and brightness |
| bloom | an ember + orchid `box-shadow` halo grows behind the card |
| sheen | a blurred 14° light band flies across once per hover (`@keyframes sheen`) |

The zoom is on `.prev`, not on the card box — scaling the box would scale its border
and corner radius with it. `.prev` carries a standing `scale(1.001)` so it already has
its own compositor layer and the hover does not re-rasterise the video.

All of it sits inside `@media (hover:hover) and (pointer:fine)`. On touch, `:hover`
latches after a tap and would otherwise leave a card stuck lit.

The sheen reads strongly over dark frames and subtly over bright ones, which is what a
specular highlight should do. Raise the `.38` midpoint in `.piece-media::after` if you
want it louder.

## Accessibility and motion

All decorative layers are `aria-hidden`. Scroll reveals, the drifting light, the
ticker, the hero ring and the whole card-hover treatment above are disabled under
`prefers-reduced-motion: reduce` — hover then changes only the border and the bloom.
The hero ring stops turning but stays pickable: dimming and the glow are not motion,
so they remain; the dolly and the light sweep do not.
The custom cursor only runs on fine pointers and is hidden on touch.

**The `prefers-reduced-motion` block must stay at the very bottom of `studio.css`.**
Its rules are plain selectors with no extra specificity, so anything that re-declares
the same property further down the file simply beats them. That had already gone wrong
once: the block sat near the top of the file while the hero ring's rotation was still
a CSS animation declared ~70 lines below it, and the later rule quietly cancelled the
opt-out, leaving the ring spinning for people who had asked for no motion.
#   p o r t f o l i o - r e e l s  
 #   p o r t f o l i o - r e e l s  
 