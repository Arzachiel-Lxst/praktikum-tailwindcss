<template>
  <nav class="bg-amber-900 text-white p-4 shadow">
    <div class="container mx-auto flex justify-between items-center">
      <h1 class="font-bold text-xl">Aroma Nusantara</h1>
      <ul class="flex gap-4 md:gap-6">
        <li>
          <router-link 
            to="/" 
            class="hover:text-yellow-300 transition-colors" 
            active-class="text-yellow-300 font-semibold"
          >
            Home
          </router-link>
        </li>
        <li>
          <router-link 
            to="/contact" 
            class="hover:text-yellow-300 transition-colors" 
            active-class="text-yellow-300 font-semibold"
          >
            Contact
          </router-link>
        </li>
      </ul>
    </div>
  </nav>
</template>
