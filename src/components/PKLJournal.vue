<template>
    <div class="app">

    <header class="header">
        <h1>FAUZAN SEVA NUGRAHA</h1>
      <h1>📒 PKL Journal</h1>
      <p>Catatan Harian PKL Berdasarkan Tanggal</p>
    </header>

    <!-- NAV TANGGAL -->
    <div class="date-bar">
      <button 
        v-for="d in entries" 
        :key="d.date"
        @click="selectDate(d.date)"
        :class="{active: d.date === activeDate}"
      >
        {{ d.date }}
      </button>

      <button class="add" @click="createToday">
        + Hari Ini
      </button>
    </div>

    <!-- DETAIL HARI -->
    <div v-if="current" class="container">

      <h2>📅 {{ current.date }}</h2>

      <!-- CATATAN -->
      <section>
        <h3>📝 Catatan</h3>
        <div class="row">
          <input v-model="noteInput" placeholder="Tambah catatan..." />
          <button @click="addNote">Tambah</button>
        </div>

        <div class="card" v-for="(n,i) in current.notes" :key="i">
          {{ n }}
          <button @click="removeNote(i)">Hapus</button>
        </div>
      </section>

      <!-- FOTO -->
      <section>
        <h3>📸 Foto Kegiatan</h3>
        <input type="file" @change="handlePhoto" />
        <input v-model="photoDesc" placeholder="Deskripsi foto" />
        <button @click="addPhoto">Upload</button>

        <div class="grid">
          <div class="card" v-for="(p,i) in current.photos" :key="i">
            <img :src="p.img" />
            <p>{{ p.desc }}</p>
            <button @click="removePhoto(i)">Hapus</button>
          </div>
        </div>
      </section>

      

      <!-- KENDALA & SOLUSI -->
      <section class="two">
        <div>
          <h3>⚠️ Kendala</h3>
          <textarea v-model="current.kendala" @input="save"></textarea>
        </div>

        <div>
          <h3>💡 Solusi</h3>
          <textarea v-model="current.solusi" @input="save"></textarea>
        </div>
      </section>

    </div>

  </div>
</template>

      <script setup>
import { ref, computed, onMounted } from 'vue'

const entries = ref([])
const activeDate = ref('')

const noteInput = ref('')
const photoFile = ref(null)
const photoDesc = ref('')

/* LOAD */
onMounted(() => {
  const data = localStorage.getItem('pkl')
  if (data) entries.value = JSON.parse(data)
})

const saveAll = () => {
  localStorage.setItem('pkl', JSON.stringify(entries.value))
}

/* CURRENT ENTRY */
const current = computed(() => {
  return entries.value.find(e => e.date === activeDate.value)
})

/* DATE */
const today = () => new Date().toISOString().split('T')[0]

const createToday = () => {
  const date = today()

  if (!entries.value.find(e => e.date === date)) {
    entries.value.push({
      date,
      notes: [],
      photos: [],
      kendala: '',
      solusi: ''
    })
  }

  activeDate.value = date
  saveAll()
}

const selectDate = (d) => {
  activeDate.value = d
}

/* NOTES */
const addNote = () => {
  if (!noteInput.value) return
  current.value.notes.push(noteInput.value)
  noteInput.value = ''
  saveAll()
}

const removeNote = (i) => {
  current.value.notes.splice(i,1)
  saveAll()
}

/* PHOTO */
const handlePhoto = (e) => {
  const reader = new FileReader()
  reader.onload = () => {
    photoFile.value = reader.result
  }
  reader.readAsDataURL(e.target.files[0])
}

const addPhoto = () => {
  if (!photoFile.value) return

  current.value.photos.push({
    img: photoFile.value,
    desc: photoDesc.value || 'Tanpa deskripsi'
  })

  photoFile.value = null
  photoDesc.value = ''
  saveAll()
}

const removePhoto = (i) => {
  current.value.photos.splice(i,1)
  saveAll()
}

const save = () => saveAll()
</script>


<style>
.app{
  font-family: Arial;
  background: linear-gradient(135deg,#0f172a,#1e1b4b);
  color:white;
  min-height:100vh;
  padding:20px;
}
.header{text-align:center}

.date-bar{
  display:flex;
  gap:10px;
  flex-wrap:wrap;
  margin:20px 0;
}

.date-bar button{
  padding:8px 12px;
  border-radius:10px;
  border:none;
  cursor:pointer;
}

.date-bar .active{
  background:#6366f1;
  color:white;
}

.container section{
  margin-top:20px;
}

.row{
  display:flex;
  gap:10px;
}

input,textarea{
  width:100%;
  padding:8px;
  border-radius:8px;
  border:none;
  margin-top:5px;
}

button{
  padding:8px 10px;
  border:none;
  border-radius:8px;
  background:#6366f1;
  color:white;
  cursor:pointer;
}

.card{
  background:rgba(255,255,255,0.08);
  padding:10px;
  border-radius:10px;
  margin-top:10px;
}

.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(150px,1fr));
  gap:10px;
}

img{
  width:100%;
  border-radius:10px;
}

.two{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:20px;
  margin-top:20px;
}
</style>
