<script setup>
import { reactive, computed, ref, onMounted, watch } from 'vue';
import { useQuasar } from 'quasar';

const $q = useQuasar();
const showSetup = ref(true);
const undoStack = reactive([]);

// Pomocná proměnná pro barvy (téma)
const theme = ref('dark'); // 'dark', 'light', 'clay'

const state = reactive({
  p1: { name: 'MICHAL', points: 0, games: 0, sets: 0 },
  p2: { name: 'SOUPEŘ', points: 0, games: 0, sets: 0 },
  server: 1,
  history: [],
});

// Detekce orientace pomocí Quasaru
const isLandscape = computed(() => $q.screen.width > $q.screen.height);

// --- LOGIKA PAMĚTI ---
onMounted(() => {
  state.p1.name = localStorage.getItem('tennis_p1') || 'MICHAL';
  state.p2.name = localStorage.getItem('tennis_p2') || 'SOUPEŘ';
});

watch(
  () => state.p1.name,
  (val) => localStorage.setItem('tennis_p1', val)
);
watch(
  () => state.p2.name,
  (val) => localStorage.setItem('tennis_p2', val)
);

// --- VÝPOČTY SKÓRE ---
const pointsMap = ['0', '15', '30', '40', 'AD'];
const score1 = computed(() => pointsMap[state.p1.points] || '0');
const score2 = computed(() => pointsMap[state.p2.points] || '0');

// Breakball: Podává soupeř a hráč má šanci vyhrát gam (30:40, 40:AD atd.)
const isP1Breakball = computed(
  () =>
    state.server === 2 &&
    state.p1.points >= 3 &&
    state.p1.points > state.p2.points
);
const isP2Breakball = computed(
  () =>
    state.server === 1 &&
    state.p2.points >= 3 &&
    state.p2.points > state.p1.points
);

// --- HRANÍ (zkráceno pro ukázku, funkce zůstávají stejné) ---
function saveHistory() {
  undoStack.push(JSON.parse(JSON.stringify(state)));
  if (undoStack.length > 30) undoStack.shift();
}

function undo() {
  if (undoStack.length === 0) return;
  const last = undoStack.pop();
  state.p1 = last.p1;
  state.p2 = last.p2;
  state.server = last.server;
  state.history = last.history;
}

function winGame(playerNum) {
  const p = playerNum === 1 ? state.p1 : state.p2;
  const o = playerNum === 1 ? state.p2 : state.p1;
  p.points = 0;
  o.points = 0;
  p.games++;
  state.server = (state.p1.games + state.p2.games) % 2 === 0 ? 1 : 2;
  if (p.games >= 6 && p.games - o.games >= 2) winSet(playerNum);
}

function addPoint(playerNum) {
  saveHistory();
  const p = playerNum === 1 ? state.p1 : state.p2;
  const o = playerNum === 1 ? state.p2 : state.p1;
  if (p.points === 3 && o.points < 3) winGame(playerNum);
  else if (p.points === 3 && o.points === 3) p.points = 4;
  else if (p.points === 3 && o.points === 4) o.points = 3;
  else if (p.points === 4) winGame(playerNum);
  else p.points++;
}

function winSet(playerNum) {
  state.history.push({ p1: state.p1.games, p2: state.p2.games });
  const p = playerNum === 1 ? state.p1 : state.p2;
  p.sets++;
  state.p1.games = 0;
  state.p2.games = 0;
  if (p.sets === 2) {
    alert(`Vítěz: ${p.name}`);
    resetMatch();
  }
}

function resetMatch() {
  state.p1.points = 0;
  state.p1.games = 0;
  state.p1.sets = 0;
  state.p2.points = 0;
  state.p2.games = 0;
  state.p2.sets = 0;
  state.server = 1;
  state.history = [];
}
</script>

<template>
  <q-layout view="lHh Lpr lFf" :class="['theme-' + theme, 'bg-black']">
    <q-header v-if="!isLandscape" flat class="bg-transparent q-pa-md">
      <div class="row justify-between items-center">
        <div class="text-overline text-grey-8">TENIS PRO v2</div>
        <div class="row q-gutter-xs">
          <div v-for="(s, i) in state.history" :key="i" class="set-pill">
            {{ s.p1 }}:{{ s.p2 }}
          </div>
          <div class="set-pill active">
            {{ state.p1.games }}:{{ state.p2.games }}
          </div>
        </div>
        <q-btn
          flat
          round
          icon="settings"
          color="grey-8"
          @click="showSetup = true"
        />
      </div>
    </q-header>

    <q-page-container>
      <q-page
        :class="isLandscape ? 'row no-wrap' : 'column no-wrap'"
        class="overflow-hidden"
      >
        <div
          class="col column justify-center items-center relative-position zone"
          @click="addPoint(1)"
          :class="[state.server === 1 ? 'serving' : 'waiting']"
        >
          <div v-if="state.server === 1" class="ghost-ball">🎾</div>
          <div class="score-display" :class="{ 'break-text': isP1Breakball }">
            {{ score1 }}
          </div>
          <div v-if="isP1Breakball" class="break-label pulse">BREAKBALL</div>

          <div class="absolute-bottom q-pa-lg text-center">
            <div class="text-h3 text-black text-weight-black text-uppercase">
              {{ state.p1.name }}
            </div>
            <div class="text-subtitle1 text-black opacity-70">
              SETY: {{ state.p1.sets }} | GAMY: {{ state.p1.games }}
            </div>
          </div>
        </div>

        <q-separator :vertical="isLandscape" color="black" size="2px" />

        <div
          class="col column justify-center items-center relative-position zone"
          @click="addPoint(2)"
          :class="[state.server === 2 ? 'serving' : 'waiting']"
        >
          <div v-if="state.server === 2" class="ghost-ball">🎾</div>
          <div class="score-display" :class="{ 'break-text': isP2Breakball }">
            {{ score2 }}
          </div>
          <div v-if="isP2Breakball" class="break-label pulse">BREAKBALL</div>

          <div class="absolute-bottom q-pa-lg text-center">
            <div class="text-h3 text-black text-weight-black text-uppercase">
              {{ state.p2.name }}
            </div>
            <div class="text-subtitle1 text-black opacity-70">
              SETY: {{ state.p2.sets }} | GAMY: {{ state.p2.games }}
            </div>
          </div>
        </div>
      </q-page>
    </q-page-container>

    <q-footer flat class="bg-black q-pa-sm">
      <div class="row q-gutter-md justify-center">
        <q-btn
          flat
          dense
          class="q-px-xl bg-grey-10 text-white"
          label="UNDO"
          @click.stop="undo"
          icon="undo"
        />
        <q-btn
          v-if="isLandscape"
          flat
          round
          icon="settings"
          color="grey-8"
          @click="showSetup = true"
        />
        <q-btn
          flat
          dense
          class="q-px-xl bg-grey-10 text-white"
          label="RESET"
          @click.stop="resetMatch"
          icon="refresh"
        />
      </div>
    </q-footer>

    <q-dialog v-model="showSetup" persistent>
      <q-card
        class="bg-grey-10 text-white"
        style="border-radius: 20px; width: 350px"
      >
        <q-card-section class="text-h6 text-center"
          >NASTAVENÍ ZÁPASU</q-card-section
        >

        <q-card-section class="q-gutter-y-md">
          <q-input v-model="state.p1.name" label="Jméno Hráč 1" dark filled />
          <q-input v-model="state.p2.name" label="Jméno Hráč 2" dark filled />

          <div class="text-overline text-grey-5 q-mt-md">VZHLED KURTU</div>
          <div class="row q-gutter-sm">
            <q-btn
              flat
              class="col"
              :class="theme === 'dark' ? 'bg-accent text-black' : 'bg-grey-9'"
              label="DARK"
              @click="theme = 'dark'"
            />
            <q-btn
              flat
              class="col"
              :class="theme === 'clay' ? 'bg-accent text-black' : 'bg-grey-9'"
              label="CLAY"
              @click="theme = 'clay'"
            />
          </div>

          <q-btn
            label="ZAVŘÍT"
            color="accent"
            text-color="black"
            class="full-width q-mt-lg"
            v-close-popup
          />
        </q-card-section>
      </q-card>
    </q-dialog>
  </q-layout>
</template>

<style scoped>
/* Responzivní velikost písma */
.score-display {
  font-family: 'JetBrains Mono', monospace;
  font-size: clamp(
    8rem,
    25vh,
    15rem
  ); /* Dynamická velikost podle výšky obrazovky */
  font-weight: 800;
  line-height: 1;
  z-index: 1;
}

/* Landscape úpravy */
@media (orientation: landscape) {
  .score-display {
    font-size: clamp(5rem, 40vw, 12rem);
  }
  .ghost-ball {
    font-size: 15rem;
  }
}
.zone {
  transition: all 0.5s ease;
  overflow: hidden;
}

/* Podávající hráč má celé pole v barvě tenisáku */
.serving {
  background-color: #d4fc04;
  color: black;
}

.waiting {
  background-color: #111;
  color: #444; /* Čísla neaktivního hráče jsou potlačená */
}

.ghost-ball {
  position: absolute;
  font-size: 25rem;
  opacity: 0.1;
  z-index: 0;
  pointer-events: none;
}

.score-display {
  font-family: 'JetBrains Mono', monospace;
  font-size: 13rem;
  font-weight: 800;
  line-height: 1;
  z-index: 1;
}

.break-text {
  color: #ff3333 !important; /* Červené skóre při breakballu */
  text-shadow: 0 0 40px rgba(255, 51, 51, 0.4);
}

.break-label {
  background: black;
  color: white;
  padding: 8px 24px;
  border-radius: 50px;
  font-weight: 900;
  font-size: 1.2rem;
  z-index: 2;
  margin-top: -20px;
}

.pulse {
  animation: pulse-animation 1s infinite alternate;
}

@keyframes pulse-animation {
  from {
    transform: scale(1);
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.5);
  }
  to {
    transform: scale(1.1);
    box-shadow: 0 0 30px rgba(255, 0, 0, 0.6);
  }
}

.set-pill {
  padding: 4px 10px;
  border-radius: 4px;
  background: #222;
  font-size: 0.8rem;
}
.set-pill.active {
  background: #d4fc04;
  color: black;
}
.opacity-70 {
  opacity: 0.7;
}
</style>
