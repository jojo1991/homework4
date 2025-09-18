<script setup>
const props = defineProps({ tx: { type: Object, required: true } })
const emit = defineEmits(['delete'])
function remove() { emit('delete', props.tx.id) }
</script>

<template>
  <li :class="tx.amount < 0 ? 'minus' : 'plus'">
    {{ tx.text }}
    <span>{{ tx.amount < 0 ? '-' : '+' }}${{ Math.abs(tx.amount).toFixed(2) }}</span>
    <button class="delete-btn" @click="remove">x</button>
  </li>
</template>
