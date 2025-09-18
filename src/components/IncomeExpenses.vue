<script setup>
defineProps({
  income: { type: Number, required: true },
  expense: { type: Number, required: true }
})
</script>

<template>
  <div class="inc-exp-container">
    <div>
      <h4>Income</h4>
      <p class="money plus">+${{ income.toFixed(2) }}</p>
    </div>
    <div>
      <h4>Expense</h4>
      <p class="money minus">-${{ Math.abs(expense).toFixed(2) }}</p>
    </div>
  </div>
</template>
