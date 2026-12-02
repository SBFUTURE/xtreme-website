<template>
  <section class="mx-auto w-full max-w-6xl min-w-0 p-3 sm:p-6">
    <header class="mb-6">
      <h2 class="text-2xl font-heading font-bold text-xtreme-yellow sm:text-3xl">Kampioenschappen</h2>
      <p class="mt-1 max-w-2xl text-sm text-frost-white/80">
        Selecteer een kampioenschap en filter op discipline of categorie voor een eenvoudig overzicht.
      </p>
    </header>

    <div class="min-w-0 rounded-xl border border-xtreme-yellow/10 bg-xtreme-black/60 p-4 shadow-lg sm:p-6">
      <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
        <div class="min-w-0 sm:col-span-2 lg:col-span-1">
          <label for="tournament-filter" class="mb-1 block text-sm text-frost-white/80">Kampioenschap</label>
          <select id="tournament-filter" v-model="selectedTournamentId" class="tournament-filter">
            <option value="all">Alle kampioenschappen</option>
            <option v-for="t in tournamentsList" :key="t.id" :value="t.id">{{ t.name }} — {{ formatDate(t.date) }}</option>
          </select>
        </div>

        <div class="min-w-0">
          <label for="discipline-filter" class="mb-1 block text-sm text-frost-white/80">Discipline</label>
          <select id="discipline-filter" v-model="disciplineFilter" class="tournament-filter">
            <option v-for="d in availableDisciplines" :key="d" :value="d">{{ d }}</option>
          </select>
        </div>

        <div class="min-w-0">
          <label for="category-filter" class="mb-1 block text-sm text-frost-white/80">Categorie</label>
          <select id="category-filter" v-model="categoryFilter" class="tournament-filter">
            <option v-for="c in availableCategories" :key="c" :value="c">{{ c }}</option>
          </select>
        </div>
      </div>

      <div class="mt-6">
        <h3 class="mb-4 text-lg font-semibold text-frost-white sm:text-xl">
          {{ selectedTournament ? selectedTournament.name : 'Klassement van alle kampioenschappen' }}
        </h3>

        <div class="overflow-hidden rounded-lg border border-xtreme-yellow/10">
          <table class="tournament-table w-full text-left text-sm">
            <colgroup>
              <col class="place-column" />
              <col class="discipline-column hide-on-small" />
              <col class="category-column hide-on-small" />
              <col class="participant-column" />
              <col class="score-column" />
            </colgroup>
            <thead class="bg-xtreme-dark/80">
              <tr class="border-b border-xtreme-yellow/10 text-frost-white/80">
                <th scope="col" class="numeric-column px-3 py-3 font-semibold text-xtreme-yellow">Plaats</th>
                <th scope="col" class="hide-on-small px-3 py-3">Discipline</th>
                <th scope="col" class="hide-on-small px-3 py-3">Categorie</th>
                <th scope="col" class="px-3 py-3">Deelnemer</th>
                <th scope="col" class="numeric-column px-3 py-3 font-semibold text-xtreme-yellow">Score</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="row in tournamentRows"
                :key="row.disciplineName + '-' + row.categoryName + '-' + row.participantName"
                :class="[
                  'border-b border-xtreme-yellow/6 last:border-b-0',
                  row.place === 1 ? 'bg-xtreme-yellow/15' : row.place === 2 ? 'bg-slate-600/40' : row.place === 3 ? 'bg-slate-600/25' : '',
                ]"
              >
                <td class="numeric-column px-3 py-3 align-top font-semibold text-frost-white">{{ row.place }}</td>
                <td class="hide-on-small px-3 py-3 align-top text-frost-white">{{ row.disciplineName }}</td>
                <td class="hide-on-small px-3 py-3 align-top text-frost-white/80">{{ row.categoryName }}</td>
                <td class="break-words px-3 py-3 align-top text-frost-white">{{ row.participantName }}</td>
                <td class="numeric-column px-3 py-3 align-top font-semibold" :class="row.place <= 3 ? 'text-xtreme-yellow' : 'text-frost-white'">
                  {{ displayScore(row.score) }}
                </td>
              </tr>
              <tr v-if="tournamentRows.length === 0">
                <td colspan="3" class="small-table-empty px-4 py-6 text-center text-frost-white/80">Geen resultaten gevonden voor de geselecteerde filters.</td>
                <td colspan="5" class="large-table-empty px-4 py-6 text-center text-frost-white/80">Geen resultaten gevonden voor de geselecteerde filters.</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import tournaments from '@/assets/tournaments.json'
import { ref, computed, watch } from 'vue'

const tournamentsList = computed(() => tournaments || [])

const selectedTournamentId = ref('all')
const disciplineFilter = ref('')
const categoryFilter = ref('')

const sortedTournaments = computed(() => {
  return [...tournamentsList.value].sort((a, b) => new Date(a.date) - new Date(b.date))
})

const selectedTournament = computed(() => {
  if (selectedTournamentId.value === 'all') return null
  return tournamentsList.value.find(t => t.id === selectedTournamentId.value) || null
})

const selectedTournaments = computed(() => {
  return selectedTournament.value ? [selectedTournament.value] : sortedTournaments.value
})

const formatDate = (d) => {
  try {
    const dt = new Date(d)
    return dt.toLocaleDateString('nl-BE', { year: 'numeric', month: 'long', day: 'numeric' })
  } catch (e) {
    return d
  }
}

// removed availableDisciplines: discipline filtering not applicable

const availableCategories = computed(() => {
  const set = new Set()
  selectedTournaments.value.forEach(t => t.disciplines.forEach(d => Object.keys(d.categories).forEach(c => set.add(c))))
  return Array.from(set)
})

// auto-select first available category name if empty/invalid
watch(availableCategories, (newVal) => {
  if (!newVal || newVal.length === 0) {
    categoryFilter.value = ''
    return
  }
  if (!categoryFilter.value || !newVal.includes(categoryFilter.value)) {
    categoryFilter.value = newVal[0]
  }
}, { immediate: true })

const availableDisciplines = computed(() => {
  const set = new Set()
  selectedTournaments.value.forEach(t => t.disciplines.forEach(d => set.add(d.name)))
  return Array.from(set)
})

// when the available disciplines change, ensure disciplineFilter is set to a valid value
watch(availableDisciplines, (newVal) => {
  if (!newVal || newVal.length === 0) {
    disciplineFilter.value = ''
    return
  }
  // Always ensure a valid discipline is selected (no empty option)
  if (!disciplineFilter.value || !newVal.includes(disciplineFilter.value)) {
    disciplineFilter.value = newVal[0]
  }
}, { immediate: true })

// When switching between 'all' and a specific tournament, adjust disciplineFilter
watch(selectedTournamentId, (val) => {
  const avail = availableDisciplines.value
  if (avail && avail.length > 0 && !avail.includes(disciplineFilter.value)) {
    disciplineFilter.value = avail[0]
  }
})

const tournamentRows = computed(() => {
  const includeDiscipline = (name) => {
    // only include the selected discipline
    if (!disciplineFilter.value) return true
    return name === disciplineFilter.value
  }
  const includeCategory = (name) => categoryFilter.value ? name === categoryFilter.value : true

  // When viewing ALL championships: aggregate participant scores across tournaments per discipline+category
  if (selectedTournamentId.value === 'all') {
    const groups = {} // key -> { disciplineName, categoryName, participants: { name: score } }

    selectedTournaments.value.forEach(tournament => {
      tournament.disciplines
        .filter(d => includeDiscipline(d.name))
        .forEach(discipline => {
          Object.entries(discipline.categories)
            .filter(([categoryName]) => includeCategory(categoryName))
            .forEach(([categoryName, categoryData]) => {
              const results = Array.isArray(categoryData.results) ? categoryData.results : []
              const groupKey = `${discipline.name}||${categoryName}`
              if (!groups[groupKey]) groups[groupKey] = { disciplineName: discipline.name, categoryName, participants: {} }
              results.forEach(r => {
                const score = Number(r.score) || 0
                groups[groupKey].participants[r.name] = (groups[groupKey].participants[r.name] || 0) + score
              })
            })
        })
    })

    const final = []
    Object.values(groups).forEach(group => {
      const participants = Object.entries(group.participants).map(([name, score]) => ({ participantName: name, score }))
      participants.sort((a, b) => b.score - a.score)
      participants.forEach((p, idx) => {
        final.push({
          disciplineName: group.disciplineName,
          categoryName: group.categoryName,
          participantName: p.participantName,
          score: p.score,
          place: idx + 1,
        })
      })
    })
    return final
  }

  // When a specific tournament is selected: rank participants within that tournament per discipline+category
  const tournament = selectedTournaments.value[0]
  if (!tournament) return []

  const final = []
  tournament.disciplines
    .filter(d => includeDiscipline(d.name))
    .forEach(discipline => {
      Object.entries(discipline.categories)
        .filter(([categoryName]) => includeCategory(categoryName))
        .forEach(([categoryName, categoryData]) => {
          const results = Array.isArray(categoryData.results) ? categoryData.results : []
          const sorted = results.map(r => ({ participantName: r.name, score: Number(r.score) || 0 })).sort((a, b) => b.score - a.score)
          sorted.forEach((p, idx) => {
            final.push({
              disciplineName: discipline.name,
              categoryName,
              participantName: p.participantName,
              score: p.score,
              place: idx + 1,
            })
          })
        })
    })

  return final
})

const displayScore = (score) => {
  return score === undefined || score === null ? '-' : score
}
</script>

<style scoped>
.tournament-filter {
  width: 100%;
  min-width: 0;
  min-height: 2.75rem;
  border: 1px solid rgba(255, 237, 78, 0.18);
  border-radius: 0.5rem;
  background-color: #111827;
  padding: 0.625rem 2.75rem 0.625rem 0.75rem;
  color: #fff;
  font: inherit;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 20 20' fill='none'%3E%3Cpath d='m5 7.5 5 5 5-5' stroke='%23FFED4E' stroke-width='1.8' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 0.875rem center;
  background-size: 1rem;
  cursor: pointer;
}

.tournament-filter:focus-visible {
  outline: 2px solid #ffed4e;
  outline-offset: 2px;
}

.tournament-table {
  table-layout: fixed;
}

.place-column {
  width: 18%;
}

.discipline-column,
.category-column {
  width: 20%;
}

.participant-column {
  width: 64%;
}

.score-column {
  width: 18%;
}

.numeric-column {
  text-align: center;
}

.hide-on-small,
.large-table-empty {
  display: none;
}

@media (min-width: 900px) {
  .hide-on-small {
    display: table-cell;
  }

  col.hide-on-small {
    display: table-column;
  }

  .place-column { width: 14%; }
  .discipline-column { width: 20%; }
  .category-column { width: 20%; }
  .participant-column { width: 30%; }
  .score-column { width: 16%; }

  .small-table-empty {
    display: none;
  }

  .large-table-empty {
    display: table-cell;
  }
}
</style>
