<script setup>
import PetCard from './PetCard.vue'
defineProps({ items: Array, favorites: Array })
const emit = defineEmits(['toggle-favorite', 'open-adoption-form', 'reset'])
</script>
<template>
  <div v-if="items.length > 0" class="pet-grid category__grid">
    <PetCard v-for="pet in items" :key="pet.id" v-bind="pet" :favorite="favorites.includes(pet.id)" @toggle-favorite="emit('toggle-favorite', $event)" @open-adoption-form="emit('open-adoption-form', $event)" />
  </div>
  <div v-else><p>По вашему запросу ничего не найдено</p><button class="button button_secondary" @click="emit('reset')">Сбросить фильтры</button></div>
</template>
