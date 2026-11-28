<script setup lang="ts">
import type { VNode } from "vue";

defineProps<{
  label: string;
  labelFor: string;
}>();

defineSlots<{
  input(): VNode;
}>();
</script>

<template>
  <div class="control-row">
    <div>
      <label :for="labelFor">{{ label }}</label>
    </div>
    <div><slot name="input" /></div>
  </div>
</template>
