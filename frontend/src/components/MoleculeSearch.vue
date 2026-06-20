<template>
  <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
    <div class="flex items-center justify-between mb-3">
      <h3 class="text-sm font-bold text-slate-400">分子数据库</h3>
      <span class="text-xs text-slate-500">共 {{ store.molecules.length }} 个</span>
    </div>

    <input v-model="query" @input="onSearch" placeholder="搜索分子名/类别/SMILES..." class="w-full bg-slate-900 border border-slate-600 rounded-lg px-3 py-1.5 text-sm mb-4 focus:outline-none focus:border-cyan-500" />

    <div class="space-y-4 mb-4">
      <div class="bg-slate-900 rounded-lg p-3">
        <div class="flex items-center justify-between mb-2">
          <label class="text-xs font-medium text-slate-400">分子量 (MW)</label>
          <div class="flex items-center gap-1">
            <input v-model.number="localMwMin" @change="onMwMinChange" type="number" min="0" max="600" class="w-16 bg-slate-800 border border-slate-600 rounded px-2 py-0.5 text-xs text-right focus:outline-none focus:border-cyan-500" />
            <span class="text-slate-500 text-xs">-</span>
            <input v-model.number="localMwMax" @change="onMwMaxChange" type="number" min="0" max="600" class="w-16 bg-slate-800 border border-slate-600 rounded px-2 py-0.5 text-xs text-right focus:outline-none focus:border-cyan-500" />
          </div>
        </div>
        <div class="flex items-center gap-2">
          <input v-model.number="localMwMin" @input="onMwInput" type="range" min="0" max="600" class="flex-1 h-1.5 bg-slate-700 rounded-lg appearance-none cursor-pointer accent-cyan-500" />
          <input v-model.number="localMwMax" @input="onMwInput" type="range" min="0" max="600" class="flex-1 h-1.5 bg-slate-700 rounded-lg appearance-none cursor-pointer accent-cyan-500" />
        </div>
        <div class="flex justify-between text-xs text-slate-600 mt-1">
          <span>0</span>
          <span>600</span>
        </div>
      </div>

      <div class="bg-slate-900 rounded-lg p-3">
        <div class="flex items-center justify-between mb-2">
          <label class="text-xs font-medium text-slate-400">脂溶性 (logP)</label>
          <div class="flex items-center gap-1">
            <input v-model.number="localLogPMin" @change="onLogPMinChange" type="number" min="-5" max="6" step="0.1" class="w-16 bg-slate-800 border border-slate-600 rounded px-2 py-0.5 text-xs text-right focus:outline-none focus:border-cyan-500" />
            <span class="text-slate-500 text-xs">-</span>
            <input v-model.number="localLogPMax" @change="onLogPMaxChange" type="number" min="-5" max="6" step="0.1" class="w-16 bg-slate-800 border border-slate-600 rounded px-2 py-0.5 text-xs text-right focus:outline-none focus:border-cyan-500" />
          </div>
        </div>
        <div class="flex items-center gap-2">
          <input v-model.number="localLogPMin" @input="onLogPInput" type="range" min="-5" max="6" step="0.1" class="flex-1 h-1.5 bg-slate-700 rounded-lg appearance-none cursor-pointer accent-cyan-500" />
          <input v-model.number="localLogPMax" @input="onLogPInput" type="range" min="-5" max="6" step="0.1" class="flex-1 h-1.5 bg-slate-700 rounded-lg appearance-none cursor-pointer accent-cyan-500" />
        </div>
        <div class="flex justify-between text-xs text-slate-600 mt-1">
          <span>-5</span>
          <span>6</span>
        </div>
      </div>
    </div>

    <div class="flex items-center justify-between mb-3">
      <span class="text-xs text-cyan-400">
        过滤结果: {{ store.filteredMolecules.length }} 个
      </span>
      <button @click="onReset" class="text-xs px-3 py-1 bg-slate-700 hover:bg-slate-600 text-slate-300 rounded transition-colors">
        重置
      </button>
    </div>

    <div class="space-y-1 max-h-64 overflow-y-auto">
      <div v-for="mol in store.filteredMolecules" :key="mol.id" @click="store.selectMolecule(mol)"
        :class="['cursor-pointer p-2 rounded-lg border transition-all', store.currentMolecule?.id === mol.id ? 'border-cyan-500 bg-cyan-900/30' : 'border-slate-700 bg-slate-900 hover:border-slate-500']">
        <div class="flex items-center justify-between">
          <span class="text-sm font-bold text-slate-200">{{ mol.name }}</span>
          <span class="text-xs px-1.5 py-0.5 rounded bg-slate-700 text-slate-400">{{ mol.category }}</span>
        </div>
        <div class="text-xs text-slate-500 mt-1 font-mono">{{ mol.formula }} · MW {{ mol.mw }} · logP {{ mol.logP }}</div>
      </div>
      <div v-if="store.filteredMolecules.length === 0" class="text-center py-4 text-slate-500 text-sm">
        没有匹配的分子
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, watch } from 'vue'
import { useMoleculeStore } from '../store/molecule'

const store = useMoleculeStore()
const query = ref('')

const localMwMin = ref(store.mwMin)
const localMwMax = ref(store.mwMax)
const localLogPMin = ref(store.logPMin)
const localLogPMax = ref(store.logPMax)

function onSearch() {
  store.searchMolecules(query.value)
}

function onMwInput() {
  if (localMwMin.value > localMwMax.value) {
    [localMwMin.value, localMwMax.value] = [localMwMax.value, localMwMin.value]
  }
  store.setMwRange(localMwMin.value, localMwMax.value)
}

function onMwMinChange() {
  localMwMin.value = Math.max(0, Math.min(600, localMwMin.value))
  onMwInput()
}

function onMwMaxChange() {
  localMwMax.value = Math.max(0, Math.min(600, localMwMax.value))
  onMwInput()
}

function onLogPInput() {
  if (localLogPMin.value > localLogPMax.value) {
    [localLogPMin.value, localLogPMax.value] = [localLogPMax.value, localLogPMin.value]
  }
  store.setLogPRange(localLogPMin.value, localLogPMax.value)
}

function onLogPMinChange() {
  localLogPMin.value = Math.max(-5, Math.min(6, localLogPMin.value))
  onLogPInput()
}

function onLogPMaxChange() {
  localLogPMax.value = Math.max(-5, Math.min(6, localLogPMax.value))
  onLogPInput()
}

function onReset() {
  store.resetFilters()
  query.value = ''
  localMwMin.value = store.mwMin
  localMwMax.value = store.mwMax
  localLogPMin.value = store.logPMin
  localLogPMax.value = store.logPMax
}

watch(
  () => [store.mwMin, store.mwMax, store.logPMin, store.logPMax],
  ([mwMin, mwMax, logPMin, logPMax]) => {
    localMwMin.value = mwMin
    localMwMax.value = mwMax
    localLogPMin.value = logPMin
    localLogPMax.value = logPMax
  }
)
</script>
