<script setup>
defineProps({ vaccinated: { type: Boolean, required: true } })
</script>
<template>
  <span class="status-badge" :class="{ 'status-badge_vaccinated': vaccinated }"><slot></slot></span>
</template>
<style lang="scss" scoped>
@use '../assets/scss/variables' as *;
.status-badge { background: $color-pending; padding: 4px 8px; border-radius: 6px; margin-bottom: 8px; }
.status-badge_vaccinated { background: $color-done; }
</style>
