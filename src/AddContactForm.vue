<script setup>
import { reactive, ref } from 'vue'
import { vOnClickOutside } from '@vueuse/components'
import CheckboxInput from '@/CheckboxInput.vue'

const isOpen = defineModel()
const contactForm = reactive({
  firstName: '',
  lastName: '',
  email: '',
  category: '',
  date: new Date().toISOString().slice(0, 10),
  skills: [],
  profession: '',
})

const skills = reactive([
  {
    label: 'Vue.js',
    checked: false,
  },
  { label: 'ASP.NET', checked: false },
  { label: 'Postgrtes', checked: true },
])

function onClose() {
  isOpen.value = false
}
</script>

<template>
  <!-- Modal -->
  <div class="modal">
    <div class="modal-content" v-on-click-outside="onClose">
      <span class="close" @click="onClose">&times;</span>
      <h2>Create New Contact</h2>
      <form id="form">
        <div class="form-group">
          <label>First Name</label>
          <input
            type="text"
            id="firstName"
            name="firstName"
            required
            v-model="contactForm.firstName"
          />
        </div>
        <div class="form-group">
          <label>Last Name</label>
          <input
            type="text"
            id="lastName"
            name="lastName"
            required
            v-model="contactForm.lastName"
          />
        </div>

        <div class="form-group">
          <label>Email</label>
          <input type="email" id="email" name="email" required v-model="contactForm.email" />
        </div>

        <div class="form-group">
          <label for="category">Category</label>
          <select id="category" name="category" required v-model="contactForm.category">
            <option value="">Select a category</option>
            <option value="support">Junior</option>
            <option value="feature">Middle</option>
            <option value="bug">Senior</option>
          </select>
        </div>

        <div class="form-group">
          <label for="date">Date</label>
          <input type="date" id="date" name="date" required v-model="contactForm.date" />
        </div>

        <div class="form-group">
          <label>Skills</label>
          <div class="checkbox-group">
            <div class="checkbox-item">
              <input type="checkbox" id="option1" name="options" value="followup" />
              <label for="option1">Vue.js</label>
            </div>
            <div class="checkbox-item">
              <input type="checkbox" id="option2" name="options" value="newsletter" />
              <label for="option2">C#</label>
            </div>
          </div>

          <div class="form-group">
            <label>Skills 2</label>
            <CheckboxInput v-model="skills" />
            {{ skills }}
          </div>
        </div>
        <div class="form-group">
          <label>Profession</label>
          <div class="radio-group">
            <div class="radio-item">
              <input type="radio" id="priority-low" name="priority" value="low" />
              <label for="priority-low">Support Engineer</label>
            </div>
            <div class="radio-item">
              <input type="radio" id="priority-medium" name="priority" value="medium" checked />
              <label for="priority-medium">Software Developer</label>
            </div>
            <div class="radio-item">
              <input type="radio" id="priority-high" name="priority" value="high" />
              <label for="priority-high">Auto-Tester Engineer</label>
            </div>
          </div>
        </div>

        <div class="modal-footer">
          <button type="button" class="btn btn-secondary" id="cancelBtn">Cancel</button>

          <!-- надо чтобы сохранялись данные формы при выходе и оччищались при отправке -->
          <button type="submit" class="btn btn-primary" @click="() => console.log(contactForm)">
            Save Form
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
  background-color: #f8f9fa;
  color: #333;
  padding: 20px;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  padding: 25px;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  padding-bottom: 20px;
  border-bottom: 1px solid #e9ecef;
}

h1 {
  color: #495057;
  font-weight: 600;
}

.btn {
  background-color: #6c757d;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 500;
  transition: background-color 0.3s;
}

.btn:hover {
  background-color: #5a6268;
}

.btn-primary {
  background-color: #007bff;
}

.btn-primary:hover {
  background-color: #0056b3;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.card {
  background-color: #f8f9fa;
  border: 1px solid #e9ecef;
  border-radius: 6px;
  padding: 20px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
  transition:
    transform 0.2s,
    box-shadow 0.2s;
}

.card:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.card h3 {
  color: #495057;
  margin-bottom: 15px;
  font-size: 1.1rem;
}

.card p {
  margin-bottom: 10px;
  color: #6c757d;
  font-size: 0.9rem;
}

.modal {
  position: fixed;
  display: flex;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  z-index: 1000;
  justify-content: center;
  align-items: center;
}

.modal-content {
  background-color: white;
  border-radius: 8px;
  width: 90%;
  max-width: 500px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
  padding: 30px;
  position: relative;
}

.close {
  position: absolute;
  top: 15px;
  right: 20px;
  font-size: 24px;
  cursor: pointer;
  color: #6c757d;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 8px;
  font-weight: 500;
  color: #495057;
}

input,
select,
textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ced4da;
  border-radius: 4px;
  font-size: 1rem;
}

input:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: #007bff;
  box-shadow: 0 0 0 2px rgba(0, 123, 255, 0.25);
}

.radio-group,
.checkbox-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.radio-item,
.checkbox-item {
  display: flex;
  align-items: center;
  gap: 8px;
}

.radio-item input,
.checkbox-item input {
  width: auto;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 20px;
}

.btn-secondary {
  background-color: #6c757d;
}

.btn-secondary:hover {
  background-color: #5a6268;
}
</style>
