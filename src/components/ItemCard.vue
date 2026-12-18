<template>
  <article class="card">
    <div class="card__top">
      <span class="badge">{{ statusLabel }}</span>
      <span class="priority">Приоритет: {{ item.priority }}</span>
    </div>
    <h3>{{ item.title }}</h3>
    <div class="card__actions">
      <button type="button" class="btn-secondary" @click="$emit('toggle-status', item.id)">
        Сменить статус
      </button>
      <button type="button" class="btn-danger" @click="$emit('remove', item.id)">
        Удалить
      </button>
    </div>
  </article>
</template>

<script>
export default {
  name: 'ItemCard',
  props: {
    item: {
      type: Object,
      required: true
    }
  },
  emits: ['remove', 'toggle-status'],
  computed: {
    statusLabel() {
      const map = { new: 'Новая', doing: 'В работе', done: 'Готово' }
      return map[this.item.status] || this.item.status
    }
  }
}
</script>
