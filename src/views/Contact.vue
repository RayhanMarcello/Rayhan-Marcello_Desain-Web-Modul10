<template>
  <div>
    <Navbar />
    <section
      class="pt-16 bg-gradient-to-br from-blue-600 to-blue-800 text-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20">
        <div class="text-center">
          <h1 class="text-5xl md:text-6xl font-bold mb-6">Hubungi Kami</h1>
          <p class="text-xl md:text-2xl mb-8 text-blue-100">
            Kami siap membantu Anda
          </p>
        </div>
      </div>
    </section>
    <section class="py-20 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold text-gray-800 mb-6">
              Informasi Kontak
            </h2>
            <div class="space-y-4">
              <div>
                <h3 class="text-lg font-semibold text-gray-700 mb-2">Email</h3>
                <p class="text-gray-600">info@bimbelcello.com</p>
              </div>
              <div>
                <h3 class="text-lg font-semibold text-gray-700 mb-2">
                  Telepon
                </h3>
                <p class="text-gray-600">+62 569 286 9949</p>
              </div>
              <div>
                <h3 class="text-lg font-semibold text-gray-700 mb-2">Alamat</h3>
                <p class="text-gray-600">
                  Jl. batakan <br />
                  Balikpapan timur, Kota Balikpapan<br />
                  Indonesia
                </p>
              </div>
              <div>
                <h3 class="text-lg font-semibold text-gray-700 mb-2">
                  Jam Operasional
                </h3>
                <p class="text-gray-600">
                  Senin - Jumat: 08:00 - 17:00 WIB<br />
                  Sabtu: 09:00 - 15:00 WIB<br />
                  Minggu: Tutup
                </p>
              </div>
            </div>
          </div>
          <div>
            <h2 class="text-3xl font-bold text-gray-800 mb-6">Lokasi Kami</h2>
            <div class="rounded-lg overflow-hidden shadow-lg">
              <iframe
                :src="mapUrl"
                width="100%"
                height="400"
                style="border: 0"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                class="w-full h-96">
              </iframe>
            </div>
            <p class="text-sm text-gray-500 mt-2">
              <a
                :href="mapLink"
                target="_blank"
                rel="noopener noreferrer"
                class="text-blue-600 hover:text-blue-800">
                Buka di Google Maps
              </a>
            </p>
          </div>
        </div>
      </div>
    </section>
    <Footer />
  </div>
</template>

<script>
import Navbar from "../components/Navbar.vue";
import Footer from "../components/Footer.vue";
import { computed } from "vue";

export default {
  name: "Contact",
  components: {
    Navbar,
    Footer,
  },
  setup() {
    const address = "Jl. batakan, Balikpapan timur, Kota Balikpapan, Indonesia";
    const encodedAddress = encodeURIComponent(address);

    const mapUrl = computed(() => {
      return `https://www.google.com/maps?q=${encodedAddress}&output=embed`;
    });

    const mapLink = computed(() => {
      return `https://www.google.com/maps/search/?api=1&query=${encodedAddress}`;
    });

    return {
      mapUrl,
      mapLink,
    };
  },
};
</script>
