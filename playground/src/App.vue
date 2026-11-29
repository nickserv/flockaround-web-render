<script setup lang="ts">
import ControlRow from "../../src/ControlRow.vue";
</script>

<template>
  <ControlRow label="Shiny preview">
    <template #input="{ id }"><input type="checkbox" :id="id" /></template>
  </ControlRow>
</template>
