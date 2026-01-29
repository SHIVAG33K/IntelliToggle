<template>
  <section
    class="pt-52 text-white bg-cover bg-center bg-no-repeat"
    style="background-image: url('/images/hero-bg.svg');"
  >
    <div class="max-w-6xl mx-auto px-6 text-center">
<h1 class="text-4xl md:text-5xl font-bold leading-tight">

  <span class="block md:inline whitespace-nowrap md:whitespace-normal">
    The First <span class="dart-native">Dart-Native</span>
  </span>

  <span class="hidden md:inline"> </span>

  <!-- Line 2 (mobile: "Feature Flag With") -->
  <span class="block md:inline whitespace-nowrap md:whitespace-normal">
    Feature Flag With
  </span>

  <br class="hidden md:block" />

  <span class="block md:inline">
    DartCodeAI
  </span>

</h1>


      <p class="mt-6 text-xl font-semibold text-indigo-200 max-w-2xl mx-auto">
        Feature flags built for Dart, Ship faster, roll back <br />
        safely, and scale with AI-powered delivery <br />
        <span class="text-[#F9A71E]">Starting at just $1/month</span>
      </p>

      <p class="mt-8 mb-3 mr-20 pr-20 text-sm text-white/70">
        Valid till 15th September, 2025
      </p>

      <div class="flex justify-center gap-4 flex-wrap">

        <button class="px-20 py-2 rounded-xl font-semibold bg-[#F9A71E]">
          <span class="bg-gradient-to-b from-[#42389E] to-[#1A1C3D] bg-clip-text text-transparent">
            Get Access
          </span>
        </button>

        <button
          class="px-6 py-3 rounded-xl font-semibold border text-[#F9A71E]"
          style="border-color:#F9A71E;"
        >
          Join Early Access
        </button>

      </div>

     <div class="relative mt-16 w-fit mx-auto">

  <img
    src="/images/hero-dashboard.png"
    class="rounded-xl shadow-2xl"
  />

  <img
    src="/images/overlay.png"
    class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2"
  />

</div>

    </div>
  </section>
</template>


<style scoped>
.dart-native {
  position: relative;
  display: inline-block;
  padding: 0 0.25em;
  background: #F9A71E;
  line-height: 1.1;
  border-radius: 0.35rem;
}

/* hide real text */
.dart-native {
  color: transparent;
}

/* masked text */
.dart-native::before {
  content: "Dart-Native";
  position: absolute;
  inset: 0;
  background-image: linear-gradient(180deg, #42389E 0%, #0F1026 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}
</style>
