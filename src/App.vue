<script setup>
import { ref, computed } from 'vue'
import Balance from './components/Balance.vue'
import IncomeExpenses from './components/IncomeExpenses.vue'
import TransactionList from './components/TransactionList.vue'
import AddTransaction from './components/AddTransaction.vue'

const transactions = ref([])

const balance = computed(() =>
  transactions.value.reduce((acc, t) => acc + t.amount, 0)
)
const income = computed(() =>
  transactions.value.filter(t => t.amount > 0).reduce((a, t) => a + t.amount, 0)
)
const expense = computed(() =>
  transactions.value.filter(t => t.amount < 0).reduce((a, t) => a + t.amount, 0)
)

function addTransaction({ text, amount }) {
  const id = Date.now()
  const cleanText = String(text || '').trim()
  const num = Number(amount)
  if (!cleanText || isNaN(num) || num === 0) return
  transactions.value.unshift({ id, text: cleanText, amount: num })
}

function deleteTransaction(id) {
  transactions.value = transactions.value.filter(t => t.id !== id)
}
</script>

<template>
  <div class="container">
    <h1>Expense Tracker</h1>

    <Balance :balance="balance" />
    <IncomeExpenses :income="income" :expense="expense" />

    <h3>History</h3>
    <TransactionList
      :transactions="transactions"
      @delete-transaction="deleteTransaction"
    />

    <h3>Add new transaction</h3>
    <AddTransaction @add-transaction="addTransaction" />
  </div>
</template>
