<template>
  <main class="min-h-screen flex flex-col items-center py-10 px-5 bg-gradient-to-b from-[#0f172a] via-[#1e1b4b] to-[#000] text-white">
    <h1 class="text-4xl font-bold mb-6 text-transparent bg-clip-text bg-gradient-to-r from-indigo-400 to-blue-500 drop-shadow-lg text-center">
      Favorite Characters Generator
    </h1>

    <!-- Form Input Section -->
    <div class="flex flex-col items-center gap-6">
      <CharacterForm
        v-for="(char, index) in characters"
        :key="index"
        :character="char"
        @update="(val) => updateCharacter(index, val)"
        @remove="removeCharacter(index)"
      />

      <button
        @click="addCharacter"
        :disabled="characters.length >= 9"
        class="flex items-center gap-2 bg-gradient-to-r from-purple-600 to-blue-500 hover:from-purple-500 hover:to-blue-400 text-white px-6 py-2 rounded-xl shadow-lg disabled:opacity-50 transition-all duration-200 hover:scale-105"
      >
        <span class="text-xl font-bold">+</span> Add Character
      </button>

      <button
        @click="generateImage"
        class="bg-gradient-to-r from-green-600 to-teal-500 hover:from-green-500 hover:to-teal-400 text-white px-8 py-2 rounded-xl mt-4 shadow-lg transition-all duration-200 hover:scale-105"
      >
        Generate Image
      </button>
    </div>

    <!-- Hasil Grid -->
    <section
      ref="resultSection"
      class="mt-12 grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6 p-6 bg-white rounded-xl shadow-2xl"
    >
      <CharacterCard
        v-for="(char, i) in characters"
        :key="'card-' + i"
        :character="char"
      />
    </section>
  </main>
  <Footer />
</template>

<script setup>
import { ref } from 'vue'
import CharacterCard from './components/CharacterCard.vue'
import CharacterForm from './components/CharacterForm.vue'
import html2canvas from 'html2canvas'
import Footer from './components/Footer.vue'

const characters = ref([{ name: '', origin: '', image: '' }])
const resultSection = ref(null)

function addCharacter() {
  if (characters.value.length < 9) {
    characters.value.push({ name: '', origin: '', image: '' })
  }
}

function removeCharacter(index) {
  characters.value.splice(index, 1)
}

function updateCharacter(index, data) {
  characters.value[index] = data
}

async function generateImage() {
  if (!resultSection.value) return;

  // Tambahkan kelas sementara agar layout fix jadi 3 kolom
  document.body.classList.add('generating');

  // 1️⃣ Pastikan semua gambar sudah dimuat
  const imgs = resultSection.value.querySelectorAll('img');
  await Promise.all(Array.from(imgs).map(img => {
    if (img.complete) return Promise.resolve();
    return new Promise(resolve => (img.onload = img.onerror = resolve));
  }));

  // 2️⃣ Ubah sementara warna teks jadi hitam
  const textElements = resultSection.value.querySelectorAll('*');
  textElements.forEach(el => {
    el.style.color = '#000'; // sementara hitam
  });

  // 3️⃣ Generate image
  const canvas = await html2canvas(resultSection.value, {
    useCORS: true,
    backgroundColor: '#ffffff',
    scale: 2,
  });

  // 4️⃣ Kembalikan warna teks jadi putih
  textElements.forEach(el => {
    el.style.color = ''; // reset ke CSS asli (putih di preview)
  });

  // Hapus kelas sementara
  document.body.classList.remove('generating');

  // 5️⃣ Simpan hasil image
  const link = document.createElement('a');
  link.download = 'favorite_characters.png';
  link.href = canvas.toDataURL('image/png');
  link.click();
}
</script>
