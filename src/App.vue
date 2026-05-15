<script setup>
import Graph from './Graph.vue'
import List from './List.vue'
import Button from './Button.vue'
import Popup from './Popup.vue'
import { ref, computed, watch, onMounted } from 'vue'
import { Capacitor } from '@capacitor/core'
import { LocalNotifications } from '@capacitor/local-notifications'

// Load from localStorage on startup, fall back to empty object
const expenses = ref(JSON.parse(localStorage.getItem('expenses') || '{}'))

// Save to localStorage whenever expenses changes
watch(expenses, (newVal) => {
  localStorage.setItem('expenses', JSON.stringify(newVal))
}, { deep: true })

// Budget popup state
const showBudgetPopup = ref(false)
const budgetThresholds = ref(JSON.parse(localStorage.getItem('budgetThresholds') || '{}'))

// Function on bell to open popup
function openPopup() {
  showBudgetPopup.value = true
}

// Function to close budget popup, emitted by Popup
function closeBudgetPopup() {
  showBudgetPopup.value = false;
}

// Handle save event emitted from Popup
function handleBudgetSave({ range, amount }) {
  // If the amount received is null or 0, delete it from the dictionary
  if (amount === null || amount === 0) {
    delete budgetThresholds.value[range]
  }
  // Otherwise set the value
  else {
    budgetThresholds.value[range] = amount
  }
  // Update in local storage
  localStorage.setItem('budgetThresholds', JSON.stringify(budgetThresholds.value))
}

// Reactive variable to hold the selected date for the list, default to today's date
const selectedDate = ref(new Date().toLocaleDateString('en-CA'))

// Reactive variable to hold the selected time range for the graph, default to "today"
const timeRange = ref('today')

// Determine the current day's expense list from the dict
const currentExpenses = computed(() => expenses.value[selectedDate.value] || [])

// Reusable function to get total spending for a given time range, used for checking against budget thresholds
function getTotalForRange(range) {
  const startDate = new Date()
  const days = { daily: 0, weekly: 7, monthly: 30, yearly: 365 } // Use daily/weekly/etc for the popup selects
  // Set start date the number of days prior based on given range
  startDate.setDate(startDate.getDate() - days[range])
  startDate.setHours(0, 0, 0, 0)  // set back to start of day
  // Return total calculated from filtered entries that occur after the start date
  return Object.entries(expenses.value)
    .filter(([dateKey]) => new Date(dateKey + 'T00:00:00') >= startDate)
    .flatMap(([, entries]) => entries)
    .filter(e => e.isSaved && e.amount > 0)
    .reduce((sum, e) => sum + Number(e.amount), 0)
}

// Computed expenses for the selected graph time range to send to Graph
const expensesRange = computed(() => {
  const startDate = new Date()
  const days = { today: 0, this_week: 7, this_month: 30, this_year: 365 } // Use today/this_week/etc for the graph selects
  startDate.setDate(startDate.getDate() - days[timeRange.value])
  startDate.setHours(0, 0, 0, 0)  // set back to start of day
  // Return the entries that have occured since the startDate
  return Object.entries(expenses.value)
    .filter(([dateKey]) => new Date(dateKey + 'T00:00:00') >= startDate)
    .flatMap(([, entries]) => entries)
})

// Add a new empty expense row under the selected date
function addExpense() {
  const date = selectedDate.value // Date input
  // If no key in expenses for this date yet, create a new one
  if (!expenses.value[date]) expenses.value[date] = []
  expenses.value[date].push({ id: Date.now(), name: '', amount: '', category: '', isSaved: false })
}

// Delete an expense from the selected date's list
function deleteExpense(entry) {
  const date = selectedDate.value
  expenses.value[date] = expenses.value[date].filter(e => e.id !== entry.id) // Filter out the id of this entry
}

// Find and replace the updated entry, mark as saved, check all thresholds if theyve been surpassed
async function updateExpense(updatedEntry) {
  const date = selectedDate.value
  // Find the index of this entry and update the stored entry, mark as saved
  const i = expenses.value[date].findIndex(e => e.id === updatedEntry.id)
  if (i !== -1) expenses.value[date][i] = { ...updatedEntry, isSaved: true }

  // Only check thresholds if editing today's expenses
  const today = new Date().toLocaleDateString('en-CA')
  if (date !== today) return

  // Check if exceed budget. Only want to run on iOS not web, local notification
  if (Capacitor.isNativePlatform()) {
    // Check each threshold, if saved
    for (const [range, threshold] of Object.entries(budgetThresholds.value)) {
      // Call getTotalForRange for given range to sum up the total spending in that time range
      const total = getTotalForRange(range)
      // If at or over threshold, send local notification popup alerting of spending over limit
      if (total >= threshold) {
        await LocalNotifications.schedule({
          notifications: [{
            title: '⚠️ Budget Alert ⚠️',
            body: `You've exceeded your $${threshold} ${range} budget. Your total is $${total.toFixed(2)} for this period`,
            id: ['daily', 'weekly', 'monthly', 'yearly'].indexOf(range),
            schedule: { at: new Date(Date.now() + 250) } // Small delay for notification to popup
          }]
        })
      }
    }
  }
}

// Mark an entry as editable
function editExpense(entry) {
  const date = selectedDate.value
  // Get the index for the entry in entries with the key of date
  const i = expenses.value[date].findIndex(e => e.id === entry.id)
  // Make sure i is not -1, change the isSaved to false to make editable
  if (i !== -1) expenses.value[date][i].isSaved = false
}

// Wait for app to load, if on iOS, request permission for notifications and listener for local notifications 
onMounted(async () => {
  if (Capacitor.isNativePlatform()) {
    await LocalNotifications.requestPermissions()
    await LocalNotifications.addListener('localNotificationReceived', (notification) => {
      alert(`${notification.title}\n${notification.body}`)
    })
  }
})
</script>

<template>
  <div class="app">
    <div class="graph-area">
      <Button buttonType="Bell" @click="openPopup" />
      <div class="select-area">
        <select v-model="timeRange">
          <option value="today">Today</option>
          <option value="this_week">Past Week</option>
          <option value="this_month">Past Month</option>
          <option value="this_year">Past Year</option>
        </select>
      </div>
      <Graph class="graph-display"
        :expenses="expensesRange"
      />
    </div>
    <Popup
      v-if="showBudgetPopup"
      :budgetThresholds="budgetThresholds"
      @close="closeBudgetPopup"
      @save="handleBudgetSave"
    />
    <div class="list-area">
      <div>
        <h2 class="date-label">Expenses for: </h2>
        <input type="date" v-model="selectedDate" />
      </div>
      <!-- Button to add a new expense -->
      <Button buttonType="Add" @click="addExpense" />
      <List class="list"
        :expenses="currentExpenses"
        @update="updateExpense"
        @delete="deleteExpense"
        @edit="editExpense"
      />
    </div>
  </div>
</template>


<style scoped>

.app {
  display: grid;
  color: white;
  grid-template-areas:
    "graph-area"
    "list-area";
  grid-template-rows: 45% 55%;
  height: 100%;
  min-width: 100%;
  overflow: hidden;
}

.graph-area {
  grid-area: graph-area;
  display: grid;
  grid-template-areas:
    "select-area"
    "graph-display";
  grid-template-rows: auto 1fr;
  justify-items: center;
  align-items: center;
  padding: 20px;
  min-height: 0;      
  overflow: hidden; 
  position: relative;
}

.list-area {
  grid-area: list-area;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 10px;
  overflow: hidden;
  min-height: 0;
  gap: 6px;
  box-sizing: border-box;
}

.select-area {
  grid-area: select-area;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1px;
  width: 100%;
}

.graph-display {
  grid-area: graph-display;
  text-align: center;
}

.date-label {
  margin: 0px;
  padding: 0px;
  display:inline;
}

.list {
  flex: 1;
  width: 100%;
  min-height: 0;
  overflow: hidden;
}

select {
  text-align: center;
  text-align-last: center;
  border-radius: 999px;
  padding: 2px 10px;
  border: 1px solid white;
  background: transparent;
  color: white;
  height: 30px;
  -webkit-appearance: none;
}

input[type="date"] {
  border-radius: 999px;
  border: 1px solid white;
  background: transparent;
  color: white;
  text-align: center;
  text-align-last: center;
  width: auto;
  padding: 0px 10px;
  height:30px;
  font-size:14px;
  -webkit-appearance: none;
}

.list-area > Button {
  margin-bottom: 5px;
}
</style>
