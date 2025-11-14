<template>
  <div>
    <Navbar />
    <section class="pt-16 bg-gradient-to-br from-blue-600 to-blue-800 text-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20">
        <div class="text-center">
          <h1 class="text-5xl md:text-6xl font-bold mb-6">
            Selamat Datang di bimbelCello
          </h1>
          <p class="text-xl md:text-2xl mb-8 text-blue-100">
            Platform Bimbingan Belajar Online Terpercaya
          </p>
          <p class="text-lg mb-10 text-blue-200 max-w-2xl mx-auto">
            Raih prestasi akademik terbaik dengan metode pembelajaran yang
            efektif dan menyenangkan bersama bimbelCello
          </p>
          <router-link
            to="/contact"
            class="inline-block bg-white text-blue-600 px-8 py-3 rounded-lg font-semibold hover:bg-blue-50 transition-colors shadow-lg">
            Hubungi Kami
          </router-link>
        </div>
      </div>
    </section>
    <section class="py-20 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <h2 class="text-4xl font-bold text-gray-800 mb-4">Mengapa bimbelCello?</h2>
          <p class="text-xl text-gray-600">
            Platform pembelajaran online yang dirancang untuk kesuksesan Anda
          </p>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="bg-white p-8 rounded-lg shadow-md">
            <h3 class="text-2xl font-semibold text-gray-800 mb-3">
              Materi Lengkap
            </h3>
            <p class="text-gray-600">
              Akses materi pembelajaran lengkap untuk semua jenjang pendidikan
              dengan kurikulum terbaru
            </p>
          </div>
          <div class="bg-white p-8 rounded-lg shadow-md">
            <h3 class="text-2xl font-semibold text-gray-800 mb-3">
              Pengajar Berpengalaman
            </h3>
            <p class="text-gray-600">
              Belajar dari pengajar profesional dan berpengalaman yang siap
              membantu kesuksesan akademik Anda
            </p>
          </div>
          <div class="bg-white p-8 rounded-lg shadow-md">
            <h3 class="text-2xl font-semibold text-gray-800 mb-3">
              Fleksibel & Terjangkau
            </h3>
            <p class="text-gray-600">
              Belajar kapan saja, di mana saja dengan harga yang terjangkau
              untuk semua kalangan
            </p>
          </div>
        </div>
      </div>
    </section>
    <Footer />
  </div>
</template>

<script>
import Navbar from '../components/Navbar.vue'
import Footer from '../components/Footer.vue'

export default {
  name: 'Home',
  components: {
    Navbar,
    Footer
  }
}
</script>

