<script setup lang="ts">
import ControlRow from "./ControlRow.vue";
</script>

<template>
  <ControlRow label="Shiny preview" #default="{ id }">
    <input type="checkbox" :id="id" />
  </ControlRow>
</template>
