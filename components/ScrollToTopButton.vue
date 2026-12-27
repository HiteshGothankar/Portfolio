<template>
  <div
    v-if="showButton"
    class="fixed bottom-7 right-4 md:bottom-10 md:right-5 z-50 rounded-full"
  >
    <!-- spinning dashed ring -->
    <span
      aria-hidden="true"
      class="pointer-events-none absolute inset-0 rounded-full border-2 border-dashed border-[#ff6b35]/50 animate-[spin_20s_linear_infinite] motion-reduce:animate-none"
    ></span>

    <button
      @click="scrollToTop"
      aria-label="Scroll to top"
      class="relative m-2 flex h-8 w-8 md:h-9 md:w-9 items-center justify-center rounded-full bg-[#ff6b35]/90 font-bold text-white shadow-md transition cursor-pointer"
    >
      <img src="/images/icons/arrowhead-up.png" class="p-1" alt="" />
    </button>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const showButton = ref(false);

function scrollToTop() {
  window.scrollTo({ top: 0, behavior: "smooth" });
}

function checkScroll() {
  showButton.value = window.scrollY > 200;
}

onMounted(() => {
  window.addEventListener("scroll", checkScroll);
});

onUnmounted(() => {
  window.removeEventListener("scroll", checkScroll);
});
</script>
