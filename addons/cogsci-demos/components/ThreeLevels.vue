<script setup>
// One computational problem (add two numbers), three algorithms that solve it,
// and a few kinds of stuff each algorithm could run on. Laid out as the three
// questions on the COGS 319 day 1 slide: what problem is being solved, what
// process is used, and how the process is implemented.
//
//   <ThreeLevels />
//   <ThreeLevels :a="27" :b="15" algorithm="binary" />
//
// Every algorithm gets the same answer; they differ in their steps (and in how
// many steps they take). Picking an implementation changes nothing above it.
import { computed, onBeforeUnmount, ref, watch } from 'vue'

const props = defineProps({
  a: { type: Number, default: 27 },
  b: { type: Number, default: 15 },
  algorithm: { type: String, default: 'column' }, // column | counting | binary
  max: { type: Number, default: 63 },
})

const ALGS = {
  column: {
    name: 'Column addition',
    blurb: 'Add digit by digit from the right, carrying tens.',
    impls: ['pencil and paper', 'a person, in their head', 'a mechanical calculator'],
  },
  counting: {
    name: 'Counting on',
    blurb: 'Start at a and count up one at a time, b times.',
    impls: ['fingers', 'tally marks', 'beads on a string'],
  },
  binary: {
    name: 'Binary adder',
    blurb: 'Write both numbers in binary; each bit is XOR for the sum, majority for the carry.',
    impls: ['transistors', 'telephone relays', 'McCulloch-Pitts neurons'],
  },
}

const clamp = v => Math.max(0, Math.min(props.max, Math.round(Number(v) || 0)))
const A = ref(clamp(props.a))
const B = ref(clamp(props.b))
const nA = computed(() => clamp(A.value))
const nB = computed(() => clamp(B.value))
const alg = ref(ALGS[props.algorithm] ? props.algorithm : 'column')
const impl = ref(0)
const k = ref(0) // steps taken
let timer = null
const isRunning = ref(false)

const base = computed(() => (alg.value === 'binary' ? 2 : 10))
const digits = (n, b) => { const d = []; do { d.push(n % b); n = Math.floor(n / b) } while (n > 0); return d }

// Carry-grid state for column and binary addition (digits are least-significant first).
const grid = computed(() => {
  const bs = base.value
  const n = digits(nA.value + nB.value, bs).length
  const pad = ds => Array.from({ length: n }, (_, i) => ds[i] ?? null)
  const da = pad(digits(nA.value, bs))
  const db = pad(digits(nB.value, bs))
  const carryIn = [0]
  const out = []
  for (let i = 0; i < n; i++) {
    const s = (da[i] ?? 0) + (db[i] ?? 0) + carryIn[i]
    out.push(s % bs)
    carryIn.push(Math.floor(s / bs))
  }
  return { n, da, db, carryIn, out }
})

const totalSteps = computed(() => (alg.value === 'counting' ? nB.value : grid.value.n))
const done = computed(() => k.value >= totalSteps.value)

const place = i => (base.value === 2 ? `bit ${i}` : ['ones', 'tens', 'hundreds'][i] ?? `10^${i}`)
const lastStep = computed(() => {
  if (k.value === 0) return alg.value === 'counting' ? `Start at ${nA.value}.` : 'Start at the rightmost column.'
  if (alg.value === 'counting') return `Count ${k.value} of ${nB.value}: ${nA.value + k.value}.`
  const g = grid.value, i = k.value - 1
  const x = g.da[i] ?? 0, y = g.db[i] ?? 0, c = g.carryIn[i]
  if (base.value === 2) {
    return `${place(i)}: ${x} XOR ${y} XOR ${c} = ${g.out[i]}, carry ${g.carryIn[i + 1]}.`
  }
  return `${place(i)}: ${x} + ${y} + carry ${c} = ${x + y + c}, write ${g.out[i]}, carry ${g.carryIn[i + 1]}.`
})

const answerShown = computed(() => {
  if (!done.value) return null
  return nA.value + nB.value
})

function stop() { if (timer) { clearInterval(timer); timer = null } isRunning.value = false }
function step() { if (!done.value) k.value++; if (done.value) stop() }
function run() {
  stop()
  if (done.value) k.value = 0
  const ms = alg.value === 'counting' ? Math.max(60, Math.min(350, 4000 / Math.max(1, nB.value))) : 550
  timer = setInterval(step, ms)
  isRunning.value = true
}
function reset() { stop(); k.value = 0 }
watch([nA, nB, alg], reset)
watch(alg, () => { impl.value = 0 })
onBeforeUnmount(stop)

const running = computed(() => isRunning.value && !done.value)
const shownDigit = (i) => (i < k.value ? grid.value.out[i] : null)
const shownCarry = (i) => (i > 0 && i <= k.value && grid.value.carryIn[i] ? grid.value.carryIn[i] : null)
</script>

<template>
  <div class="tl">
    <!-- Computational level -->
    <div class="tl-row">
      <div class="tl-level">
        <span class="tl-tag">Problem</span>
        <span class="tl-q">what is being computed?</span>
      </div>
      <div class="tl-body tl-comp">
        <span class="cd-mono">f(</span>
        <input v-model.number="A" class="tl-num" type="number" min="0" :max="max" aria-label="a" @change="A = clamp(A)" />
        <span class="cd-mono">,</span>
        <input v-model.number="B" class="tl-num" type="number" min="0" :max="max" aria-label="b" @change="B = clamp(B)" />
        <span class="cd-mono">) =</span>
        <span class="tl-answer cd-mono" :class="{ ready: answerShown !== null }">{{ answerShown ?? '?' }}</span>
        <span class="cd-note">the sum, however you get it</span>
      </div>
    </div>

    <!-- Algorithmic level -->
    <div class="tl-row tl-row-alg">
      <div class="tl-level">
        <span class="tl-tag">Process</span>
        <span class="tl-q">what steps are followed?</span>
      </div>
      <div class="tl-body">
        <div class="cd-row">
          <button v-for="(v, key) in ALGS" :key="key" class="cd-btn" :class="{ on: alg === key }" @click="alg = key">{{ v.name }}</button>
        </div>
        <p class="cd-note tl-blurb">{{ ALGS[alg].blurb }}</p>

        <div class="tl-stage">
          <!-- carry grid: column addition and binary -->
          <table v-if="alg !== 'counting'" class="tl-grid cd-mono" :class="{ bin: base === 2 }">
            <tbody>
              <tr class="carry">
                <td class="op" />
                <td v-for="i in grid.n" :key="'c' + i">{{ shownCarry(grid.n - i) ?? '' }}</td>
              </tr>
              <tr>
                <td class="op" />
                <td v-for="i in grid.n" :key="'a' + i" :class="{ now: grid.n - i === k - 1 }">{{ grid.da[grid.n - i] ?? '' }}</td>
                <td class="dec">{{ base === 2 ? `= ${nA}` : '' }}</td>
              </tr>
              <tr class="rule">
                <td class="op">+</td>
                <td v-for="i in grid.n" :key="'b' + i" :class="{ now: grid.n - i === k - 1 }">{{ grid.db[grid.n - i] ?? '' }}</td>
                <td class="dec">{{ base === 2 ? `= ${nB}` : '' }}</td>
              </tr>
              <tr class="result">
                <td class="op" />
                <td v-for="i in grid.n" :key="'r' + i" :class="{ now: grid.n - i === k - 1 }">{{ shownDigit(grid.n - i) ?? '' }}</td>
                <td class="dec">{{ base === 2 && done ? `= ${nA + nB}` : '' }}</td>
              </tr>
            </tbody>
          </table>

          <!-- counting on -->
          <div v-else class="tl-count">
            <div class="tl-count-num cd-mono">{{ nA + k }}</div>
            <div class="tl-dots" :aria-label="`${k} of ${nB} counted`">
              <span v-for="i in nB" :key="i" class="dot" :class="{ on: i <= k }" />
              <span v-if="nB === 0" class="cd-note">nothing to count</span>
            </div>
          </div>

          <div class="tl-side">
            <p class="tl-step cd-mono">{{ lastStep }}</p>
            <div class="cd-controls">
              <button class="cd-btn primary" :disabled="done" @click="stop(); step()">Step</button>
              <button class="cd-btn" @click="running ? stop() : run()">{{ running ? 'Pause' : 'Run' }}</button>
              <button class="cd-btn" @click="reset">Reset</button>
              <span>steps: <b class="cd-num">{{ k }}</b> / {{ totalSteps }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Implementation level -->
    <div class="tl-row">
      <div class="tl-level">
        <span class="tl-tag">Stuff</span>
        <span class="tl-q">what is it made of?</span>
      </div>
      <div class="tl-body">
        <div class="cd-row">
          <button v-for="(name, i) in ALGS[alg].impls" :key="name" class="cd-btn" :class="{ on: impl === i }" @click="impl = i">{{ name }}</button>
        </div>
        <p class="cd-note">Running on <b>{{ ALGS[alg].impls[impl] }}</b>. Swapping the stuff changes nothing above this line.</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.tl { display: flex; flex-direction: column; gap: 0.6rem; width: 100%; font-size: 0.95rem; }
.tl-row { display: grid; grid-template-columns: 9.5rem 1fr; gap: 1rem; align-items: start; padding: 0.55rem 0.8rem; border: 1px solid var(--fenbrook-rule, #444); border-radius: 10px; }
.tl-row-alg { border-color: var(--fenbrook-accent, orange); }
.tl-level { display: flex; flex-direction: column; gap: 0.1rem; padding-top: 0.15rem; }
.tl-tag { font-family: 'JetBrains Mono', monospace; font-size: 0.78rem; letter-spacing: 0.1em; text-transform: uppercase; color: var(--fenbrook-accent, orange); }
.tl-q { font-size: 0.8rem; color: var(--fenbrook-fg-soft, #bbb); line-height: 1.25; }
.tl-body { display: flex; flex-direction: column; gap: 0.35rem; min-width: 0; }
.tl-comp { flex-direction: row; align-items: center; gap: 0.4rem; font-size: 1.2rem; }
.tl-comp .cd-note { margin-left: 0.8rem; }
.tl-num { width: 3.6rem; font: inherit; font-family: 'JetBrains Mono', monospace; text-align: center; background: transparent; color: var(--fenbrook-fg, #eee); border: 1px solid var(--fenbrook-rule, #555); border-radius: 6px; padding: 0.1rem 0.2rem; }
.tl-answer { min-width: 2.5rem; text-align: center; color: var(--fenbrook-fg-soft, #999); }
.tl-answer.ready { color: var(--fenbrook-accent, orange); font-weight: 600; }
.tl-blurb { margin: 0; }
.tl-stage { display: flex; gap: 1.5rem; align-items: center; min-height: 8.6rem; }
.tl-side { display: flex; flex-direction: column; gap: 0.6rem; flex: 1; min-width: 0; }
.tl-step { margin: 0; font-size: 0.85rem; color: var(--fenbrook-fg, #eee); min-height: 2.4em; }
.tl-grid { border-collapse: collapse; font-size: 1.35rem; }
.tl-grid.bin { font-size: 1.1rem; }
.tl-grid td { width: 1.5em; height: 1.45em; text-align: center; padding: 0; color: var(--fenbrook-fg, #eee); }
.tl-grid td.op { width: 1em; color: var(--fenbrook-fg-soft, #bbb); }
.tl-grid td.dec { width: auto; padding-left: 0.8em; text-align: left; font-size: 0.75em; color: var(--fenbrook-fg-soft, #bbb); white-space: nowrap; }
.tl-grid tr.carry td { font-size: 0.65em; height: 1.2em; color: var(--fenbrook-accent, orange); }
.tl-grid tr.rule td:not(.dec) { border-bottom: 2px solid var(--fenbrook-fg, #eee); }
.tl-grid tr.rule td.op { border-bottom: 2px solid var(--fenbrook-fg, #eee); }
.tl-grid tr.result td { color: var(--fenbrook-accent, orange); font-weight: 600; }
.tl-grid td.now { background: color-mix(in srgb, var(--fenbrook-accent, orange) 18%, transparent); }
.tl-count { display: flex; align-items: center; gap: 1rem; width: 22rem; }
.tl-count-num { font-size: 2.4rem; min-width: 3.2rem; text-align: right; color: var(--fenbrook-accent, orange); }
.tl-dots { display: flex; flex-wrap: wrap; gap: 4px; max-width: 16rem; }
.dot { width: 11px; height: 11px; border-radius: 50%; border: 1px solid var(--fenbrook-fg-soft, #bbb); }
.dot.on { background: var(--fenbrook-accent, orange); border-color: var(--fenbrook-accent, orange); }
</style>
