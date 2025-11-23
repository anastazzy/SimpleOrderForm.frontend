<script setup>
const options = defineModel({ default: [] })

function handleChange(option, value) {
  option.checked = value
}
</script>

<template>
  <div class="checkbox-group">
    <div v-for="option in options" :key="option.label" class="checkbox-item">
      <div class="checkbox-group">
        <div class="checkbox-item">
          <input
            type="checkbox"
            :checked="option.checked"
            @change="handleChange(option, $event.target.checked)"
            class="checkbox-input"
          />
          <label for="option1">{{ option.label }}</label>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped></style>
