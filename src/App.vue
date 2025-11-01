<template>
  <div
    style="max-width:600px;margin:40px auto;text-align:center;font-family:sans-serif;color:#f0f0f0;"
  >
    <h1 style="color:#4fc3f7;">Tugas 1 Pepy Ilhadi Beltra – 048347842</h1>

   
    <!-- Soal 1: POLA SEGITIGA -->
  
    <section
      style="margin-top:30px;padding:20px;background:#263238;border-radius:10px;box-shadow:0 0 10px rgba(79,195,247,0.3);"
    >
      <h2 style="color:#81d4fa;">Soal 1 – Pola Segitiga dari NIM</h2>

      <input
        v-model="nimSegitiga"
        placeholder="Masukkan NIM"
        style="padding:8px;width:200px;border-radius:6px;border:1px solid #ccc;color:#000;"
      />
      <button
        @click="generateSegitiga"
        style="margin-left:10px;padding:8px 16px;cursor:pointer;border:none;border-radius:6px;background:#4fc3f7;color:#fff;font-weight:bold;"
      >
        Cetak
      </button>

      <div
        v-show="hasilSegitiga.length > 0"
        style="margin-top:20px;text-align:left;background:#37474f;color:#fff;padding:15px;border-radius:8px;border:1px solid #4fc3f7;"
      >
        <h3 style="margin-top:0;color:#4fc3f7;">Hasil Segitiga:</h3>
        <div v-for="(baris, i) in hasilSegitiga" :key="i">
          {{ baris }}
        </div>
      </div>
    </section>

    
    <!-- Soal 2: DERET ARITMATIKA -->
    
    <section
      style="margin-top:40px;padding:20px;background:#263238;border-radius:10px;box-shadow:0 0 10px rgba(79,195,247,0.3);"
    >
      <h2 style="color:#81d4fa;">Soal 2 – Deret Aritmatika dari NIM</h2>

      <input
        v-model="nimDeret"
        placeholder="Masukkan NIM"
        style="padding:8px;width:200px;border-radius:6px;border:1px solid #ccc;color:#000;"
      />
      <button
        @click="generateDeret"
        style="margin-left:10px;padding:8px 16px;cursor:pointer;border:none;border-radius:6px;background:#4fc3f7;color:#fff;font-weight:bold;"
      >
        Cetak
      </button>

      <div
        v-show="hasilDeret.length > 0"
        style="margin-top:20px;text-align:left;background:#37474f;color:#fff;padding:15px;border-radius:8px;border:1px solid #4fc3f7;"
      >
        <h3 style="margin-top:0;color:#4fc3f7;">Hasil Deret:</h3>
        <p><strong>NIM:</strong> {{ nimDeret }}</p>
        <p><strong>Start:</strong> {{ start }}</p>
        <p><strong>Step:</strong> {{ step }}</p>
        <p><strong>Deret:</strong> {{ hasilDeret.join(', ') }}</p>
      </div>
    </section>

    
    <!-- Soal 3: BILANGAN PRIMA -->
    
    <section
      style="margin-top:40px;padding:20px;background:#263238;border-radius:10px;box-shadow:0 0 10px rgba(79,195,247,0.3);"
    >
      <h2 style="color:#81d4fa;">Soal 3 – Bilangan Prima dari NIM</h2>

      <input
        v-model="nimPrima"
        placeholder="Masukkan NIM"
        style="padding:8px;width:200px;border-radius:6px;border:1px solid #ccc;color:#000;"
      />
      <button
        @click="generatePrima"
        style="margin-left:10px;padding:8px 16px;cursor:pointer;border:none;border-radius:6px;background:#4fc3f7;color:#fff;font-weight:bold;"
      >
        Cetak
      </button>

      <div
        v-show="hasilPrima.length > 0"
        style="margin-top:20px;text-align:left;background:#37474f;color:#fff;padding:15px;border-radius:8px;border:1px solid #4fc3f7;"
      >
        <h3 style="margin-top:0;color:#4fc3f7;">Hasil Bilangan Prima:</h3>
        <p><strong>NIM:</strong> {{ nimPrima }}</p>
        <p><strong>Batas Akhir:</strong> {{ batasAkhir }}</p>
        <p><strong>Bilangan Prima:</strong> {{ hasilPrima.join(', ') }}</p>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

/* ========================
   Soal 1 – Segitiga NIM
   ======================== */
const nimSegitiga = ref('')
const hasilSegitiga = ref<string[]>([])

function generateSegitiga() {
  hasilSegitiga.value = []
  const nimTrimmed = nimSegitiga.value.trim()

  if (!/^\d+$/.test(nimTrimmed)) {
    alert('Masukkan hanya angka untuk NIM.')
    return
  }

  const lastDigit = parseInt(nimTrimmed[nimTrimmed.length - 1])
  if (lastDigit === 0) {
    alert('Digit terakhir adalah 0, tinggi segitiga tidak bisa 0.')
    return
  }

  for (let i = 1; i <= lastDigit; i++) {
    let baris = ''
    for (let j = 1; j <= i; j++) {
      baris += j + ' '
    }
    hasilSegitiga.value.push(baris.trim())
  }
}

/* ================================
   Soal 2 – Deret Aritmatika NIM
   ================================ */
const nimDeret = ref('')
const hasilDeret = ref<number[]>([])
const start = ref(0)
const step = ref(0)

function generateDeret() {
  hasilDeret.value = []
  const nimTrimmed = nimDeret.value.trim()

  if (!/^\d+$/.test(nimTrimmed)) {
    alert('Masukkan hanya angka untuk NIM.')
    return
  }
  if (nimTrimmed.length < 3) {
    alert('NIM minimal 3 digit.')
    return
  }

  start.value = parseInt(nimTrimmed.slice(-2))
  const digitKetiga = parseInt(nimTrimmed.charAt(nimTrimmed.length - 3))
  step.value = digitKetiga + 1

  for (let i = 0; i < 10; i++) {
    hasilDeret.value.push(start.value + i * step.value)
  }
}

/* ===============================
   Soal 3 – Bilangan Prima NIM
   =============================== */
const nimPrima = ref('')
const hasilPrima = ref<number[]>([])
const batasAkhir = ref(0)

function generatePrima() {
  hasilPrima.value = []
  const nimTrimmed = nimPrima.value.trim()

  if (!/^\d+$/.test(nimTrimmed)) {
    alert('Masukkan hanya angka untuk NIM.')
    return
  }

  const duaDigitAkhir = parseInt(nimTrimmed.slice(-2))
  batasAkhir.value = duaDigitAkhir + 10

  for (let i = 2; i <= batasAkhir.value; i++) {
    if (isPrima(i)) hasilPrima.value.push(i)
  }
}

// Fungsi untuk cek bilangan prima
function isPrima(num: number): boolean {
  if (num < 2) return false
  for (let i = 2; i <= Math.sqrt(num); i++) {
    if (num % i === 0) return false
  }
  return true
}
</script>

<style scoped>
body {
  background: #121212;
}
section {
  transition: all 0.3s ease;
}
section:hover {
  transform: scale(1.01);
  box-shadow: 0 0 15px rgba(79, 195, 247, 0.6);
}
</style>
