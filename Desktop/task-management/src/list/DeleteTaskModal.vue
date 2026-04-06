<template>
  <div v-if="open && task" class="modal-backdrop" @click="$emit('close')">
    <div class="modal-card task-delete-modal" @click.stop>
      <p class="task-delete-modal__eyebrow">Delete Task</p>
      <h2 class="task-delete-modal__title">Remove this task?</h2>
      <p class="task-delete-modal__text">
        <strong class="task-delete-modal__task-name">{{ task.title }}</strong> will be deleted from the board. This action cannot be undone in the current page state.
      </p>

      <div class="task-delete-modal__actions">
        <button type="button" class="task-modal__secondary-button" @click="$emit('close')">
          Cancel
        </button>
        <button type="button" class="task-delete-modal__confirm" @click="$emit('confirm')">
          Delete Task
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  open: {
    type: Boolean,
    required: true
  },
  task: {
    type: Object,
    default: null
  }
})

defineEmits(['close', 'confirm'])
</script>
