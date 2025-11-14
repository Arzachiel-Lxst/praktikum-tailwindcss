<template>
  <div>
    <Navbar />

    <section
      class="bg-cover bg-center min-h-screen flex items-center justify-center px-4 py-20"
      style="
        background-image: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1447933601403-0c6688de566e?w=1200');
      "
    >
      <div class="text-center text-white max-w-4xl">
        <h1 class="text-4xl md:text-6xl font-bold mb-6 drop-shadow-lg">
          Aroma Nusantara
        </h1>
        <p class="text-xl md:text-2xl mb-12 font-light">
          Menghadirkan Kopi Premium Indonesia ke Pasar Global
        </p>
      </div>
    </section>

    <section class="bg-white py-20 px-6">
      <div class="container mx-auto max-w-6xl">
        <div class="text-center mb-16">
          <h2 class="text-4xl font-bold mb-6 text-amber-900">Tentang Kami</h2>
          <div class="w-24 h-1 bg-amber-600 mx-auto mb-8"></div>
        </div>
        
        <div class="grid md:grid-cols-2 gap-12 mb-16">
          <div>
            <p class="text-lg text-gray-700 leading-relaxed mb-6">
              Aroma Nusantara adalah perusahaan ekspor kopi premium Indonesia yang berdedikasi menghadirkan 
              cita rasa kopi nusantara terbaik ke seluruh dunia. Kami berkomitmen menyediakan kopi berkualitas 
              tinggi dari berbagai daerah di Indonesia dengan standar internasional.
            </p>
            <p class="text-lg text-gray-700 leading-relaxed">
              Sejak awal berdiri, kami fokus pada kualitas premium dan keberlanjutan dalam setiap tahap produksi. 
              Dari pemilihan biji kopi terbaik hingga proses roasting yang sempurna, semua dilakukan dengan 
              standar internasional yang ketat.
            </p>
          </div>
          <div>
            <p class="text-lg text-gray-700 leading-relaxed mb-6">
              Kami bermitra langsung dengan petani kopi lokal di berbagai daerah penghasil kopi terbaik 
              di Indonesia seperti Aceh, Toraja, dan Jawa. Kemitraan ini memastikan kualitas biji kopi 
              terbaik sekaligus mendukung kesejahteraan petani lokal.
            </p>
            <p class="text-lg text-gray-700 leading-relaxed">
              Keberlanjutan adalah prioritas utama kami. Kami mendukung praktik pertanian yang ramah 
              lingkungan dan memastikan kesejahteraan petani mitra. Dengan cara ini, kami tidak hanya 
              mengekspor kopi berkualitas, tetapi juga nilai-nilai positif.
            </p>
          </div>
        </div>
      </div>
    </section>

    <section class="bg-gray-50 py-20 px-6">
      <div class="container mx-auto max-w-6xl">
        <div class="text-center mb-16">
          <h2 class="text-4xl font-bold mb-6 text-amber-900">Produk Kopi Kami</h2>
          <div class="w-24 h-1 bg-amber-600 mx-auto mb-8"></div>
          <p class="text-lg text-gray-600 max-w-2xl mx-auto">
            Kami mengekspor berbagai jenis kopi premium dari seluruh nusantara dengan kualitas terjamin
          </p>
        </div>
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          <div class="bg-white p-8 rounded-xl shadow-lg hover:shadow-2xl transition-shadow duration-300">
            <div class="w-16 h-16 bg-amber-100 rounded-full flex items-center justify-center mb-6 mx-auto">
              <span class="text-3xl">☕</span>
            </div>
            <h3 class="text-2xl font-bold text-amber-900 mb-4 text-center">Arabica</h3>
            <p class="text-gray-600 text-center leading-relaxed">
              Kopi Arabica premium dari dataran tinggi dengan cita rasa kompleks, keasaman seimbang, 
              dan aroma floral yang khas.
            </p>
          </div>

          <div class="bg-white p-8 rounded-xl shadow-lg hover:shadow-2xl transition-shadow duration-300">
            <div class="w-16 h-16 bg-amber-100 rounded-full flex items-center justify-center mb-6 mx-auto">
              <span class="text-3xl">☕</span>
            </div>
            <h3 class="text-2xl font-bold text-amber-900 mb-4 text-center">Robusta</h3>
            <p class="text-gray-600 text-center leading-relaxed">
              Kopi Robusta berkualitas tinggi dengan karakter bold, kafein tinggi, dan crema sempurna 
              untuk espresso.
            </p>
          </div>

          <div class="bg-white p-8 rounded-xl shadow-lg hover:shadow-2xl transition-shadow duration-300">
            <div class="w-16 h-16 bg-amber-100 rounded-full flex items-center justify-center mb-6 mx-auto">
              <span class="text-3xl">🌿</span>
            </div>
            <h3 class="text-2xl font-bold text-amber-900 mb-4 text-center">Gayo Arabica</h3>
            <p class="text-gray-600 text-center leading-relaxed">
              Kopi specialty dari Aceh dengan sertifikasi organik, body kuat, low acidity, 
              dan after taste panjang.
            </p>
          </div>

          <div class="bg-white p-8 rounded-xl shadow-lg hover:shadow-2xl transition-shadow duration-300">
            <div class="w-16 h-16 bg-amber-100 rounded-full flex items-center justify-center mb-6 mx-auto">
              <span class="text-3xl">⭐</span>
            </div>
            <h3 class="text-2xl font-bold text-amber-900 mb-4 text-center">Toraja</h3>
            <p class="text-gray-600 text-center leading-relaxed">
              Kopi premium dari Sulawesi dengan karakteristik earthy, full body, 
              dan kompleksitas rasa tinggi.
            </p>
          </div>
        </div>
      </div>
    </section>

    <section class="bg-white py-20 px-6">
      <div class="container mx-auto max-w-6xl">
        <div class="text-center mb-16">
          <h2 class="text-4xl font-bold mb-6 text-amber-900">Galeri Produksi</h2>
          <div class="w-24 h-1 bg-amber-600 mx-auto mb-8"></div>
        </div>
        
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="group relative overflow-hidden rounded-xl shadow-lg">
            <img
              src="https://images.unsplash.com/photo-1511537190424-bbbab87ac5eb?w=500"
              alt="Coffee Beans"
              class="w-full h-80 object-cover group-hover:scale-110 transition-transform duration-500"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-black/70 to-transparent flex items-end">
              <p class="text-white text-xl font-semibold p-6">Biji Kopi Premium</p>
            </div>
          </div>

          <div class="group relative overflow-hidden rounded-xl shadow-lg">
            <img
              src="https://images.unsplash.com/photo-1514432324607-a09d9b4aefdd?w=500"
              alt="Coffee Production"
              class="w-full h-80 object-cover group-hover:scale-110 transition-transform duration-500"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-black/70 to-transparent flex items-end">
              <p class="text-white text-xl font-semibold p-6">Proses Produksi</p>
            </div>
          </div>

          <div class="group relative overflow-hidden rounded-xl shadow-lg">
            <img
              src="https://images.unsplash.com/photo-1559056199-641a0ac8b55e?w=500"
              alt="Ready to Export"
              class="w-full h-80 object-cover group-hover:scale-110 transition-transform duration-500"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-black/70 to-transparent flex items-end">
              <p class="text-white text-xl font-semibold p-6">Siap Ekspor</p>
            </div>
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
