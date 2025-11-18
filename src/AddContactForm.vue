<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <button @click="count++">Вы нажали на меня {{ count }} раз.</button>
  <!-- Modal -->
  <div id="formModal" class="modal">
    <div class="modal-content">
      <span class="close">&times;</span>
      <h2>Create New Form</h2>
      <form id="form">
        <div class="form-group">
          <label for="name">Full Name</label>
          <input type="text" id="name" name="name" required />
        </div>

        <div class="form-group">
          <label for="category">Category</label>
          <select id="category" name="category" required>
            <option value="">Select a category</option>
            <option value="support">Support</option>
            <option value="feature">Feature Request</option>
            <option value="bug">Bug Report</option>
            <option value="general">General Inquiry</option>
          </select>
        </div>

        <div class="form-group">
          <label for="date">Date</label>
          <input type="date" id="date" name="date" required />
        </div>

        <div class="form-group">
          <label>Priority</label>
          <div class="radio-group">
            <div class="radio-item">
              <input type="radio" id="priority-low" name="priority" value="low" />
              <label for="priority-low">Low</label>
            </div>
            <div class="radio-item">
              <input type="radio" id="priority-medium" name="priority" value="medium" checked />
              <label for="priority-medium">Medium</label>
            </div>
            <div class="radio-item">
              <input type="radio" id="priority-high" name="priority" value="high" />
              <label for="priority-high">High</label>
            </div>
          </div>
        </div>

        <div class="form-group">
          <label>Additional Options</label>
          <div class="checkbox-group">
            <div class="checkbox-item">
              <input type="checkbox" id="option1" name="options" value="followup" />
              <label for="option1">Request Follow-up</label>
            </div>
            <div class="checkbox-item">
              <input type="checkbox" id="option2" name="options" value="newsletter" />
              <label for="option2">Subscribe to Newsletter</label>
            </div>
          </div>
        </div>

        <div class="modal-footer">
          <button type="button" class="btn btn-secondary" id="cancelBtn">Cancel</button>
          <button type="submit" class="btn btn-primary">Save Form</button>
        </div>
      </form>
    </div>
  </div>
</template>

<style scoped></style>
