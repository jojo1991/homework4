<script setup>
import { ref } from 'vue'
const text = ref('')
const amount = ref('')
const emit = defineEmits(['add-transaction'])
function submitForm(e) {
  e.preventDefault()
  emit('add-transaction', { text: text.value, amount: Number(amount.value) })
  text.value = ''
  amount.value = ''
}
</script>

<template>
  <form @submit="submitForm">
    <div class="form-control">
      <label for="text">Text</label>
      <input id="text" type="text" v-model="text" placeholder="Enter text..." />
    </div>
    <div class="form-control">
      <label for="amount">
        Amount <br />
        (negative - expense, positive - income)
      </label>
      <input id="amount" type="number" step="0.01" v-model="amount" placeholder="Enter amount..." />
    </div>
    <button class="btn">Add transaction</button>
  </form>
</template>
