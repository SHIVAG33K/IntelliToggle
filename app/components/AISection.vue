<template>
  <section
    class="relative py-28 text-white bg-cover bg-center"
    style="background-image: url('/images/ai-bg.png');"
  >
    <div class="absolute inset-0 bg-[#0F1026]/80"></div>

    <div class="relative z-10 max-w-7xl mx-auto px-6">

  
      <div class="flex justify-center mb-6">
        <span class="px-4 py-1 rounded-full bg-[#F9A71E] text-black text-sm font-semibold">
          Coming Soon
        </span>
      </div>

      <h2 class="text-center text-3xl md:text-4xl font-bold mb-16">
        DartCodeAI That Actually Changes Flagging
      </h2>

      <div class="grid md:grid-cols-2 gap-10 max-w-5xl mx-auto mb-14">

        <div class="ai-card">
          <div class="ai-icon mx-auto">
            <img src="/images/autoflag.png" alt="AutoFlag AI" class="w-5 h-5 object-contain" />
          </div>
          <h3 class="font-semibold text-lg mb-2">
            AutoFlag AI (LLM-Assisted Flag Creation)
          </h3>
          <p class="text-white/70 text-sm">
            Create new flags just by typing what you need. The AI names it,
            sets rules, and configures targeting for you.
          </p>
        </div>

        <div class="ai-card">
          <div class="ai-icon mx-auto">
            <img src="/images/smartramp.png" alt="SmartRamp AI" class="w-5 h-5 object-contain" />
          </div>

          <h3 class="font-semibold text-lg mb-2">
            SmartRamp AI (AI-Driven Rollout Optimization)
          </h3>
          <p class="text-white/70 text-sm">
            Rollouts that adjust themselves. AI expands, pauses, or rolls
            back based on real-time metrics.
          </p>
        </div>

        <div class="ai-card">
          <div class="ai-icon mx-auto">
            <img src="/images/explain.png" alt="ExplainFlags AI" class="w-5 h-5 object-contain" />
          </div>

          <h3 class="font-semibold text-lg mb-2">
            ExplainFlags AI (LLM Root-Cause + Insights)
          </h3>
          <p class="text-white/70 text-sm">
            Understand issues instantly with AI-generated, plain-language
            insights tied to your flags.
          </p>
        </div>

        <div class="ai-card">
          <div class="ai-icon mx-auto">
            <img src="/images/autosegment.png" alt="AutoSegment AI" class="w-5 h-5 object-contain" />
          </div>

          <h3 class="font-semibold text-lg mb-2">
            AutoSegment AI (Behavioral Segmentation)
          </h3>
          <p class="text-white/70 text-sm">
            Target the right users automatically. AI builds segments from
            live behavior — no manual rules.
          </p>
        </div>

      </div>

      <p class="text-center text-[#F9A71E] font-semibold mb-10">
        Enterprise Only
      </p>
      
      <div class="max-w-5xl mx-auto border border-white/20 rounded-xl px-6 py-4 flex flex-col md:flex-row items-center justify-between gap-4 bg-white/5 backdrop-blur">
        <p class="text-sm text-white/80">
          Be The First To Try Out Our New AI Features.
        </p>

        <div class="flex w-full md:w-auto gap-3">
          <input
            type="email"
            placeholder="Enter email address"
            class="flex-1 md:w-72 bg-transparent border border-white/20 rounded-lg px-4 py-2 text-sm outline-none"
          />
          <button class="px-5 py-2 rounded-lg font-semibold bg-[#F9A71E] text-black hover:opacity-90 transition">
            Join AI Early Access
          </button>
        </div>
      </div>

    </div>
  </section>
</template>

<style scoped>
.ai-card {
  @apply relative p-6 rounded-2xl border border-white/15 bg-white/5 backdrop-blur;
}

.ai-icon {
  @apply w-9 h-9 flex items-center justify-center rounded-lg bg-white/10 mb-4 text-sm;
}
</style>
