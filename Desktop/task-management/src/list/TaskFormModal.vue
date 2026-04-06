<template>
  <div v-if="open" class="modal-backdrop" @click="$emit('close')">
    <div class="modal-card task-modal" @click.stop>
      <div class="task-modal__header">
        <div class="task-modal__heading">
          <p class="task-modal__eyebrow">{{ taskModalEyebrow }}</p>
          <h2 class="task-modal__title">{{ taskModalTitle }}</h2>
          <p class="task-modal__description">{{ taskModalDescription }}</p>
        </div>

        <button type="button" class="task-modal__close" @click="$emit('close')">
          <svg viewBox="0 0 24 24" class="task-modal__close-icon" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M6 6l12 12M18 6L6 18" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
        </button>
      </div>

      <form class="task-modal__form" @submit.prevent="$emit('submit')">
        <div class="task-modal__grid task-modal__grid--two-column">
          <label class="form-field task-modal__span-full">
            <span class="form-label">Task title</span>
            <input v-model.trim="form.title" type="text" placeholder="Example: Implement release health dashboard">
            <small v-if="errors.title" class="form-error">{{ errors.title }}</small>
          </label>

          <div class="form-field task-modal__span-full">
            <div class="task-modal__inline-header">
              <span class="form-label">Subtasks</span>
              <button type="button" class="task-form-add-subtask-button" @click="appendSubtask">
                +
              </button>
            </div>

            <div class="task-modal__stack">
              <div v-for="(subtask, index) in form.subtasks" :key="subtask.id" class="task-modal__subtask-row">
                <input v-model.trim="subtask.title" type="text" :placeholder="`Subtask ${index + 1}`">
                <button v-if="form.subtasks.length > 1" type="button" class="task-modal__secondary-button task-modal__secondary-button--compact" @click="removeSubtask(index)">
                  Remove
                </button>
              </div>
            </div>
          </div>

          <label class="form-field task-modal__span-full">
            <span class="form-label">Description</span>
            <textarea v-model.trim="form.description" rows="4" placeholder="Describe what engineering should build, review, or deliver."></textarea>
            <small v-if="errors.description" class="form-error">{{ errors.description }}</small>
          </label>

          <label class="form-field">
            <span class="form-label">Status</span>
            <select v-model="form.status">
              <option v-for="option in filterOptions.slice(1)" :key="option.key" :value="option.key">{{ option.label }}</option>
            </select>
          </label>

          <label class="form-field">
            <span class="form-label">Assign to</span>
            <input v-model.trim="form.assigneeName" type="text" placeholder="Ex: POV Veasna">
            <small v-if="errors.assigneeName" class="form-error">{{ errors.assigneeName }}</small>
          </label>

          <label class="form-field">
            <span class="form-label">Estimate</span>
            <input v-model.trim="form.estimate" type="text" placeholder="120 min">
            <small v-if="errors.estimate" class="form-error">{{ errors.estimate }}</small>
          </label>

          <label class="form-field">
            <span class="form-label">Branch</span>
            <input v-model.trim="form.branch" type="text" placeholder="feature/release-dashboard">
          </label>

          <label class="form-field">
            <span class="form-label">Start date</span>
            <input v-model="form.startDate" type="date">
          </label>

          <label class="form-field">
            <span class="form-label">End date</span>
            <input v-model="form.endDate" type="date">
            <small v-if="errors.endDate" class="form-error">{{ errors.endDate }}</small>
          </label>
        </div>

        <div class="task-modal__grid task-modal__grid--three-column">
          <label class="form-field">
            <span class="form-label">Tech stack</span>
            <input v-model.trim="form.stack" type="text" placeholder="Vue 3, Tailwind CSS, Vite">
          </label>
        </div>

        <div class="task-modal__actions">
          <button type="button" class="task-modal__secondary-button" @click="$emit('close')">
            Cancel
          </button>
          <button type="submit" class="task-form-submit-button">
            {{ taskModalActionLabel }}
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  open: {
    type: Boolean,
    required: true
  },
  form: {
    type: Object,
    required: true
  },
  errors: {
    type: Object,
    required: true
  },
  filterOptions: {
    type: Array,
    required: true
  },
  taskModalEyebrow: {
    type: String,
    required: true
  },
  taskModalTitle: {
    type: String,
    required: true
  },
  taskModalDescription: {
    type: String,
    required: true
  },
  taskModalActionLabel: {
    type: String,
    required: true
  }
})

defineEmits(['close', 'submit'])

function appendSubtask() {
  const nextId = props.form.subtasks.length
    ? Math.max(...props.form.subtasks.map(subtask => subtask.id)) + 1
    : 1

  props.form.subtasks.push({
    id: nextId,
    title: ''
  })
}

function removeSubtask(index) {
  props.form.subtasks.splice(index, 1)
}
</script>
