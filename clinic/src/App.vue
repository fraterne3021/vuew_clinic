<template>
  <div :class="['clinic-container', { 'dark-theme': isDarkMode }]">
    
    <header>
      <div class="logo-area">
        <h1>🏥 CLINICAL HEALTH GUIDE</h1>
        <p class="subtitle">System for Patient Clinic Management</p>
      </div>
      <button @click="showSettings = !showSettings" class="btn-settings">⚙️ Settings</button>
    </header>

    <div class="stats-bar">
      <div class="stat-item">All: <strong>{{ patients.length }}</strong></div>
      <div class="stat-item">Waiting: <strong>{{ waitingCount }}</strong></div>
      <div class="stat-item">Treted: <strong>{{ treatedCount }}</strong></div>
    </div>

    <div v-if="showSettings" class="settings-panel">
      <h3>System Settings</h3>
      <div class="setting-row">
        <span>Appearance:</span>
        <button @click="isDarkMode = !isDarkMode" class="btn-toggle">
          {{ isDarkMode ? '☀️ Light Mode' : '🌙 Dark Mode' }}
        </button>
      </div>
      <button @click="clearAll" class="btn-danger">Siba byose (Reset Database)</button>
    </div>

    <div class="action-area">
      <div class="registration-form">
        <input v-model="newPatientName" placeholder="Name Of Patient" />
        <input v-model="newpatientid" placeholder="patient Id"/>
        <input v-model="newPatientPhoto" placeholder="Link Of Phato (URL)" />
        <button @click="addPatient" class="btn-add">Add Patient</button>
      </div>
      
      <div class="search-box">
        <input v-model="searchQuery" placeholder="🔍  find patient..." />

<h5>SELECT SYMPTOMS</h5>
<select>
  <option> Fever</option>
        <option> Cough</option>
        <option> Headache</option>

  </select>
 








      </div>
    </div>

    <div class="patient-grid">
      <div v-for="(patient, index) in filteredPatients" :key="index" class="card">
        <img :src="patient.photo" class="patient-avatar" alt="Patient Photo" />
        <div class="card-info">
          <h3>{{ patient.name }}</h3>
          <p class="patient-id">ID: #{{ index + 101 }}</p>
          <span :class="['status-tag', patient.status.toLowerCase()]">{{ patient.status }}</span>
        </div>
        
        <div class="button-group">
          <button @click="vura(index)" v-if="patient.status === 'Waiting'" class="btn-treat">Treat Now</button>
          <button @click="deletePatient(index)" class="btn-del">Remove</button>
        </div>
      </div>
    </div>

    <div v-if="filteredPatients.length === 0" class="no-results">
      Ntabwo tubonye uwo murwayi! / we didn't seen patient!
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, computed } from 'vue';

const newPatientName = ref('');
const newPatientPhoto = ref('');
const searchQuery = ref('');
const showSettings = ref(false);
const isDarkMode = ref(false);

const patients = ref([
  { 
    name: 'Gilbert Ngaboyineza', 
    status: 'Waiting', 
    photo: 'https://api.dicebear.com/7.x/avataaars/svg?seed=Gilbert' 
  }
]);

// Computed Properties
const filteredPatients = computed(() => {
  return patients.value.filter(p => p.name.toLowerCase().includes(searchQuery.value.toLowerCase()));
});

const waitingCount = computed(() => patients.value.filter(p => p.status === 'Waiting').length);
const treatedCount = computed(() => patients.value.filter(p => p.status === 'Treated').length);

// LocalStorage
onMounted(() => {
  const savedData = localStorage.getItem('clinic_final_db');
  const savedTheme = localStorage.getItem('clinic_theme');
  if (savedData) patients.value = JSON.parse(savedData);
  if (savedTheme) isDarkMode.value = JSON.parse(savedTheme);
});

watch(patients, (v) => localStorage.setItem('clinic_final_db', JSON.stringify(v)), { deep: true });
watch(isDarkMode, (v) => localStorage.setItem('clinic_theme', JSON.stringify(v)));

const addPatient = () => {
  if (newPatientName.value.trim()) {
    patients.value.push({ 
      name: newPatientName.value, 
      status: 'Waiting',
      photo: newPatientPhoto.value || `https://api.dicebear.com/7.x/avataaars/svg?seed=${Math.random()}`
    });
    newPatientName.value = ''; newPatientPhoto.value = '';
  }
};

const vura = (i) => patients.value[i].status = 'Treated';
const deletePatient = (i) => { if(confirm("Siba uyu murwayi/ delet patient?")) patients.value.splice(i, 1); };
const clearAll = () => { if(confirm("Gusiba byose / delete all?")) patients.value = []; };
</script>

<style scoped>
/* App Layout */
.clinic-container { min-height: 100vh; padding: 30px; transition: 0.3s; background: #f0f2f5; }
.dark-theme { background: #121212; color: #ffffff; }

header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 20px; }
.subtitle { color: #666; font-size: 0.9rem; }
.dark-theme .subtitle { color: #aaa; }

/* Stats Bar */
.stats-bar { display: flex; gap: 20px; margin-bottom: 30px; background: white; padding: 15px; border-radius: 12px; box-shadow: 0 2px 10px rgba(0,0,0,0.05); }
.dark-theme .stats-bar { background: #1e1e1e; }
.stat-item { flex: 1; text-align: center; font-size: 0.9rem; }

/* Action Area */
.action-area { display: flex; flex-direction: column; gap: 15px; margin-bottom: 40px; align-items: center; }
.registration-form, .search-box { display: flex; gap: 10px; width: 100%; max-width: 600px; }
input { flex: 1; padding: 12px; border: 1px solid #ddd; border-radius: 8px; }

/* Patient Cards */
.patient-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); gap: 25px; }
.card { background: white; padding: 20px; border-radius: 20px; text-align: center; box-shadow: 0 4px 6px rgba(0,0,0,0.05); transition: 0.3s; }
.dark-theme .card { background: #252525; border: 1px solid #333; }
.card:hover { transform: translateY(-8px); box-shadow: 0 12px 20px rgba(0,0,0,0.1); }

.patient-avatar { width: 90px; height: 90px; border-radius: 50%; margin-bottom: 15px; background: #eee; }
.status-tag { display: inline-block; padding: 4px 12px; border-radius: 20px; font-size: 0.75rem; font-weight: bold; margin-top: 10px; text-transform: uppercase; }
.waiting { background: #fff3e0; color: #ef6c00; }
.treated { background: #e8f5e9; color: #2e7d32; }

/* Buttons */
.btn-add { background: #42b983; color: white; border: none; padding: 0 20px; border-radius: 8px; cursor: pointer; }
.btn-treat { background: #42b983; color: white; border: none; padding: 10px; border-radius: 6px; cursor: pointer; width: 100%; margin-top: 15px; }
.btn-del { background: transparent; color: #ff7675; border: none; cursor: pointer; font-size: 0.8rem; margin-top: 10px; }
.btn-toggle { padding: 8px 15px; border-radius: 6px; border: 1px solid #ddd; cursor: pointer; }
</style>