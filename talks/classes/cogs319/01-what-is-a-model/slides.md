---
theme: fenbrook
title: What is a model?
info: |
  ## What is a model?
  COGS 319, day 1: what models are for, the loop between theory and data,
  what kind of thing a mind is, the three levels of a computational account,
  and how the course works.
transition: fade
addons:
  - '@/../../../../addons/cogsci-demos'
themeConfig:
  course: COGS 319
  event: What is a model?
layout: cover-day
day: '01'
---

# What is a model?

::discussion::

What purposes does a model serve?

What qualities does a model have?

What properties are desirable for models?

---
layout: quote
clicks: 3
---

<p class="mcc">
  <span :class="{ on: $clicks === 0 }">The essential purpose of cognitive modeling is to allow investigation of the implications of ideas, beyond the limits of human thinking. Models allow the exploration of the implications of ideas that cannot be fully explored by thought alone. </span>
  <span :class="{ on: $clicks === 1 }">As such, they are vehicles for scientific discovery, in much the same way as experiments on human (or other) participants. But the discoveries take a particular form: A system with a particular set of specified properties has another set of properties that arise from those in the specified set as consequences. </span>
  <span :class="{ on: $clicks === 2 }">From observations of this type, we then attempt to draw implications for the nature of human cognition. Alas, such inferences are under-constrained, and there is often room for differences of opinion concerning the meaning of the outcome of a given investigation. </span>
  <span :class="{ on: $clicks === 3 }">The implication of this is not that models are useless, but that care in interpreting their successes and failures, as well as further investigation, is usually required. This makes modeling an ongoing process, just like other aspects of science.</span>
</p>

::attribution::

<em>Jay McClelland</em>

<style scoped>
.mcc { font-size: 1.15rem !important; line-height: 1.5; }
.mcc span { opacity: 0.28; transition: opacity 0.35s; }
.mcc span.on { opacity: 1; }
</style>

---
clicks: 3
---

<script setup>
const _specs = import.meta.glob('./diagrams/*.json', { eager: true, import: 'default' })
const spec = _specs['./diagrams/theory-data-loop.json']
</script>

<Diagram class="loop" :spec="spec" />

<style scoped>
.loop { width: 100%; max-height: 470px; }
.loop :deep(.box rect) { fill: none; stroke: none; }
.loop :deep(.box-node rect) { fill: none; stroke: currentColor; stroke-width: 2.5; }
.loop :deep(.box-node text) { font-family: 'JetBrains Mono', ui-monospace, monospace; }
.loop :deep(.box-pred rect) { fill: none; stroke: currentColor; stroke-width: 1.8; }
.loop :deep(.box-pred text) { font-family: 'JetBrains Mono', ui-monospace, monospace; }
.loop :deep(.box-question text) { fill: var(--fenbrook-fg-soft); }
.loop :deep(.connector-flow path) { stroke-width: 2.2; }
</style>

---
layout: section
---

# What are <em>computational cognitive</em> models?

---
layout: media
side: right
---

<script setup>
const base = import.meta.env.BASE_URL
</script>

# What kind of thing is a mind?

::media::

<img class="neuron" :src="base + 'images/neuron-art.jpg'" alt="Painting of neurons in black and bright blue ink on gold leaf, in a blue metal frame: branching dendrites spread from several cell bodies. Credited to gregadunn.com." />

<style scoped>
.neuron { max-height: 470px; width: auto; margin: 0 auto; display: block; }
</style>

---
layout: center
clicks: 1
---

<script setup>
const base = import.meta.env.BASE_URL
</script>

<div class="scene">
  <AnnotatedImage :src="base + 'images/edelman-scene.jpg'" :viewbox="[646.6, 431.4]" max-height="430px">
    <Box :at="[133.8, 27.5, 160.9, 333.0]" :reveal-at="1" variant="obj" />
    <Box :at="[108.2, 52.6, 86.0, 83.3]" :reveal-at="1" variant="obj" />
    <Box :at="[439.6, 115.1, 96.9, 172.1]" :reveal-at="1" variant="obj" />
    <Box :at="[557.1, 115.1, 96.9, 172.1]" :reveal-at="1" variant="obj" />
    <Box :at="[416.7, 205.3, 190.5, 155.2]" :reveal-at="1" variant="obj" />
    <Label :at="[140.0, 8.2]" :reveal-at="1" variant="tag">kid</Label>
    <Label :at="[92.0, 33.9]" :reveal-at="1" variant="tag">ball</Label>
    <Label :at="[439.6, 95.8]" :reveal-at="1" variant="tag">adult</Label>
    <Label :at="[553.0, 95.8]" :reveal-at="1" variant="tag">adult</Label>
    <Label :at="[421.4, 187.8]" :reveal-at="1" variant="tag">dog</Label>
  </AnnotatedImage>
  <p class="credit">Adapted from Shimon Edelman</p>
</div>

<style scoped>
.scene { display: flex; flex-direction: column; align-items: center; gap: 0.4rem; }
.credit { font-size: 0.8rem !important; color: var(--fenbrook-fg-soft); margin: 0; }
:deep(.annotated-box-obj) { border: 2px solid #fff; border-radius: 10px; box-shadow: 0 0 0 1px rgba(0, 0, 0, 0.35); }
:deep(.annotated-label-tag) { color: #fff; font-size: 0.8rem; line-height: 1; text-shadow: 0 1px 3px rgba(0, 0, 0, 0.9); }
</style>

---
clicks: 2
---

<div class="mind">
  <p class="q">What kind of thing is a mind?</p>
  <div class="a" v-click="1">
    <p>It's <strong>not</strong> what it is made of.</p>
    <p>It's <strong>what it does</strong>, and how it relates to the world.</p>
  </div>
  <div class="how" v-click="2">
    <svg viewBox="0 0 70 95" aria-hidden="true"><path d="M 2 88 C 40 82, 52 70, 50 52 C 48 36, 54 24, 56 6" fill="none" stroke="currentColor" stroke-width="2.2" /><path d="M 49 15 L 56 4 L 61 16" fill="none" stroke="currentColor" stroke-width="2.2" /></svg>
    <p>How do we describe these functions and relationships?</p>
  </div>
</div>

<style scoped>
.mind { position: relative; display: grid; grid-template-columns: 1fr 1fr; align-items: center; gap: 2.5rem; min-height: 360px; }
.q { font-size: 1.6rem !important; text-align: right; margin: 0; }
.a p { font-size: 1.5rem !important; margin: 0 0 1rem; }
.how { position: absolute; left: 30%; top: 75%; display: flex; flex-direction: row-reverse; align-items: flex-start; gap: 0.3rem; }
.how p { font-size: 1.3rem !important; margin: 2.6rem 0 0; transform: rotate(-5deg); max-width: 18ch; text-align: center; }
.how svg { width: 60px; height: 82px; margin-left: -1rem; color: var(--fenbrook-fg); }
</style>

---

We can use the language of <strong>computation</strong>.

Theory of computation gives us a rich set of formal tools to think about processes (<em>aka</em> algorithms!) and how they work.

---

<script setup>
const base = import.meta.env.BASE_URL
</script>

<div class="levels">
  <img :src="base + 'images/edelman-scene.jpg'" alt="The same garden photo: a kid holding a soccer ball, two adults seated behind, and a dog." />
  <div class="qs">
    <div class="lv">what computational problem is being solved?</div>
    <div class="lv strong">what computational processes are used?</div>
    <div class="lv">how is the process implemented?</div>
  </div>
</div>

<style scoped>
.levels { display: grid; grid-template-columns: 1fr 1fr; gap: 2.5rem; align-items: center; }
.levels img { width: 100%; border-radius: 4px; }
.qs { display: flex; flex-direction: column; gap: 1.3rem; }
.lv { font-family: 'JetBrains Mono', ui-monospace, monospace; font-size: 1.15rem; text-align: center; border: 2px solid currentColor; border-radius: 14px; padding: 1.2rem 1rem; }
.lv.strong { font-weight: 700; }
</style>

---
layout: panel
---

## Try it: one problem, three levels

<ThreeLevels :a="27" :b="15" />

<!--
Added for the Slidev version. The same problem (add two numbers) solved by three algorithms: column addition, counting on, and a binary adder. Every one gets the same answer, but the steps differ, and so does how many steps they take (counting on takes b steps; column addition takes one per digit). The bottom row lists stuff each algorithm could run on; switching it changes nothing above it. McCulloch-Pitts neurons under the binary adder look ahead to day 4.
-->

---

**This semester**

Neural networks from 1943 → 2025.

How has the development of neural network models over the past 80 years influenced how we think about the mind?

---

**Course structure**

Tuesdays we will typically look at a new technique or model type.

Thursdays we will typically discuss a paper that uses that technique.

Fridays we will have a lab for hands-on work, typically building the model from Thursday's paper.

---

**Assignments**

Weekly labs are 55% of grade. These are skill building activities, not evaluations of your ability to code.

Course project is 30% of your grade.

Participation is 15% of your grade.

---

Fill out pre-course survey on Moodle.

Sign up for a free Google Colab Pro account. Link on Moodle.
