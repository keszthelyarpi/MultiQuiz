<script setup lang="ts">
import { ref } from 'vue';
import yaml from 'js-yaml';
import { computed } from 'vue';

const kerdesek = ref<any[]>([]);
const hibaUzenet = ref<string | null>(null);
const mutatFormatoSeged = ref(false);
const tesztInditva = ref(false);
const limit = ref(1);
const generaltKerdesek = ref<any[]>([]);
const felhasznaloValaszai = ref<Record<number, any>>({});
const ellenorzott = ref(false);

const fajlFeltoltve = (esemeny: Event) => {
  hibaUzenet.value = null;
  const input = esemeny.target as HTMLInputElement;

  if (!input.files || input.files.length === 0) return;

  const fajl = input.files[0];

  if (fajl) {
    const olvaso = new FileReader();

    olvaso.onload = (e) => {
      try {
        const tartalom = e.target?.result as string;
        const feldolgozottAdat = yaml.load(tartalom);

        if (Array.isArray(feldolgozottAdat)) {
          kerdesek.value = feldolgozottAdat;
        } else {
          hibaUzenet.value = "A fájl formátuma nem megfelelő. Egy listát várunk.";
        }
      } catch (hiba) {
        hibaUzenet.value = "Hiba a feldolgozás során. Ellenőrizd a YAML szintaxist!";
        console.error(hiba);
      }
    };

    olvaso.readAsText(fajl);
  }
};

const keveres = (tomb: any[]) => {
  const masolat = [...tomb];
  for (let i = masolat.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [masolat[i], masolat[j]] = [masolat[j], masolat[i]];
  }
  return masolat;
};

const tesztInditasa = () => {
  let alap = keveres(kerdesek.value);
  generaltKerdesek.value = alap.slice(0, limit.value);

  felhasznaloValaszai.value = {};
  generaltKerdesek.value.forEach((k, index) => {
    if (k.tipus === 'tobbvalasztos') {
      felhasznaloValaszai.value[index] = [];
    } else if (k.tipus === 'parositos') {
      felhasznaloValaszai.value[index] = {};
    } else {
      felhasznaloValaszai.value[index] = null;
    }
  });

  ellenorzott.value = false;
  tesztInditva.value = true;
};

const tesztEllenorzese = () => {
  ellenorzott.value = true;
};

const isHelyes = (index: number): boolean => {
  const k = generaltKerdesek.value[index];
  const v = felhasznaloValaszai.value[index];

  if (k.tipus === 'igaz-hamis') {
    return v === k.valasz;
  }

  if (k.tipus === 'tobbvalasztos') {
    if (!v || v.length !== k.helyes_valaszok.length) return false;
    return k.helyes_valaszok.every((h: string) => v.includes(h));
  }

  if (k.tipus === 'rovid-valasz') {
    return v?.toString().trim().toLowerCase() === k.valasz.toString().trim().toLowerCase();
  }

  if (k.tipus === 'parositos') {
    const balOldaliKulcsok = Object.keys(k.parok);
    return balOldaliKulcsok.every(kulcs => v[kulcs] === k.parok[kulcs]);
  }

  return false;
};

const statisztika = computed(() => {
  const osszes = generaltKerdesek.value.length;
  const helyes = generaltKerdesek.value.filter((_, i) => isHelyes(i)).length;
  const szazalek = osszes > 0 ? Math.round((helyes / osszes) * 100) : 0;
  return { osszes, helyes, szazalek };
});
</script>

<template>
  <div class="container mt-5" style="max-width: 800px;">
    <h1 class="text-center mb-5">🎓 Quiz gyakorlás</h1>

    <div v-if="kerdesek.length === 0" class="card shadow">
      <div class="card-body text-center p-5">
        <h3>Első lépés: Töltsd fel a kérdéseidet</h3>
        <input class="form-control mt-4 mb-4" type="file" @change="fajlFeltoltve" accept=".yaml,.yml,.txt">

        <button @click="mutatFormatoSeged = !mutatFormatoSeged" class="btn btn-outline-secondary btn-sm">
          {{ mutatFormatoSeged ? '▲ Segédlet elrejtése' : '▼ Hogyan kell kinéznie a fájlnak?' }}
        </button>

        <div v-if="mutatFormatoSeged" class="mt-4 text-start bg-light p-3 border rounded" style="font-size: 0.9rem;">
          <p>A kérdéseket <strong>YAML</strong> formátumban kell megadni. Ügyelj a behúzásokra (szóközökre)! Példa a
            szerkezetre:</p>

          <pre class="bg-dark text-light p-3 rounded mt-2"><code>- tipus: igaz-hamis
  kerdes: "Ez a kérdés nem hamis, hanem igaz."
  valasz: false
  magyarazat: "Ez a kérdés valójában hamis"

- tipus: tobbvalasztos
  kerdes: "Melyik válaszok helyesek?"
  opciok:
    A: "Első válasz"
    B: "Második válasz"
    C: "Harmadik válasz"
    D: "Negyedik válasz"
  helyes_valaszok: ["A","C"]

- tipus: parositos
  kerdes: "Össze kell párosítani a megfelelő elemeket."
  parok:
    "Ez a mondat az első": "Ez tartozik az első mondathoz"
    "Ez a második": "Ez is a második"

- tipus: rovid-valasz
  kerdes: "Honnan kéne tudni a pontos szöveget a rövid válasznál?"
  valasz: "nem tudom, de az ellenőrzésnél ki lesz írva a jó válasz"


Üres template, amit a fájlba tudsz másolni:

- tipus: igaz-hamis
  kerdes: ""
  valasz: true false
  magyarazat: ""

- tipus: tobbvalasztos
  kerdes: ""
  opciok:
    A: ""
    B: ""
    C: ""
    D: ""
  helyes_valaszok: ["",""]

- tipus: parositos
  kerdes: ""
  parok:
    "": ""
    "": ""
    "": ""
    "": ""
    "": ""

- tipus: rovid-valasz
  kerdes: ""
  valasz: ""</code></pre>
        </div>
      </div>
    </div>

    <div v-else-if="!tesztInditva" class="card shadow">
      <div class="card-body p-4">
        <h3 class="card-title">Beállítások</h3>
        <p class="text-muted small">Összesen {{ kerdesek.length }} kérdés található a fájlban.</p>

        <div class="mb-3">
          <label class="form-label">Hány kérdést szeretnél kapni?</label>
          <input type="number" v-model="limit" class="form-control" :max="kerdesek.length" min="1">
        </div>

        <button @click="tesztInditasa" class="btn btn-primary w-100 btn-lg">
          Teszt indítása (Véletlenszerű sorrendben)
        </button>
        <button @click="kerdesek = []" class="btn btn-link btn-sm w-100 mt-2 text-secondary">
          Másik fájl választása
        </button>
      </div>
    </div>
    <div v-else>
      <div v-if="ellenorzott" class="card shadow mb-4 border-primary shadow">
        <div class="card-body text-center">
          <h3 class="card-title">Eredmény</h3>
          <div class="display-4 fw-bold" :class="statisztika.szazalek >= 50 ? 'text-success' : 'text-danger'">
            {{ statisztika.szazalek }}%
          </div>
          <p class="fs-5 mt-2">
            Helyes válaszok: <strong>{{ statisztika.helyes }}</strong> / {{ statisztika.osszes }}
          </p>
          <div class="progress mb-3" style="height: 25px;">
            <div class="progress-bar" :class="statisztika.szazalek >= 50 ? 'bg-success' : 'bg-danger'"
              :style="{ width: statisztika.szazalek + '%' }"></div>
          </div>
        </div>
      </div>

      <div v-for="(k, index) in generaltKerdesek" :key="index" class="card mb-4 shadow-sm border-2"
        :class="ellenorzott ? (isHelyes(index) ? 'border-success' : 'border-danger') : ''">

        <div class="card-body">
          <div class="d-flex justify-content-between align-items-start">
            <span class="badge bg-secondary mb-2">{{ k.tipus }}</span>
            <div v-if="ellenorzott">
              <span v-if="isHelyes(index)" class="badge bg-success fs-6">✓ Helyes</span>
              <span v-else class="badge bg-danger fs-6">✗ Helytelen</span>
            </div>
          </div>

          <h5 class="card-title">{{ index + 1 }}. {{ k.kerdes }}</h5>
          <hr>

          <div class="p-3 bg-light rounded">
            <div v-if="k.tipus === 'igaz-hamis'">
              <div class="form-check form-check-inline">
                <input class="form-check-input" type="radio" :name="'q_' + index" :value="true"
                  v-model="felhasznaloValaszai[index]" :disabled="ellenorzott">
                <label class="form-check-label fw-bold">Igaz</label>
              </div>
              <div class="form-check form-check-inline">
                <input class="form-check-input" type="radio" :name="'q_' + index" :value="false"
                  v-model="felhasznaloValaszai[index]" :disabled="ellenorzott">
                <label class="form-check-label fw-bold">Hamis</label>
              </div>

              <div v-if="ellenorzott && !isHelyes(index)" class="mt-3">
                <div class="text-danger fw-bold mb-2 small text-uppercase">A helyes válasz: {{ k.valasz ? 'Igaz' :
                  'Hamis' }}</div>
                <div v-if="k.magyarazat" class="alert alert-warning py-2 mb-0 small">{{ k.magyarazat }}</div>
              </div>
            </div>

            <div v-else-if="k.tipus === 'tobbvalasztos'">
              <div v-for="(opcioSzoveg, betu) in k.opciok" :key="betu" class="form-check">
                <input class="form-check-input" type="checkbox" :id="'q_' + index + '_' + betu" :value="betu"
                  v-model="felhasznaloValaszai[index]" :disabled="ellenorzott">
                <label class="form-check-label" :for="'q_' + index + '_' + betu">
                  <strong>{{ betu }})</strong> {{ opcioSzoveg }}
                  <span v-if="ellenorzott && k.helyes_valaszok.includes(betu)"
                    class="text-success fw-bold ms-2">✓</span>
                </label>
              </div>

              <div v-if="ellenorzott && !isHelyes(index)" class="mt-3">
                <div class="text-danger fw-bold mb-2 small text-uppercase">Helytelen válasz!</div>
                <div class="alert alert-info py-2 mb-0 small">
                  <strong>A helyes megoldás(ok):</strong> {{ k.helyes_valaszok.join(', ') }}
                </div>

                <div v-if="k.magyarazat" class="alert alert-warning py-2 mt-2 mb-0 small">
                  <strong>Magyarázat:</strong> {{ k.magyarazat }}
                </div>
              </div>

              <div v-if="ellenorzott && isHelyes(index)" class="mt-3 text-success fw-bold small">
                Minden helyes opciót bejelöltél!
              </div>
            </div>

            <div v-else-if="k.tipus === 'rovid-valasz'">
              <input type="text" class="form-control" v-model="felhasznaloValaszai[index]"
                placeholder="Ide írd a választ..." :disabled="ellenorzott"
                :class="ellenorzott ? (isHelyes(index) ? 'is-valid' : 'is-invalid') : ''">
              <div v-if="ellenorzott && !isHelyes(index)" class="mt-2 text-danger small">
                Elvárt megoldás: <strong>{{ k.valasz }}</strong>
              </div>
            </div>

            <div v-else-if="k.tipus === 'parositos'">
              <div v-for="(jobbOldal, balOldal) in k.parok" :key="balOldal" class="row mb-2 align-items-center">
                <div class="col-md-6 fw-bold small">{{ balOldal }}</div>
                <div class="col-md-6">
                  <select class="form-select form-select-sm" v-model="felhasznaloValaszai[index][balOldal]"
                    :disabled="ellenorzott"
                    :class="ellenorzott ? (felhasznaloValaszai[index][balOldal] === k.parok[balOldal] ? 'border-success' : 'border-danger') : ''">
                    <option :value="undefined">Válassz...</option>
                    <option v-for="(opcio, opIdx) in Object.values(k.parok)" :key="opIdx" :value="opcio">
                      {{ opcio }}
                    </option>
                  </select>
                </div>
              </div>

              <div v-if="ellenorzott && !isHelyes(index)" class="mt-3">
                <div class="text-danger fw-bold mb-2 small text-uppercase">Helytelen párosítás!</div>

                <div class="alert alert-info py-2 mb-0 small">
                  <strong>A helyes kapcsolatok:</strong>
                  <ul class="mb-0 mt-1 px-3">
                    <li v-for="(helyesJobb, helyesBal) in k.parok" :key="helyesBal">
                      {{ helyesBal }} <span class="text-primary fw-bold">➔</span> {{ helyesJobb }}
                    </li>
                  </ul>
                </div>

                <div v-if="k.magyarazat" class="alert alert-warning py-2 mt-2 mb-0 small">
                  <strong>Magyarázat:</strong> {{ k.magyarazat }}
                </div>
              </div>

              <div v-if="ellenorzott && isHelyes(index)" class="mt-3 text-success fw-bold small">
                ✓ Minden párt tökéletesen eltaláltál!
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="d-flex gap-2 mb-5">
        <button v-if="!ellenorzott" @click="tesztEllenorzese" class="btn btn-success flex-grow-1 fw-bold fs-5 shadow">
          Kész! Válaszok ellenőrzése
        </button>
        <button v-else @click="tesztInditasa" class="btn btn-primary flex-grow-1 fw-bold fs-5 shadow">
          Újrapróbálkozás
        </button>
        <button @click="tesztInditva = false" class="btn btn-outline-danger">Kilépés</button>
      </div>
    </div>
  </div>
  <div class="vizjel">
    MultiQuiz • 2026 • v1.0 <br> Készítette: Keszthelyi Árpád
  </div>
</template>

<style scoped>
.vizjel {
  position: fixed;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%); /* Pontosan középre igazítja */
  font-size: 0.85rem;
  font-weight: 300;
  color: #6c757d; /* Bootstrap szürke */
  opacity: 0.3; /* Ez teszi halvánnyá */
  letter-spacing: 2px;
  text-transform: uppercase;
  pointer-events: none; /* Átkattintható marad minden, ami alatta van */
  user-select: none;    /* Ne lehessen kijelölni a szöveget */
  z-index: 1000;        /* Legyen minden felett, de a pointer-events miatt nem zavar */
}

/* Ha mobilon zavaró lenne, itt elrejtheted vagy módosíthatod */
@media (max-height: 600px) {
  .vizjel {
    display: none;
  }
}
</style>