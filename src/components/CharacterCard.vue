<template>
  <div
    class="bg-white rounded-2xl shadow-md p-3 w-[150px] h-[250px] flex flex-col items-center justify-start border border-[#e5e7eb] overflow-hidden"
  >
    <img
      :src="character.image || '/src/assets/placeholder.png'"
      alt="Character"
      class="w-[130px] h-[180px] object-cover rounded-lg flex-shrink-0"
    />
    <div class="text-center mt-2 px-1">
      <p class="text-sm font-semibold leading-tight mb-1 break-words">
        {{ character.name || '—' }}
      </p>
      <p class="text-xs text-[#6b7280] leading-tight break-words">
        {{ character.origin || '—' }}
      </p>
    </div>
  </div>
</template>

<script setup>
defineProps({
  character: Object
})
</script>
