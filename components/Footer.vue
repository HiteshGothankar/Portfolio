<script setup>
const socials = [
  {
    label: "GitHub",
    href: "https://github.com/HiteshGothankar",
    icon: "/images/github.png",
  },
  {
    label: "LinkedIn",
    href: "https://www.linkedin.com/in/hitesh-gothankar",
    icon: "/images/linkedin.png",
  },
  {
    label: "Email",
    href: "mailto:gothankarhitesh05@gmail.com",
    icon: "/images/Email.png",
  },
];
</script>

<template>
  <footer
    class="relative w-full overflow-hidden bg-[#0a0a0a] border-t border-white/10"
  >
    <!-- orange glow -->
    <!-- <div
      class="pointer-events-none absolute -top-24 left-1/2 -translate-x-1/2 w-[500px] h-[200px] rounded-full bg-[#ff6b35]/20 blur-[100px]"
    ></div> -->

    <!-- top accent line -->
    <div
      class="absolute top-0 left-0 h-px w-full bg-gradient-to-r from-transparent via-[#ff6b35] to-transparent"
    ></div>

    <div class="relative mx-auto max-w-6xl px-6 pt-14 pb-10">
      <!-- heading -->
      <h2
        class="text-center font-extrabold uppercase leading-none tracking-tight text-4xl md:text-6xl lg:text-7xl text-white"
      >
        Let's
        <span
          class="text-transparent"
          style="-webkit-text-stroke: 1.5px #ff6b35"
        >
          Connect
        </span>
      </h2>

      <p
        class="mx-auto mt-4 max-w-md text-center text-sm md:text-base text-gray-400"
      >
        Have a project in mind or just want to say hi? My inbox is always open.
      </p>

      <!-- social links -->
      <div class="mt-10 flex justify-center gap-4 md:gap-5">
        <a
          v-for="s in socials"
          :key="s.label"
          :href="s.href"
          target="_blank"
          rel="noopener noreferrer"
          :aria-label="s.label"
          class="group flex items-center justify-center gap-2 border border-white/10 bg-white/[0.03] px-4 py-2.5 font-mono text-[11px] md:text-xs uppercase tracking-widest text-gray-300 transition-all duration-300 hover:-translate-y-1 hover:border-[#ff6b35] hover:text-[#ff6b35] hover:shadow-[0_0_20px_rgba(255,107,53,0.25)]"
        >
          <img
            :src="s.icon"
            alt=""
            class="mb-0.5 md:mb-0 h-4 w-4 object-contain brightness-0 invert opacity-70 transition-all duration-300 group-hover:opacity-100"
          />
          {{ s.label }}
        </a>
      </div>
    </div>

    <!-- bottom status bar -->
    <div class="relative border-t border-white/10 bg-black/60">
      <div
        class="mx-auto flex max-w-6xl flex-col items-center justify-center gap-2 px-6 py-4 font-mono text-[10px] md:text-xs uppercase tracking-widest text-gray-500 md:flex-row"
      >
        <span>
          Designed &amp; built by
          <span class="text-[#ff6b35]">Hitesh</span> &copy;
          {{ new Date().getFullYear() }}
        </span>
      </div>
    </div>
  </footer>
</template>
