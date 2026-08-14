<template>
  <img
    :src="`/app-icons/${name}.svg`"
    :alt="label || ''"
    class="app-icon"
    :class="sizeClass"
    :aria-hidden="label ? undefined : true"
  />
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(
  defineProps<{
    name: string
    size?: 'sm' | 'md' | 'lg'
    label?: string
  }>(),
  { size: 'md', label: '' },
)

const sizeClass = computed(() => `app-icon--${props.size}`)
</script>

<style scoped>
.app-icon {
  display: block;
  flex: 0 0 auto;
  object-fit: contain;
}

.app-icon--sm {
  width: 18px;
  height: 18px;
}

.app-icon--md {
  width: 22px;
  height: 22px;
}

.app-icon--lg {
  width: 30px;
  height: 30px;
}
</style>
