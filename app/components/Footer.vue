<template>
  <footer class="bg-[#F2F3FA] pt-20 pb-10">
    <div class="max-w-7xl mx-auto px-6">


      <div class="grid gap-12 md:grid-cols-4">

        <div>
          <div class="flex items-center gap-2 mb-4">
            <img src="/images/logoo.png" alt="IntelliToggle" class="h-8" />
          </div>

          <p class="text-sm text-gray-600 max-w-xs leading-relaxed mb-4">
            IntelliToggle is built by AORTEM, a company focused on powering scalable,
            multi-platform developer tools.
          </p>

          <div class="flex items-center gap-3">
            <a href="#" class="w-8 h-8 rounded-full bg-[#2B246B] text-white flex items-center justify-center text-sm hover:opacity-80 transition">
              ⓘ
            </a>
          </div>
        </div>

        <div>
          <h4 class="font-semibold text-gray-900 mb-4">Resources</h4>
          <ul class="space-y-3 text-sm text-gray-600">
            <li><a href="#" class="hover:text-black">Why IntelliToggle Is Different</a></li>
            <li><a href="#" class="hover:text-black">Customer Support</a></li>
            <li><a href="#" class="hover:text-black">Terms & Conditions</a></li>
            <li><a href="#" class="hover:text-black">Privacy Policy</a></li>
          </ul>
        </div>

        <div>
          <h4 class="font-semibold text-gray-900 mb-4">Company</h4>
          <ul class="space-y-3 text-sm text-gray-600">
            <li><a href="#" class="hover:text-black">Pricing</a></li>
            <li><a href="#" class="hover:text-black">Documentation</a></li>
            <li><a href="#" class="hover:text-black">About Us</a></li>
          </ul>
        </div>

        <div>
          <h4 class="font-semibold text-gray-900 mb-4">Subscribe to Newsletter</h4>

          <div class="flex w-full max-w-sm">
            <input
              type="email"
              placeholder="Enter email address"
              class="w-full px-4 py-2 text-sm rounded-l-lg border border-gray-200 outline-none"
            />
            <button
              class="px-4 py-2 text-sm font-semibold rounded-r-lg bg-[#F9A71E] text-black hover:opacity-90 transition"
            >
              Subscribe
            </button>
          </div>
        </div>

      </div>

      <div class="mt-16 pt-6 border-t border-gray-200 text-sm text-gray-500 text-center">
        © {{ new Date().getFullYear() }} IntelliToggle. All rights reserved.
      </div>

    </div>
  </footer>
</template>
