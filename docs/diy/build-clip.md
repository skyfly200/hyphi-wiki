# Build: Hyphi Stem

<StatusBadge type="hardware" /> <StatusBadge type="wip" label="Guide In Progress" />

*(was GlowFlora Clip)*

How to build a Hyphi Stem, the glowing lily that clips onto your bag or costume.

::: tip Prerequisites
- Read [Tools & Materials](./tools) and gather everything before starting
- Read [Soldering Tips](./soldering) if you're new to soldering
- Have the [BOM](../glowflora/bom) open for part reference
:::

## What You're Building

An LED filament, wired to a coin cell holder, inside a folded lily. You can fold the lily from a 3D printed sheet or from origami paper. Estimated time: **30–60 min**.

## Materials

| Item | Notes |
|------|-------|
| [LED filament](https://www.aliexpress.us/item/3256806631994581.html) | Bare LED filament |
| [Battery holder](https://www.aliexpress.us/item/3256808616248186.html) | CR2032 coin cell holder with switch |
| CR2032 coin cell battery | — |
| Alligator clip | For the clip mount |
| Flower sheet, 10cm | 3D printed in PLA, or a square of origami paper |
| Twist tie or 24 AWG steel wire | To bundle the stem |
| Heatshrink tubing | Various sizes, see the steps |
| Hot glue sticks | — |

## Tools

| Tool | Notes |
|------|-------|
| Soldering iron | Temperature-controlled preferred |
| Hot glue gun | — |
| Scissors | For the flower + heatshrink |
| Heat gun | Optional. A lighter works too, if you're careful |
| 3D-printed soldering jig | Optional but highly recommended |
| 3D printer | Only for the printed flower sheet |
| Origami fold press | Optional, for paper. It creases the fold pattern for you |

### Soldering Jig

Print this before you start. It holds the filament and the stem still while you solder.

<ModelViewer
  src="/models/JIG.glb"
  caption="LED Filament Soldering Jig. Print it before you start"
  download="https://raw.githubusercontent.com/skyfly200/GlowFlora/main/LED%20Filament%20soldering%20JIG3.stl"
  downloadName="LED-Filament-Soldering-JIG.stl"
/>

## Step 1: Prepare the Stem

1. Tin the tips of the battery holder wires so they don't fray during assembly.
2. Twist the wires together with a twist tie, leaving about 2cm of twist tie at the base to secure.
3. Hot glue the twist tie to the back of the battery holder. Avoid blocking the lid or switch.
4. Slide heatshrink tubing over the twisted wires. Cut it so **5–10mm of wire extends beyond the end** of the tubing.
5. Shrink the tubing with a heat gun or quick passes with a lighter. Be careful not to melt the wires.

You now have a **stem assembly**.

## Step 2: Fold the Lily

Pick one sheet. Both make the same flower, and the rest of the build is the same.

### Option A: 3D printed sheet

The sheet is a thin square of PLA. The fold lines are printed in, so you don't crease it first.

| Setting | Value |
|---------|-------|
| Size | 100 mm square, with a 10 mm hole in the center |
| Filament | Plain PLA. Silk PLA doesn't fold well |
| Layers | Three layers of 0.12 mm. The fold lines are one layer thick |
| Nozzle | 0.4 mm, at 220 °C |
| Bottom pattern | Octagram Spiral, so the printed lines cross the folds |
| Supports and brim | None |

<video controls muted loop playsinline preload="metadata" width="600" height="600" style="width: 100%; max-width: 420px; height: auto; border-radius: 8px;" poster="/images/glowflora/lily-fold-poster.jpg" src="/images/glowflora/lily-fold.mp4" aria-label="A flat sheet folds into a lily in four moves"></video>

1. **Close it.** Push the center up from below, so the sheet closes like an umbrella into a bud.
2. **Fold the sides in.** Fold the two side flaps on each of the four faces toward the middle of that face.
3. **Open the petals.** Bend the four petals out.
4. **Curl them.** Curl each petal out and down.

::: info Still being tested
We're still adjusting the folds that bend the most, so this sheet can change a little. The print file isn't on the wiki yet.
:::

### Option B: Origami paper

Use a 10cm square of origami paper. A fold press can crease the pattern for you, but you don't need one.

- [Origami Lily Folding Instructions](http://www.origami-instructions.com/origami-lily.html)

### Open the Base

The stem wires have to slide up through the bottom of the flower.

- **Printed sheet:** cut about 3mm off the tip if the wires don't fit through the hole.
- **Origami paper:** cut about 5mm off the tip.

## Step 3: Slide on the Junction Heatshrink

::: warning Don't skip this step
You can't add it later.
:::

Cut a **12mm piece of heatshrink** and slide it onto the stem assembly now, before you attach the flower.

## Step 4: Slide the Flower onto the Stem

Slide the flower down over the stem assembly so it sits loosely in position. Leave it there for now. You'll glue it in a later step.

## Step 5: Test LED Polarity

Before soldering, turn on the switch and **hold the LED filament wires to the battery holder terminals** to test polarity and confirm the LED works.

- If it lights up, note which wire is positive (+)
- If it doesn't, flip the filament and try again

::: warning Always test first
An LED filament only works one way round. If you solder it backwards, you have to undo a tiny, fragile joint. The test takes a few seconds.
:::

## Step 6: Solder the LED Filament

1. Use the 3D-printed jig (or helping hands) to hold the filament and stem steady.
2. Quickly tin the LED terminals first.
3. Bend the stem wires so they sit parallel to the terminals in the jig.
4. Solder each wire to its terminal. **Work fast** to avoid damaging the filament or melting the wires.

## Step 7: Stress Relief

Hot glue over the solder joints and wire ends to protect them from mechanical stress.

![Soldered LED filament with hot glue stress relief](/images/glowflora/clip-solder-joint.jpg)

## Step 8: Attach the Flower

1. Apply a small **bulge of hot glue** to the stem just above where the heatshrink ends.
2. While the glue is still molten, carefully slide the flower down over it so the glue only contacts the flower's base.
3. Lightly press the flower base into the glue so it bonds flush to the stem.
4. Hold in place until the glue solidifies.

## Step 9: Secure the Junction

Slide the 12mm heatshrink band (from Step 3) up over the stem-flower junction and carefully shrink it with a heat gun or lighter.

## Done

Switch it on.

<ImageCarousel :images="[
  { src: '/images/glowflora/clip-complete-front.jpg', caption: 'Finished Hyphi Stem, front view' },
  { src: '/images/glowflora/clip-complete-side.jpg', caption: 'Side view with clip hardware' },
  { src: '/images/glowflora/clip-complete-held.jpg', caption: 'Finished clip held in hand' },
]" />

::: tip Troubleshooting
- **No light** → check battery orientation and LED polarity at the solder joints
- **Flickering** → cold solder joint, reflow it with the iron
- **Dim** → battery may be discharged; try a fresh CR2032
:::
