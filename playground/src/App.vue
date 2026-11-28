<script setup lang="ts">
import ControlRow from "../../src/ControlRow.vue";
</script>

<template>
  <ControlRow label="Shiny preview" labelFor="shiny">
    <template #input><input type="checkbox" id="shiny" /></template>
  </ControlRow>
</template>
