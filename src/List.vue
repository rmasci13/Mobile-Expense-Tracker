<script setup>
import ListItem from './ListItem.vue'

// List of expenses received from the App
const { expenses } = defineProps(['expenses'])

// Emits going upward back to App
const emit = defineEmits(['update', 'edit', 'delete'])

// For Update/Save: Take the data received from ListItem and emit upward
const handleUpdate = (data) => {
  emit('update', data);
}

// For Delete: Take the data received from ListItem and emit upward
const handleDelete = (data) => {
  emit('delete', data);
}

// For Edit: Take the data received from ListItem and emit upward
const handleEdit = (data) => {
  emit('edit', data);
};
</script>

<template>
  <div class="list">
    <!-- Looping to create ListItem for each expense in list -->
    <ListItem
      v-for="expense in expenses"
      :key="expense.id"
      :entry="expense"
      @update="handleUpdate"
      @delete="handleDelete"
      @edit="handleEdit"
    />
  </div>
</template>

<style scoped>
.list {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
  max-width: 800px;
  gap: 8px;
  flex: 1;
  min-height: 0;
  height: 100%;
  overflow-y: auto !important;
  -webkit-overflow-scrolling: touch;
}
</style>