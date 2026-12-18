<template>
  <div class="filters">
    <button
      v-for="f in filters"
      :key="f.id"
      type="button"
      :class="['filter-btn', { active: currentFilter === f.id }]"
      @click="$emit('change-filter', f.id)"
    >
      {{ f.title }}
    </button>
  </div>
</template>

<script>
export default {
  name: 'FilterPanel',
  props: {
    filters: {
      type: Array,
      required: true
    },
    currentFilter: {
      type: String,
      required: true
    }
  },
  emits: ['change-filter']
}
</script>
