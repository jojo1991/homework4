<script setup>
import TransactionItem from './TransactionItem.vue'
defineProps({ transactions: { type: Array, required: true } })
const emit = defineEmits(['delete-transaction'])
function onDelete(id) { emit('delete-transaction', id) }
</script>

<template>
  <ul class="list">
    <TransactionItem
      v-for="t in transactions"
      :key="t.id"
      :tx="t"
      @delete="onDelete"
    />
  </ul>
</template>
