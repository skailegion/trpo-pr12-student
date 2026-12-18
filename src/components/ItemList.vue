<template>
  <div class="grid">
    <ItemCard
      v-for="item in items"
      :key="item.id"
      :item="item"
      @remove="$emit('remove', $event)"
      @toggle-status="$emit('toggle-status', $event)"
    />
  </div>
</template>

<script>
import ItemCard from './ItemCard.vue'

export default {
  name: 'ItemList',
  components: { ItemCard },
  props: {
    items: {
      type: Array,
      required: true
    }
  },
  emits: ['remove', 'toggle-status']
}
</script>
