<script setup lang="ts">
import { useId, type VNode } from "vue";

defineProps<{
  label: string;
}>();

defineSlots<{
  default(props: { id: string }): VNode[];
}>();

const inputId = useId();
</script>

<template>
  <div class="control-row">
    <div>
      <label :for="inputId">{{ label }}</label>
    </div>
    <div><slot :id="inputId" /></div>
  </div>
</template>
