<script setup>
import Button from './Button.vue'
import { ref, watch } from 'vue'

// Takes the stored budget thresholds from local storage as prop
const { budgetThresholds } = defineProps(['budgetThresholds'])

// Emits up close popup and save thresholds
const emit = defineEmits(['close', 'save'])

// Budget state variables
const popupTimeRange = ref('daily') // Default open with daily 
const popupAmount = ref(budgetThresholds[popupTimeRange.value] || '') // Fill amount input val for that timerange or nothing if none saved
const saveConfirmed = ref(false) // Boolean to allow for the saved button to swap on and off in the 1.5 second timer

// Update amount when time range changes inside popup
watch(popupTimeRange, (newRange) => {
  popupAmount.value = budgetThresholds[newRange] || '' // Fill amount input val for that timerange or nothing if none saved
})

// Function to save an update to budget threshold
function saveBudgetThreshold() {
  const amount = Number(popupAmount.value) // extract amount from the input field
  emit('save', { range: popupTimeRange.value, amount: popupAmount.value ? amount : null }) // Emit the range and value saved
  // Flash saved version of the save button so user can confirm it worked
  saveConfirmed.value = true
  setTimeout(() => saveConfirmed.value = false, 1500)
}

// Function to close the popup
function close() {
  emit('close')
}
</script>

<template>
  <div class="popup-overlay" @click.self="close">
    <div class="popup">
      <h3>Set Budget Alert</h3>
      <select v-model="popupTimeRange">
        <option value="daily">Daily</option>
        <option value="weekly">Weekly</option>
        <option value="monthly">Monthly</option>
        <option value="yearly">Yearly</option>
      </select>
      <input type="number" v-model="popupAmount" placeholder="Leave Blank For None" />
      <div class="popup-buttons">
        <Button v-if="!saveConfirmed" buttonType="SaveButton" @click="saveBudgetThreshold" />
        <Button v-else buttonType="SavedButton" @click="saveBudgetThreshold" />
        <Button buttonType="CloseButton" @click="close" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.popup-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
  grid-area: graph-area;
}

.popup {
  background: rgba(7, 18, 18, 0.95);
  border: 1px solid white;
  border-radius: 16px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  width: 80%;
  max-width: 320px;
}

.popup h3 {
  text-align: center;
  font-size: 18px;
  margin: 0;
}

.popup input[type="number"] {
  border-radius: 999px;
  padding: 6px 14px;
  border: 1px solid white;
  background: transparent;
  color: white;
  text-align: center;
  font-size: 16px;
}

.popup-buttons {
  display: flex;
  gap: 10px;
  justify-content: center;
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
  font-size: 14px;
}
</style>