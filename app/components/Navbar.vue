<script setup>
const open = ref(false)
</script>

<template>
<nav
  class="fixed top-0 pt-1 w-full z-50 text-white bg-cover"
  style="background-image: url('/images/hero-bg.svg');"
>
  <div class="max-w-7xl mx-auto px-6 py-4 grid grid-cols-3 items-center">

  
    <div class="flex items-center">
      <img
        src="/images/logo.png"
        alt="IntelliToggle logo"
        class="h-8 w-auto"
      />
    </div>

  
    <div class="hidden md:flex justify-center gap-10 text-sm items-center">
      <a href="#" class="hover:opacity-80">Home</a>
      <a href="#" class="hover:opacity-80">About</a>
      <a href="#" class="hover:opacity-80">Pricing</a>
    </div>

    <div class="hidden md:flex justify-end items-center">
      <button class="text-black px-4 py-2 rounded-lg font-semibold hover:bg-yellow-300 transition"
        style="background-color:#F9A71E;">
        Start Sandbox
      </button>
    </div>

  <div class="flex justify-end md:hidden col-start-3">
      <button class="text-2xl" @click="open = !open">☰</button>
    </div>

  </div>

<div
  v-if="open"
  class="md:hidden px-6 pb-6 space-y-4 bg-gradient-to-b from-[#42389E] to-[#0F1026]"
>
    <a class="block">Home</a>
    <a class="block">About</a>
    <a class="block">Pricing</a>
    <button class="w-full bg-yellow-400 text-black py-2 rounded-lg font-semibold">
      Start Sandbox
    </button>
  </div>
</nav>
</template>
