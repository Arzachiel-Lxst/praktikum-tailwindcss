<template>
  <div>
    <Navbar />

    <section 
      class="bg-cover bg-center py-32 px-4 relative"
      style="
        background-image: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=1200');
      "
    >
      <div class="container mx-auto text-center text-white max-w-4xl">
        <h1 class="text-4xl md:text-6xl font-bold mb-6">Hubungi Kami</h1>
        <p class="text-lg md:text-xl font-light">
          Dapatkan penawaran terbaik untuk kopi ekspor berkualitas premium
        </p>
      </div>
    </section>

    <section class="bg-white py-20 px-6">
      <div class="container mx-auto max-w-6xl">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold text-amber-900 mb-8">Informasi Kontak</h2>
            
            <div class="space-y-6">
              <div class="flex items-start">
                <div class="w-12 h-12 bg-amber-100 rounded-lg flex items-center justify-center flex-shrink-0 mr-4">
                  <span class="text-2xl">📧</span>
                </div>
                <div>
                  <h3 class="font-bold text-lg text-gray-800 mb-1">Email</h3>
                  <p class="text-gray-600">export@aromanusantara.co.id</p>
                  <p class="text-gray-600">info@aromanusantara.co.id</p>
                </div>
              </div>

              <div class="flex items-start">
                <div class="w-12 h-12 bg-amber-100 rounded-lg flex items-center justify-center flex-shrink-0 mr-4">
                  <span class="text-2xl">📞</span>
                </div>
                <div>
                  <h3 class="font-bold text-lg text-gray-800 mb-1">Telepon</h3>
                  <p class="text-gray-600">+62 21 5555 8888</p>
                  <p class="text-gray-600">+62 812 9999 7777 (WhatsApp)</p>
                </div>
              </div>

              <div class="flex items-start">
                <div class="w-12 h-12 bg-amber-100 rounded-lg flex items-center justify-center flex-shrink-0 mr-4">
                  <span class="text-2xl">📍</span>
                </div>
                <div>
                  <h3 class="font-bold text-lg text-gray-800 mb-1">Alamat</h3>
                  <p class="text-gray-600">Jakarta Pusat, DKI Jakarta</p>
                  <p class="text-gray-600">Indonesia 10110</p>
                </div>
              </div>

              <div class="flex items-start">
                <div class="w-12 h-12 bg-amber-100 rounded-lg flex items-center justify-center flex-shrink-0 mr-4">
                  <span class="text-2xl">🕐</span>
                </div>
                <div>
                  <h3 class="font-bold text-lg text-gray-800 mb-1">Jam Operasional</h3>
                  <p class="text-gray-600">Senin - Jumat: 08.00 - 17.00 WIB</p>
                  <p class="text-gray-600">Sabtu: 08.00 - 12.00 WIB</p>
                </div>
              </div>
            </div>

            <div class="mt-10 p-6 bg-amber-50 rounded-xl">
              <h3 class="font-bold text-xl text-amber-900 mb-3">Mengapa Memilih Kami?</h3>
              <ul class="space-y-2 text-gray-700">
                <li class="flex items-center">
                  <span class="text-amber-600 mr-2">✓</span>
                  Kualitas kopi premium terjamin
                </li>
                <li class="flex items-center">
                  <span class="text-amber-600 mr-2">✓</span>
                  Sertifikasi internasional
                </li>
                <li class="flex items-center">
                  <span class="text-amber-600 mr-2">✓</span>
                  Pengiriman tepat waktu
                </li>
                <li class="flex items-center">
                  <span class="text-amber-600 mr-2">✓</span>
                  Harga kompetitif
                </li>
              </ul>
            </div>
          </div>

          <div>
            <h2 class="text-3xl font-bold text-amber-900 mb-8">Lokasi Kami</h2>
            <div class="rounded-xl overflow-hidden shadow-2xl">
              <iframe
                class="w-full h-96"
                src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d126920.2!2d106.8456!3d-6.2088!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2e69f3e945e34b9d%3A0x5371bf0fdad786a2!2sJakarta%2C%20Indonesia!5e0!3m2!1sen!2sid!4v1234567890"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
              >
              </iframe>
            </div>

            <div class="mt-8 p-6 bg-gradient-to-br from-amber-800 to-amber-900 text-white rounded-xl">
              <h3 class="font-bold text-xl mb-3">Tertarik Bekerjasama?</h3>
              <p class="mb-4 text-amber-100">
                Hubungi kami sekarang untuk mendapatkan penawaran khusus dan katalog produk lengkap.
              </p>
              <a 
                href="mailto:export@aromanusantara.co.id" 
                class="inline-block bg-white text-amber-900 font-semibold px-6 py-3 rounded-lg hover:bg-amber-100 transition-colors"
              >
                Kirim Email
              </a>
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
