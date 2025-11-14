<template>
  <div>
    <Navbar />

    <!-- HERO -->
    <section class="bg-amber-800 text-white py-20 text-center">
      <h1 class="text-5xl font-bold">Tentang Aroma Nusantara</h1>
      <p class="mt-2">Mengekspor Kopi Premium Indonesia ke Seluruh Dunia</p>
    </section>

    <!-- ABOUT CONTENT -->
    <section class="container mx-auto py-16 px-6">
      <!-- Sejarah -->
      <div class="mb-12">
        <h2 class="text-3xl font-bold text-amber-900 mb-4">Sejarah Perusahaan</h2>
        <p class="text-lg text-gray-700 leading-relaxed mb-4">
          Aroma Nusantara didirikan dengan visi untuk memperkenalkan kekayaan cita rasa kopi Indonesia ke pasar global. 
          Sejak awal berdiri, kami fokus pada kualitas premium dan keberlanjutan dalam setiap tahap produksi. 
          Dari pemilihan biji kopi terbaik hingga proses roasting yang sempurna, semua dilakukan dengan standar internasional.
        </p>
        <p class="text-lg text-gray-700 leading-relaxed">
          Kami bermitra langsung dengan petani kopi lokal di berbagai daerah penghasil kopi terbaik di Indonesia seperti Aceh, Toraja, dan Jawa. 
          Kemitraan ini memastikan kualitas biji kopi terbaik sekaligus mendukung kesejahteraan petani lokal.
        </p>
      </div>

      <!-- Produk Kopi -->
      <div class="mb-12">
        <h2 class="text-3xl font-bold text-amber-900 mb-4">
          Jenis Kopi yang Kami Ekspor
        </h2>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <div class="bg-amber-50 p-6 rounded-lg shadow">
            <h3 class="text-xl font-bold text-amber-800 mb-2">Arabica</h3>
            <p class="text-gray-700">
              Kopi Arabica premium dari dataran tinggi Indonesia dengan cita rasa kompleks, 
              keasaman seimbang, dan aroma floral yang khas. Cocok untuk specialty coffee market.
            </p>
          </div>
          <div class="bg-amber-50 p-6 rounded-lg shadow">
            <h3 class="text-xl font-bold text-amber-800 mb-2">Robusta</h3>
            <p class="text-gray-700">
              Kopi Robusta berkualitas tinggi dengan karakter bold, kafein tinggi, dan crema yang sempurna. 
              Ideal untuk espresso dan blend komersial.
            </p>
          </div>
          <div class="bg-amber-50 p-6 rounded-lg shadow">
            <h3 class="text-xl font-bold text-amber-800 mb-2">Gayo Arabica</h3>
            <p class="text-gray-700">
              Kopi specialty dari Aceh dengan sertifikasi organik. Memiliki body yang kuat, 
              low acidity, dan after taste yang panjang.
            </p>
          </div>
          <div class="bg-amber-50 p-6 rounded-lg shadow">
            <h3 class="text-xl font-bold text-amber-800 mb-2">Toraja</h3>
            <p class="text-gray-700">
              Kopi premium dari Sulawesi dengan karakteristik earthy, full body, 
              dan kompleksitas rasa yang tinggi. Sangat diminati pasar internasional.
            </p>
          </div>
        </div>
      </div>

      <!-- Nilai Perusahaan -->
      <div class="mb-12">
        <h2 class="text-3xl font-bold text-amber-900 mb-4">
          Komitmen Kami
        </h2>
        <p class="text-lg text-gray-700 leading-relaxed mb-4">
          Aroma Nusantara berkomitmen untuk memberikan yang terbaik bagi pelanggan global kami. 
          Setiap batch kopi melalui quality control ketat untuk memastikan konsistensi rasa dan kualitas. 
          Kami menggunakan teknologi modern dalam proses produksi sambil tetap mempertahankan kearifan lokal dalam pemilihan biji kopi.
        </p>
        <p class="text-lg text-gray-700 leading-relaxed">
          Keberlanjutan adalah prioritas utama kami. Kami mendukung praktik pertanian yang ramah lingkungan 
          dan memastikan kesejahteraan petani mitra. Dengan cara ini, kami tidak hanya mengekspor kopi berkualitas, 
          tetapi juga nilai-nilai positif yang mendukung komunitas lokal dan lingkungan.
        </p>
      </div>

      <!-- Image Gallery -->
      <div>
        <h2 class="text-3xl font-bold text-amber-900 mb-4">Galeri Kopi</h2>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <div class="overflow-hidden rounded-lg shadow-lg">
            <img
              src="https://images.unsplash.com/photo-1511537190424-bbbab87ac5eb?w=500"
              alt="Biji Kopi Premium"
              class="w-full h-64 object-cover hover:scale-110 transition-transform duration-300"
            />
            <p class="text-center py-2 bg-amber-100 font-semibold">
              Biji Kopi Premium
            </p>
          </div>
          <div class="overflow-hidden rounded-lg shadow-lg">
            <img
              src="https://images.unsplash.com/photo-1447933601403-0c6688de566e?w=500"
              alt="Proses Roasting"
              class="w-full h-64 object-cover hover:scale-110 transition-transform duration-300"
            />
            <p class="text-center py-2 bg-amber-100 font-semibold">
              Proses Roasting
            </p>
          </div>
          <div class="overflow-hidden rounded-lg shadow-lg">
            <img
              src="https://images.unsplash.com/photo-1559056199-641a0ac8b55e?w=500"
              alt="Kopi Siap Ekspor"
              class="w-full h-64 object-cover hover:scale-110 transition-transform duration-300"
            />
            <p class="text-center py-2 bg-amber-100 font-semibold">
              Kopi Siap Ekspor
            </p>
          </div>
        </div>
      </div>
    </section>

    <Footer />
  </div>
</template>

<script setup>
import Footer from "../components/Footer.vue";
import Navbar from "../components/Navbar.vue";
</script>
