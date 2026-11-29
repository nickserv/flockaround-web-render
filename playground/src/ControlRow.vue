<script lang="ts">
let nextControlRowId = 0;
</script>

<script setup lang="ts">
import { type VNode } from "vue";

defineProps<{
  label: string;
}>();

defineSlots<{
  default(props: { id: string }): VNode[];
}>();

const inputId = `control-row-input-${nextControlRowId++}`;
</script>

<template>
  <div class="control-row">
    <div>
      <label :for="inputId">{{ label }}</label>
    </div>
    <div><slot :id="inputId" /></div>
  </div>
</template>
