<script setup lang="ts">
import { computed, ref } from 'vue'
import type { Component } from 'vue'
import OnePage from './components/WelcomeExample.vue'
import TwoPage from './components/ProductExample.vue'
import ThreePage from './components/FinishExample.vue'

type ExampleItem = {
  label: string
  key: string
  component: Component
}

const examples: ExampleItem[] = [
  { label: 'A', key: 'a', component: OnePage },
  { label: 'B', key: 'b', component: TwoPage },
  { label: 'C', key: 'c', component: ThreePage },
]

const currentKey = ref('a')
const currentExample = computed(
  () => examples.find((item) => item.key === currentKey.value) ?? examples[0],
)
</script>

<template>
  <main class="app">
    <div class="toolbar">
      <button
        v-for="item in examples"
        :key="item.key"
        :class="['btn', { active: currentKey === item.key }]"
        @click="currentKey = item.key"
      >
        {{ item.label }}
      </button>
    </div>

    <Transition name="fade" mode="out-in">
      <KeepAlive>
        <component :is="currentExample.component" :key="currentExample.key" />
      </KeepAlive>
    </Transition>
  </main>
</template>

<style scoped>
.app {
  width: min(520px, 100%);
  margin: 0 auto;
  padding: 40px 16px;
}

.toolbar {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
}

.btn {
  border: 1px solid #d0d7de;
  background: #fff;
  border-radius: 8px;
  padding: 8px 14px;
  cursor: pointer;
}

.btn.active {
  background: #111827;
  color: #fff;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(8px);
}
</style>
