<template>
  <div
    class="flex flex-col gap-2 w-full md:w-[420px] p-5 rounded-2xl bg-[var(--card-bg)] border border-[var(--border-color)] backdrop-blur-md shadow-lg transition-all duration-200 hover:border-[var(--accent)]"
  >
    <label class="font-semibold text-sm text-indigo-300">Character Name</label>
    <input
      v-model="localChar.name"
      type="text"
      placeholder="Enter character name"
      class="border border-gray-600 bg-gray-800 text-white rounded-md p-2 focus:ring-2 focus:ring-indigo-500 outline-none placeholder-gray-400"
    />

    <label class="font-semibold text-sm mt-2 text-indigo-300">Origin</label>
    <input
      v-model="localChar.origin"
      type="text"
      placeholder="Enter origin"
      class="border border-gray-600 bg-gray-800 text-white rounded-md p-2 focus:ring-2 focus:ring-indigo-500 outline-none placeholder-gray-400"
    />

    <label class="font-semibold text-sm mt-2 text-indigo-300">Image (2x3)</label>
    <input
      type="file"
      accept="image/*"
      @change="onImageChange"
      class="border border-gray-600 bg-gray-900 text-gray-300 rounded-md p-2 cursor-pointer"
    />

    <button
      @click="$emit('remove')"
      class="mt-3 bg-gradient-to-r from-red-600 to-rose-500 hover:from-red-500 hover:to-rose-400 text-white py-1.5 px-4 rounded-md self-end shadow-md transition-all duration-200 hover:scale-105"
    >
      Remove
    </button>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  character: Object
})
const emits = defineEmits(['update', 'remove'])

const localChar = ref({ ...props.character })

watch(localChar, (newVal) => {
  emits('update', newVal)
}, { deep: true })

// function onImageChange(e) {
//   const file = e.target.files[0]
//   if (file) {
//     const reader = new FileReader()
//     reader.onload = () => {
//       localChar.value.image = reader.result
//     }
//     reader.readAsDataURL(file)
//   }
// }

function onImageChange(e) {
  const file = e.target.files[0];
  if (file) {
    // Gunakan Object URL agar kompatibel di mobile
    localChar.value.image = URL.createObjectURL(file);
  }
}
</script>
