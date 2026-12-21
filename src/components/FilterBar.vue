<script setup>
import { computed } from 'vue'
const props = defineProps({ modelValue: Object })
const emit = defineEmits(['update:modelValue', 'reset'])
function field(key) {
  return computed({ get: () => props.modelValue[key], set: value => emit('update:modelValue', { ...props.modelValue, [key]: value }) })
}
const search = field('search'), species = field('species'), gender = field('gender'), ready = field('ready'), sort = field('sort')
</script>
<template>
  <div class="form">
    <label>Поиск по кличке <input class="form__input" v-model.trim="search" placeholder="Кличка"></label>
    <label>Вид <select class="form__select" v-model="species"><option value="">Все</option><option>кошка</option><option>собака</option></select></label>
    <label>Пол <select class="form__select" v-model="gender"><option value="">Все</option><option>женский</option><option>мужской</option></select></label>
    <label>Возраст <select class="form__select" v-model="sort"><option value="">Без сортировки</option><option value="asc">Сначала младшие</option><option value="desc">Сначала старшие</option></select></label>
    <label><input type="checkbox" v-model="ready"> Привит и готов к переезду</label>
    <button class="button button_secondary" @click="emit('reset')">Сбросить фильтры</button>
  </div>
</template>
