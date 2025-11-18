<script setup>
import { ref } from 'vue'
import AddContactForm from '@/AddContactForm.vue'

const isAddContactFormOpen = ref(false)
const contacts = ref([
  {
    firstName: 'John',
    lastName: 'Smith',
    email: 'john@example.com',
    category: 'Junior',
    date: '2023-06-15',
    skills: 'C#, Java',
    profession: 'Support Engineer',
  },
  {
    firstName: 'Sarah',
    lastName: 'Johnson',
    email: 'sarah@example.com',
    category: 'Middle',
    date: '2023-06-18',
    skills: 'Vue.js',
    profession: 'Software Developer',
  },
  {
    firstName: 'JMichael',
    lastName: 'Brown',
    email: 'michael@example.com',
    category: 'Senior',
    date: '2023-06-20',
    skills: 'C#',
    profession: 'Auto-Tester Engineer',
  },
])

// // Modal functionality
// const modal = document.getElementById('formModal');
// const newFormBtn = document.getElementById('newFormBtn');
// const closeBtn = document.querySelector('.close');
// const cancelBtn = document.getElementById('cancelBtn');
// const form = document.getElementById('form');
//
// // Open modal
// newFormBtn.addEventListener('click', () => {
//   modal.style.display = 'flex';
// });
//
// // Close modal
// closeBtn.addEventListener('click', () => {
//   modal.style.display = 'none';
// });
//
// cancelBtn.addEventListener('click', () => {
//   modal.style.display = 'none';
// });
//
// // Close modal when clicking outside
// window.addEventListener('click', (e) => {
//   if (e.target === modal) {
//     modal.style.display = 'none';
//   }
// });
//
// // Handle form submission
// form.addEventListener('submit', (e) => {
//   e.preventDefault();
//
//   // Get form data
//   const formData = new FormData(form);
//   const data = {};
//
//   for (let [key, value] of formData.entries()) {
//     if (data[key]) {
//       if (!Array.isArray(data[key])) {
//         data[key] = [data[key]];
//       }
//       data[key].push(value);
//     } else {
//       data[key] = value;
//     }
//   }
//
//   // In a real application, you would send this data to a server
//   console.log('Form submitted:', data);
//
//   // Close modal and reset form
//   modal.style.display = 'none';
//   form.reset();
//
//   // Show success message or update grid
//   alert('Form submitted successfully!');
// });
//
// // Set today's date as default
// document.getElementById('date').valueAsDate = new Date();
</script>

<template>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Contact Forms Grid</title>
  </head>
  <body>
    <div class="container">
      <header>
        <h1>Address book</h1>
        <button @click="isAddContactFormOpen = !isAddContactFormOpen" class="btn btn-primary">
          + Add New Contact
        </button>
        <button class="btn btn-primary">+ Search</button>
      </header>
      <div class="grid" id="formsGrid">
        <div class="card" v-for="contact in contacts">
          <h3>{{ contact.profession }}</h3>
          <p><strong>Name:</strong> {{ contact.firstName }}</p>
          <p><strong>Name:</strong> {{ contact.lastName }}</p>
          <p><strong>Email:</strong> {{ contact.email }}</p>
          <p><strong>Date of employment:</strong> {{ contact.date }}</p>
          <p><strong>Category:</strong> {{ contact.category }}</p>
          <p><strong>Skills:</strong> {{ contact.skills }}</p>
        </div>
      </div>
    </div>

    <div v-if="isAddContactFormOpen">
      <AddContactForm v-model="isAddContactFormOpen" />
    </div>
  </body>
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
  display: none;
  position: fixed;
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
