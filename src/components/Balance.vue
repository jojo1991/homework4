<script setup>
defineProps({ balance: { type: Number, required: true } })
</script>

<template>
  <h4>Your Balance</h4>
  <h1>${{ balance.toFixed(2) }}</h1>
</template>
