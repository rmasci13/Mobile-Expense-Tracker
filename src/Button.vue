<script setup>
import { computed } from 'vue';

// Get prop buttonType from parent
const { buttonType } = defineProps(['buttonType'])
// Define emits that will be sent upward to parent
const emit = defineEmits(['click'])

const buttonDisplay = computed(() => {
    if (buttonType === 'Delete') return '✘\uFE0E';
    if (buttonType === 'Save') return '✔\uFE0E';
    if (buttonType === 'Edit') return '✎\uFE0E';
    if (buttonType === 'Bell') return '🔔'
    if (buttonType === 'SaveButton') return 'Save'
    if (buttonType === 'SavedButton') return 'Saved ✔\uFE0E'
    if (buttonType === 'CloseButton') return 'Close'
    return buttonType;
})
</script>

<template>
    <!-- Set the class of the button to the lowercase version of buttonType and emit a click event when button is clicked -->
  <button :class="buttonType.toLowerCase()" @click="$emit('click')">{{ buttonDisplay }}</button>
</template>

<style scoped>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}
button {
    width: auto;
    padding: 6px 12px; 
    border-radius: 6px;
    border: none;
    cursor: pointer;
    display: inline-block;
}
.save, .delete, .edit {
    width: 36px;
    height: 36px;
    padding: 0;
    font-size: 16px;
}

.edit {
    background-color: rgba(8, 17, 17, 0.9);
}
.add {
    background-color: lightgreen;
    width: 100px;
    height: 45px;
    font-size: 16px;
    color: black;
    font-weight:bold;
}
.save {
    background-color: green;
}
.delete {
    background-color: red;
}
.savebutton {
  background: rgb(0, 209, 0);
  border-radius: 999px;
  padding: 6px 20px;
}
.closebutton {
  background: transparent;
  border: 1px solid white;
  border-radius: 999px;
  padding: 6px 20px;
}
.bell {
  background: transparent;
  border: none;
  font-size: 22px;
  position: absolute;
  top: 16px;
  right: 16px;
}
.savedbutton {
  background: rgb(0, 85, 0);
  color: white;
  border-radius: 999px;
  padding: 6px 20px;
}
</style>
