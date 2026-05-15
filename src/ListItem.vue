<script setup>
import Button from './Button.vue'

// Get props from parent List
const { entry } = defineProps(['entry'])

// Define emits that will be sent upward to parent List
const emit = defineEmits(['edit', 'update', 'delete'])

function handleSave() {
  if (!entry.name) { alert('Please enter an expense name'); return }
  if (!entry.amount) { alert('Please enter an amount'); return }
  if (!entry.category) { alert('Please select a category'); return }
  emit('update', entry)
}
</script>

<template>
  <div class="list-item">
    <p v-if="entry.isSaved">{{ entry.name }}</p>
    <input v-else v-model="entry.name" placeholder="Expense name" />
    <p v-if="entry.isSaved">{{ entry.amount }}</p>
    <input  v-else v-model="entry.amount" placeholder="Amount" type="number" step="0.01" />
    <p v-if="entry.isSaved">{{ entry.category }}</p>
    <select v-else class="select-category" v-model="entry.category">
      <option value="" disabled hidden>Select category</option>
      <option value="Food">Food</option>
      <option value="Utilities">Utilities</option>
      <option value="Entertainment">Entertainment</option>
      <option value="Shopping">Shopping</option>
      <option value="Transportation">Transportation</option>
      <option value="Other">Other</option>
    </select>
    <Button v-if="entry.isSaved" buttonType="Edit" @click="emit('edit', entry)" />
    <Button v-else buttonType="Save" @click="handleSave" />
    <Button buttonType="Delete" @click="emit('delete', entry)" />
  </div>
</template>

<style scoped>
.list-item {
  display: grid;
  grid-template-columns: 2fr 1fr 2fr 36px 36px;
  align-items: center;
  gap: 8px;
  width: 100%;
  padding: 5px;
  background-color: white;
  border: 1px solid gray;
  border-radius: 8px;
  box-sizing: border-box;
}

.list-item p,
.list-item input,
.list-item select {
  width: 100%;
  min-width: 0;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 16px;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  margin: 0;
}

.list-item p {
  background-color: #f0f0f0;
  color: black;
}
</style>