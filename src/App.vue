<template>
  <div class="page">
    <header class="header">
      <div class="container header__inner">
        <strong>ТРПО · Практическая работа №12 (Vue 3 Options API)</strong>
        <span>Показано: {{ filteredItems.length }} из {{ items.length }}</span>
      </div>
    </header>

    <main class="container">
      <section class="panel">
        <FilterPanel
          :filters="filters"
          :current-filter="currentFilter"
          @change-filter="setFilter"
        />

        <div class="state-switcher">
          <span>Состояния из ui_states.json:</span>
          <button
            v-for="st in uiStates"
            :key="st.state"
            type="button"
            class="btn-mini"
            @click="applyUiState(st)"
          >
            {{ st.state }}
          </button>
        </div>
      </section>

      <section class="panel">
        <form class="add-form" @submit.prevent="addItem">
          <div class="field">
            <input
              v-model.trim="newTitle"
              type="text"
              placeholder="Название новой задачи..."
            />
            <span v-if="formError" class="field-error">{{ formError }}</span>
          </div>
          <select v-model="newStatus">
            <option value="new">Новые</option>
            <option value="doing">В работе</option>
            <option value="done">Готово</option>
          </select>
          <select v-model.number="newPriority">
            <option :value="1">Приоритет 1</option>
            <option :value="2">Приоритет 2</option>
            <option :value="3">Приоритет 3</option>
          </select>
          <button type="submit" class="btn-primary">Добавить</button>
        </form>
      </section>

      <div v-if="loading" class="state-box">Загрузка данных каталога...</div>
      <div v-else-if="error" class="state-box state-box--error">Ошибка: {{ error }}</div>
      <div v-else-if="filteredItems.length === 0" class="state-box">
        Список задач пуст. Измените фильтр или добавьте новую запись.
      </div>
      <ItemList
        v-else
        :items="filteredItems"
        @remove="removeItem"
        @toggle-status="toggleStatus"
      />
    </main>
  </div>
</template>

<script>
import initialItems from './data/items.json'
import initialFilters from './data/filters.json'
import uiStatesData from './data/ui_states.json'
import FilterPanel from './components/FilterPanel.vue'
import ItemList from './components/ItemList.vue'

export default {
  name: 'App',
  components: { FilterPanel, ItemList },
  data() {
    return {
      items: [],
      filters: initialFilters,
      uiStates: uiStatesData,
      currentFilter: 'all',
      loading: true,
      error: '',
      newTitle: '',
      newStatus: 'new',
      newPriority: 1,
      formError: ''
    }
  },
  computed: {
    filteredItems() {
      if (this.currentFilter === 'all') {
        return this.items
      }
      return this.items.filter(item => item.status === this.currentFilter)
    }
  },
  mounted() {
    this.loadInitialData()
  },
  methods: {
    loadInitialData() {
      this.loading = false
      this.error = ''
      this.items = initialItems.map(item => ({ ...item }))
    },
    setFilter(filterId) {
      this.currentFilter = filterId
    },
    addItem() {
      if (!this.newTitle || this.newTitle.length < 3) {
        this.formError = 'Введите название задачи (минимум 3 символа).'
        return
      }
      this.formError = ''
      const nextId = this.items.length > 0 ? Math.max(...this.items.map(i => i.id)) + 1 : 1
      this.items.unshift({
        id: nextId,
        title: this.newTitle,
        status: this.newStatus,
        priority: this.newPriority
      })
      this.newTitle = ''
    },
    removeItem(id) {
      this.items = this.items.filter(item => item.id !== id)
    },
    toggleStatus(id) {
      const order = ['new', 'doing', 'done']
      const target = this.items.find(item => item.id === id)
      if (target) {
        const nextIndex = (order.indexOf(target.status) + 1) % order.length
        target.status = order[nextIndex]
      }
    },
    applyUiState(st) {
      if (st.state === 'loading') {
        this.loading = true
        this.error = ''
      } else if (st.state === 'error') {
        this.loading = false
        this.error = st.message || 'Ошибка загрузки'
      } else if (st.state === 'empty') {
        this.loading = false
        this.error = ''
        this.items = []
      } else {
        this.loadInitialData()
      }
    }
  }
}
</script>

<style>
*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, -apple-system, sans-serif; background: #f5f7fb; color: #1f2937; }
.container { max-width: 1100px; margin: 0 auto; padding: 20px 16px; }
.header { background: #111827; color: #fff; }
.header__inner { display: flex; justify-content: space-between; align-items: center; }
.panel { background: #fff; border: 1px solid #e5e7eb; border-radius: 12px; padding: 16px; margin-bottom: 16px; display: flex; flex-wrap: wrap; gap: 12px; justify-content: space-between; align-items: center; }
.filters, .state-switcher { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
.filter-btn, .btn-mini, .btn-secondary, .btn-danger, .btn-primary { padding: 8px 14px; border-radius: 8px; border: 1px solid #d1d5db; background: #fff; cursor: pointer; font: inherit; }
.filter-btn.active, .btn-primary { background: #315efb; color: #fff; border-color: #315efb; }
.btn-danger { color: #dc2626; border-color: #fecaca; }
.btn-mini { padding: 4px 10px; font-size: 13px; }
.add-form { display: flex; flex-wrap: wrap; gap: 10px; width: 100%; align-items: flex-start; }
.field { flex: 1 1 240px; display: flex; flex-direction: column; }
input, select { padding: 8px 12px; border: 1px solid #d1d5db; border-radius: 8px; font: inherit; }
.field-error { color: #dc2626; font-size: 13px; margin-top: 4px; }
.grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); gap: 16px; }
.card { background: #fff; border: 1px solid #e5e7eb; border-radius: 12px; padding: 16px; display: flex; flex-direction: column; justify-content: space-between; }
.card__top { display: flex; justify-content: space-between; font-size: 13px; margin-bottom: 8px; }
.badge { background: #eef2ff; color: #315efb; padding: 2px 8px; border-radius: 99px; font-weight: 600; }
.card__actions { display: flex; gap: 8px; margin-top: 12px; }
.state-box { background: #fff; border: 1px solid #e5e7eb; border-radius: 12px; padding: 32px; text-align: center; }
.state-box--error { border-color: #fecaca; color: #b91c1c; background: #fef2f2; }
</style>
