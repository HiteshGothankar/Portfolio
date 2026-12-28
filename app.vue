<script setup>

useHead({
  title: "Hitesh Gothankar | Portfolio",
  meta: [
    {
      name: "Hitesh Gothankar | Portfolio",
      content: `Hitesh's Portfolio website`,
    },
  ],
  link: [
    {
      rel: "stylesheet",
      href: "https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap", //Poppins font
    },
  ],
});

import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { ArrowRight } from "lucide-vue-next";
import { onMounted } from "vue";

// gsap code
gsap.registerPlugin(ScrollTrigger);

// refs for gsap animations
const skills = ref(null);
const about = ref(null);
const myname = ref(null);
const mylastname = ref(null);

// Code for experience section
let observer;

onMounted(() => {
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        const el = entry.target;
        if (entry.isIntersecting) {
          el.classList.add("show-animation");
          observer.unobserve(el); // Animate once and stop watching
        }
      });
    },
    {
      threshold: 0.1,
    },
  );

  const elements = document.querySelectorAll(".tlcontainer");
  elements.forEach((el) => observer.observe(el));

  // name gsap code
  const tlname = gsap.timeline({ delay: 0.8 });

  tlname.from(myname.value, {
    x: -10,
    opacity: 0,
    duration: 1,
    ease: "linear",
  }).from(
    mylastname.value,
    {
      x: -10,
      opacity: 0,
      duration: 1,
      ease: "linear",
    },
  );

  
  // skills section gsap code
  const tl = gsap.timeline({
    scrollTrigger: {
      trigger: skills.value,
      start: "top 50%",
      delay: 1,
      // markers: true,
    },
  });

  tl.from(".skills_content", {
    y: 15,
    opacity: 0,
    duration: 2,
    ease: "ease",
    // delay: 0.1,
    stagger: 0.2,
  });

  // about section gsap code
  const tle = gsap.timeline({
    scrollTrigger: {
      trigger: about.value,
      start: "top 50%",
      // markers: true,
    },
  });

  tle
    .from(
      ".about-text",
      {
        x: 15,
        opacity: 0,
        duration: 0.8,
        ease: "in",
      },
      "-=0.3",
    )
    .from(
      ".contact-button",
      {
        x: 15,
        opacity: 0,
        duration: 0.8,
        ease: "in",
      },
      "-=0.3",
    );
});

const onMove = (e) => {
  const el = e.currentTarget;
  const r = el.getBoundingClientRect();
  el.style.setProperty("--x", `${e.clientX - r.left}px`);
  el.style.setProperty("--y", `${e.clientY - r.top}px`);
};

const steps = [
  {
    id: '01',
    title: 'Discover',
    tag: 'UNDERSTAND',
    desc: 'Understand the goals, audience and requirements before touching any code.',
  },
  {
    id: '02',
    title: 'Design',
    tag: 'PLAN',
    desc: 'Turn ideas into a clear layout, spacing and visual direction.',
  },
  {
    id: '03',
    title: 'Build',
    tag: 'CODE',
    desc: 'Write clean, reusable, responsive components with Vue or React.',
  },
  {
    id: '04',
    title: 'Animate',
    tag: 'POLISH',
    desc: 'Add smooth GSAP motion and interactions that make the UI feel alive.',
  },
  {
    id: '05',
    title: 'Ship',
    tag: 'DEPLOY',
    desc: 'Test across devices, optimise performance and launch.',
  },
]

const experiences = [
  {
    date: 'April 2025 - Present',
    role: 'Web Developer',
    company: 'Bricsa Consulting Pvt. Ltd.',
    current: true,
  },
  {
    date: 'Dec 2024 - Jan 2025',
    role: 'Frontend Developer',
    company: 'Bonum eDesign LLP',
    current: false,
  },
]

const projects = [
  {
    number:"PROJECT_01",
    title:"AirPods Max",
    image:"/images/AirPods-Max.jpg",
    stack:["React","Tailwind","GSAP"],
    github:"https://github.com/HiteshGothankar/airpods-max-clone",
    live:"https://airpods-max-clone-lilac.vercel.app/",
  },
  {
    number:"PROJECT_02",
    title:"Spylt",
    image:"/images/spylt.png",
    stack:["React","Tailwind","GSAP"],
    github:"https://github.com/HiteshGothankar/SPYLT",
    live:"https://animated-spylt.vercel.app/",
  },
  {
    number:"PROJECT_03",
    title:"NoteGrid",
    image:"/images/NoteGrid.jpg",
    stack:["MERN Stack","Tailwind"],
    github:"https://github.com/HiteshGothankar/MERN_NOTES_APP",
    live:"https://mern-notes-app-kohl.vercel.app/login",
  }
]

// clean up
onBeforeUnmount(() => {
  const elements = document.querySelectorAll(".tlcontainer");
  elements.forEach((el) => observer?.unobserve(el));
  observer?.disconnect();
});
</script>

<template>
  <div class="relative w-full min-h-screen grid-background">
    <div class="relative z-10 min-h-screen px-3 md:px-2">

      <Navbar />
      <CustomCursor />

      <!-- Hero Section -->
      <section id="home">
        <div class="min-h-screen overflow-hidden pb-10 lg:pb-0">
          <!-- Main Content -->
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div
              class="grid grid-cols-1 lg:grid-cols-2 gap-0 lg:gap-12 items-center justify-center min-h-[80vh]"
            >
              <!-- left content -->
              <div class="text-left order-2 lg:order-1 mt-10 md:mt-12 lg:mt-0">
                <div class="space-y-0 md:space-y-2">
                  <div
                    class="flex justify-between items-center gap-2.5 mt-4 md:mt-0 w-fit"
                  >
                    <div class="w-[2px] h-3.5 bg-[#ff6b35] rounded-md"></div>
                    <div class="text-[11px] lg:text-xs text-[#ff6b35] tracking-widest">
                      SYSTEM STATUS : AVAILABLE FOR FREELANCE
                    </div>
                  </div>
                  
                  <h1
                    ref="myname"
                    class="text-5xl md:text-7xl xl:text-7xl font-bold mt-6 text-white uppercase"
                  >
                    Hitesh
                  </h1>
                  <h1
                    ref="mylastname"
                    class="outline-text text-[44px] md:text-6xl xl:text-7xl font-bold mt-2 leading-none uppercase"
                  >
                    Gothankar
                  </h1>

                  <div class="w-18 md:w-22 h-[6px] bg-[#ff6b35] mt-3 mb-6"></div>

                  <h3 class="text-sm md:text-[13px] text-white/80 mb-5 md:mb-2">
                    //&nbsp;&nbsp;ROLE_DEFINITION
                  </h3>

                  <p
                    class="mb-6 md:mb-7 mx-auto text-white/50 text-sm md:text-[16px] font-normal"
                  >
                    Driven by a passion for clean code and compelling design,
                    creating responsive and engaging user interfaces that adapt
                    beautifully across devices with precision and creativity.
                  </p>
                </div>

                <div>
                  <div
                    class="group w-fit text-xs md:text-[14px] tracking-wider font-semibold px-4 md:px-7 py-2.5 bg-[#ff6b35] hover:bg-transparent hover:text-white text-[#101114] hover:outline-1 hover:outline-gray-300 backdrop-blur-2xl transition-all duration-300"
                  >
                    <a
                      class="flex justify-center items-center gap-3"
                      href="mailto:gothankarhitesh05@gmail.com"
                    >
                      <h1>CONTACT ME</h1>
                      <ArrowRight
                        class="group-hover:-rotate-45 transition-all duration-300"
                        :size="17"
                      />
                    </a>
                  </div>
                </div>
              </div>

              <div
                class="order-1 lg:order-2 group relative mx-auto mt-8 lg:mt-6 size-56 md:size-72 lg:size-96"
              >

                <!-- rotating dashed HUD ring -->
                <div
                  class="absolute -inset-4 rounded-full border border-dashed border-[#ff6b35]/50 animate-[spin_40s_linear_infinite] motion-reduce:animate-none"
                ></div>

                <!-- thin static outer ring -->
                <div
                  class="absolute -inset-8 rounded-full border border-white/5"
                ></div>

                <!-- circle: background + clipped body -->
                <div class="relative size-full overflow-hidden rounded-full">
                  <!-- orange floor glow -->
                  <div
                    class="absolute inset-0 bg-linear-to-t from-[#ff6b35]/30 via-[#ff6b35]/20 to-[#ff6b35]/5"
                  ></div>

                  <img
                    src="/images/hero-image.png"
                    alt="Hitesh, frontend developer"
                    width="480"
                    height="480"
                    fetchpriority="high"
                    class="absolute bottom-0 left-1/2 w-[100%] max-w-none -translate-x-1/2 object-contain transition-transform duration-700 ease-out group-hover:scale-[1.03]"
                  />
                </div>

                <!-- floating glass chips -->
                <div
                  class="flex absolute -left-9 lg:-left-6 top-1/4 items-center gap-2 rounded-full border border-white/10 bg-white/5 px-3 py-1 lg:py-1.5 text-[9px] md:text-[10px] lg:text-[11px] font-medium tracking-widest text-white/80 backdrop-blur-md animate-float"
                >
                  <span class="size-1 mb-0.5 lg:mb-0 lg:size-1.5 rounded-full bg-[#ff6b35]"></span>
                  REACTJS
                </div>
                <div
                  class="flex absolute -right-12 lg:-right-15 top-1/2 items-center gap-2 rounded-full border border-white/10 bg-white/5 px-3 py-1 lg:py-1.5 text-[9px] md:text-[10px] lg:text-[11px] font-medium tracking-widest text-white/80 backdrop-blur-md animate-float [animation-delay:-2s]"
                >
                  <span class="size-1 mb-0.5 lg:mb-0 lg:size-1.5 rounded-full bg-[#ff6b35]"></span>
                  OPEN TO WORK
                </div>
                <div
                  class="flex absolute bottom-10 -left-10 lg:-left-2 items-center gap-2 rounded-full border border-white/10 bg-white/5 px-3 py-1 lg:py-1.5 text-[9px] md:text-[10px] lg:text-[11px] font-medium tracking-widest text-white/80 backdrop-blur-md animate-float [animation-delay:-4s]"
                >
                  <span class="size-1 mb-0.5 lg:mb-0 lg:size-1.5 rounded-full bg-[#ff6b35]"></span>
                  BASED IN INDIA
                </div>
              </div>
            </div>

            <!-- animate scroll dot -->
            <div
              class="hidden lg:flex flex-col gap-4 mt-10 justify-center items-center relative lg:bottom-9 xl:bottom-7"
            >
              <div
                class="h-[35px] w-[22px] border-1 border-gray-600 rounded-3xl flex justify-center cursor-pointer bg-transparent p-2"
              >
                <div
                  class="h-[4px] w-[3px] rounded-full bg-gray-600 animate-scroll-dot"
                ></div>
              </div>
              <div>
                <h6 class="text-gray-600 tracking-widest text-xs">SCROLL</h6>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <span id="about" class="mt-[-100px] pb-[100px] block">&nbsp;</span>
      <section class="about">
        <div class="overflow-hidden pb-17 lg:pb-30">
          <div class="max-w-7xl h-auto mx-auto px-4 sm:px-6 lg:px-8">
            <div class="mb-12">
              <p
                class="mb-3 flex items-center gap-3 font-mono text-xs tracking-[0.3em] text-[#ffffff]"
              >
                <span class="h-4 w-0.5 bg-[#ff6b35]"></span>
                01 // ABOUT ME
                <span
                  class="h-px w-24 bg-linear-to-r from-[#ff6b35]/60 to-transparent"
                ></span>
              </p>
            </div>
            <div
              ref="about"
              class="flex flex-col lg:flex-row gap-8 lg:gap-12 xl:gap-15 items-center justify-center"
            >
              <!-- Outer gradient border wrapper -->
              <div class="group relative mx-auto w-full max-w-lg lg:mx-0">

                <div
                  class="relative overflow-hidden rounded-xl border border-white/10 bg-[#0d0d10]/90 shadow-[0_10px_50px_-20px_rgba(255,107,53,0.3)] backdrop-blur-md"
                >
                  <!-- title bar -->
                  <div
                    class="flex items-center gap-2 border-b border-white/10 bg-white/[0.03] px-4 py-3"
                  >
                    <span class="size-3 rounded-full bg-[#ff5f56]"></span>
                    <span class="size-3 rounded-full bg-[#ffbd2e]"></span>
                    <span class="size-3 rounded-full bg-[#27c93f]"></span>
                    <span
                      class="ml-3 font-mono text-xs tracking-wider text-white/40"
                      >~/hitesh/about.js</span
                    >
                  </div>

                  <!-- code -->
                  <pre
                    class="overflow-x-auto p-5 font-mono text-[12px] leading-6 text-white/80 sm:text-[13px]"
                  ><code><span class="text-white/30">// who am i</span>
<span class="text-[#ff6b35]">const</span> <span class="text-sky-300">developer</span> = {
  name: <span class="text-amber-300">"Hitesh Gothankar"</span>,
  role: <span class="text-amber-300">"Frontend Developer"</span>,
  focus: [<span class="text-amber-300">"Clean Code"</span>, <span class="text-amber-300">"Responsive UI"</span>],
  freelance: <span class="text-purple-400">true</span>,
};

<span class="text-[#ff6b35]">function</span> <span class="text-sky-300">aboutMe</span>() {
  <span class="text-[#ff6b35]">return</span> <span class="text-amber-300">"Building interfaces that feel alive."</span>;
}

<span class="text-emerald-400">$</span> node about.js
<span class="text-white/50">&gt;</span> Building interfaces that feel alive.<span class="ml-0.5 inline-block h-4 w-1 translate-y-0.5 animate-pulse bg-gray-500"></span></code></pre>
                </div>
              </div>

              <div class="w-full xl:w-[65%]">
                <div class="about-text space-y-1 xl:space-y-2">
                  <h1 class="text-3xl lg:text-4xl xl:text-5xl font-semibold text-gray-300">
                    Hi I'm Hitesh,
                  </h1>
                  <p
                    class="text-gray-400 font-normal text-sm md:text-lg lg:text-[17px] mb-3 xl:mb-4"
                  >
                    a passionate Frontend Developer with hands-on experience in
                    building dynamic and responsive web applications. I
                    specialize in modern JavaScript frameworks like React.js,
                    Vue.js, and Nuxt.js.
                  </p>

                  <p
                    class="text-gray-400 font-normal text-sm md:text-lg lg:text-[17px] mb-5 xl:mb-7"
                  >
                    I enjoy working on interactive UI designs and animations,
                    often leveraging GSAP to bring interfaces to life. Staying
                    current with evolving frontend technologies is a key part of
                    my workflow. I’m always eager to take on new challenges that
                    push the boundaries of creativity and code.
                  </p>
                </div>

                <div class="contact-button">
                  <div
                    class="group w-fit text-xs md:text-[14px] tracking-wider font-semibold px-4 md:px-7 py-2.5 bg-[#ff6b35] hover:bg-transparent hover:text-white text-[#101114] hover:outline-1 hover:outline-gray-300 backdrop-blur-2xl transition-all duration-300"
                  >
                    <a
                      class="flex justify-center items-center gap-3"
                      href="mailto:gothankarhitesh05@gmail.com"
                    >
                      <h1>CONTACT ME</h1>
                      <ArrowRight
                        class="group-hover:-rotate-45 transition-all duration-300"
                        :size="17"
                      />
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Techstack -->
      <span id="techstack" class="mt-[-100px] pb-[100px] block">&nbsp;</span>
      <section class="Techstack">
        <div class="overflow-hidden pb-17 lg:pb-30">
          <div class="max-w-7xl h-auto mx-auto px-4 sm:px-6 lg:px-8">
            <div class="mb-12">
              <p
                class="mb-3 flex items-center gap-3 font-mono text-xs tracking-[0.3em] text-[#ffffff]"
              >
                <span class="h-4 w-0.5 bg-[#ff6b35]"></span>
                02 // TECHSTACK
                <span
                  class="h-px w-24 bg-linear-to-r from-[#ff6b35]/60 to-transparent"
                ></span>
              </p>
            </div>

            <div
              ref="skills"
              class="flex flex-wrap justify-center gap-8"
            >
              <div class="skills_content relative group flex justify-center">
                <div
                  class="bg-transparent bg-clip-padding backdrop-filter bg-opacity-40 backdrop-blur-md size-20 lg:size-22 xl:size-23 p-4 rounded-lg border-2 border-[#fc490b] shadow-[0_0_15px_3px_rgba(252,73,11,0.25)]"
                >
                  <img src="./public/images/icons/html-5.png" alt="" />
                  <div
                    class="absolute left-1/2 -translate-x-1/2 bottom-full mb-2 px-3 py-1 rounded outline outline-gray-700 bg-black text-white text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap z-10"
                  >
                    HTML
                  </div>
                </div>
              </div>

              <div class="skills_content relative group flex justify-center">
                <div
                  class="bg-transparent bg-clip-padding backdrop-filter bg-opacity-40 backdrop-blur-md size-20 lg:size-22 xl:size-23 p-4 rounded-lg border-2 border-[#2196f3] shadow-[0_0_15px_3px_rgba(33,150,243,0.25)]"
                >
                  <img src="./public/images/icons/css-3.png" alt="" />
                  <div
                    class="absolute left-1/2 -translate-x-1/2 bottom-full mb-2 px-3 py-1 rounded outline outline-gray-700 bg-black text-white text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap z-10"
                  >
                    CSS
                  </div>
                </div>
              </div>

              <div class="skills_content relative group flex justify-center">
                <div
                  class="bg-transparent bg-clip-padding backdrop-filter bg-opacity-40 backdrop-blur-md size-20 lg:size-22 xl:size-23 p-4 rounded-lg border-2 border-[#f1db4f] shadow-[0_0_15px_3px_rgba(241,219,79,0.25)]"
                >
                  <img src="./public/images/icons/js.png" alt="" />
                  <div
                    class="absolute left-1/2 -translate-x-1/2 bottom-full mb-2 px-3 py-1 rounded outline outline-gray-700 bg-black text-white text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap z-10"
                  >
                    JavaScript
                  </div>
                </div>
              </div>

              <div class="skills_content relative group flex justify-center">
                <div
                  class="bg-transparent bg-clip-padding backdrop-filter bg-opacity-40 backdrop-blur-md size-20 lg:size-22 xl:size-23 p-4 rounded-lg border-2 border-[#38bdf8] shadow-[0_0_15px_3px_rgba(56,189,248,0.25)]"
                >
                  <img src="./public/images/icons/Tailwind CSS.png" alt="" />
                  <div
                    class="absolute left-1/2 -translate-x-1/2 bottom-full mb-2 px-3 py-1 rounded outline outline-gray-700 bg-black text-white text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap z-10"
                  >
                    Tailwind CSS
                  </div>
                </div>
              </div>

              <div class="skills_content relative group flex justify-center">
                <div
                  class="bg-transparent bg-clip-padding backdrop-filter bg-opacity-40 backdrop-blur-md size-20 lg:size-22 xl:size-23 p-4 rounded-lg border-2 border-[#60dafb] shadow-[0_0_15px_3px_rgba(96,218,251,0.25)]"
                >
                  <img src="./public/images/icons/React.png" alt="" />
                  <div
                    class="absolute left-1/2 -translate-x-1/2 bottom-full mb-2 px-3 py-1 rounded outline outline-gray-700 bg-black text-white text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap z-10"
                  >
                    React JS
                  </div>
                </div>
              </div>

              <div class="skills_content relative group flex justify-center">
                <div
                  class="bg-transparent bg-clip-padding backdrop-filter bg-opacity-40 backdrop-blur-md size-20 lg:size-22 xl:size-23 p-4 rounded-lg border-2 border-[#83cd2a] shadow-[0_0_15px_3px_rgba(131,205,42,0.25)]"
                >
                  <img src="./public/images/icons/Node.js.png" alt="" />
                  <div
                    class="absolute left-1/2 -translate-x-1/2 bottom-full mb-2 px-3 py-1 rounded outline outline-gray-700 bg-black text-white text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap z-10"
                  >
                    Node JS
                  </div>
                </div>
              </div>

              <div class="skills_content relative group flex justify-center">
                <div
                  class="bg-transparent bg-clip-padding backdrop-filter bg-opacity-40 backdrop-blur-md size-20 lg:size-22 xl:size-23 p-4 rounded-lg border-2 border-[#41b883] shadow-[0_0_15px_3px_rgba(65,184,131,0.25)]"
                >
                  <img src="./public/images/icons/Vue.js.png" alt="" />
                  <div
                    class="absolute left-1/2 -translate-x-1/2 bottom-full mb-2 px-3 py-1 rounded outline outline-gray-700 bg-black text-white text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap z-10"
                  >
                    Vue JS
                  </div>
                </div>
              </div>

              <div class="skills_content relative group flex justify-center">
                <div
                  class="bg-transparent bg-clip-padding backdrop-filter bg-opacity-40 backdrop-blur-md size-20 lg:size-22 xl:size-23 p-4 rounded-lg border-2 border-[#02dc82] shadow-[0_0_15px_3px_rgba(2,220,130,0.25)]"
                >
                  <img src="./public/images/icons/nuxt.svg" alt="" />
                  <div
                    class="absolute left-1/2 -translate-x-1/2 bottom-full mb-2 px-3 py-1 rounded outline outline-gray-700 bg-black text-white text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap z-10"
                  >
                    Nuxt JS
                  </div>
                </div>
              </div>

              <div class="skills_content relative group flex justify-center">
                <div
                  class="bg-transparent bg-clip-padding backdrop-filter bg-opacity-40 backdrop-blur-md size-20 lg:size-22 xl:size-23 p-4 rounded-lg border-2 border-[#5C6BC0] shadow-[0_0_15px_3px_rgba(92,107,192,0.25)]"
                >
                  <img src="./public/images/icons/github.png" alt="" />
                  <div
                    class="absolute left-1/2 -translate-x-1/2 bottom-full mb-2 px-3 py-1 rounded outline outline-gray-700 bg-black text-white text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap z-10"
                  >
                    GitHub
                  </div>
                </div>
              </div>

              <div class="skills_content relative group flex justify-center">
                <div
                  class="bg-transparent bg-clip-padding backdrop-filter bg-opacity-40 backdrop-blur-md size-20 lg:size-22 xl:size-23 p-4 rounded-lg border-2 border-[#fffde2] shadow-[0_0_15px_3px_rgba(255,253,226,0.25)]"
                >
                  <img src="./public/images/icons/gsap.webp" alt="" />
                  <div
                    class="absolute left-1/2 -translate-x-1/2 bottom-full mb-2 px-3 py-1 rounded outline outline-gray-700 bg-black text-white text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap z-10"
                  >
                    GSAP
                  </div>
                </div>
              </div>
            </div>
            <!-- </div> -->
          </div>
        </div>
      </section>

      <!-- Process -->
      <span id="process" class="mt-[-100px] pb-[100px] block">&nbsp;</span>
      <section class="process"">
        <div class="overflow-hidden pb-17 lg:pb-30">
          <div class="max-w-7xl h-auto mx-auto px-4 sm:px-6 lg:px-8">
          <!-- title -->
          <div class="mb-12">
              <p
                class="mb-3 flex items-center gap-3 font-mono text-xs tracking-[0.3em] text-[#ffffff]"
              >
                <span class="h-4 w-0.5 bg-[#ff6b35]"></span>
                03 // PROCESS
                <span
                  class="h-px w-24 bg-linear-to-r from-[#ff6b35]/60 to-transparent"
                ></span>
              </p>
            </div>

          <!-- timeline -->
          <div class="relative">
            <!-- desktop horizontal line -->
            <div
              class="absolute left-7 right-0 top-7 hidden h-px bg-[#ff6b35]/30 lg:block"
            ></div>
            <!-- mobile vertical line -->
            <div
              class="absolute bottom-0 left-7 top-0 w-px bg-[#ff6b35]/30 lg:hidden"
            ></div>

            <div class="grid gap-10 lg:grid-cols-5 lg:gap-6">
              <div
                v-for="step in steps"
                :key="step.id"
                class="group relative flex gap-5 lg:block"
              >
                <!-- node -->
                <div
                  class="relative z-10 flex size-14 shrink-0 items-center justify-center rounded-lg border bg-[#0d0d10] font-mono text-sm tracking-widest transition-all duration-300 group-hover:-translate-y-1 border-[#ff6b35]/50 text-[#ff6b35] group-hover:shadow-[0_15px_25px_-12px_rgba(255,107,53,0.4)]"
                >
                  {{ step.id }}
                </div>

                <!-- content -->
                <div class="lg:mt-6">
                  <p
                    class="font-mono text-[10px] tracking-[0.3em] text-[#ff6b35]"
                  >
                    {{ step.tag }}
                  </p>
                  <h3 class="mt-2 text-xl font-semibold text-white">
                    {{ step.title }}
                  </h3>
                  <p
                    class="mt-2 text-sm leading-relaxed text-white/50 transition-colors duration-300 group-hover:text-white/70"
                  >
                    {{ step.desc }}
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
        </div>
      </section>

      <!-- Experience -->
      <span id="experience" class="mt-[-100px] pb-[100px] block">&nbsp;</span>
      <section class="experience">
        <div class="overflow-hidden pb-10 lg:pb-20">
          <div class="max-w-7xl h-auto mx-auto px-4 sm:px-6 lg:px-8">
            <!-- title -->
          <div class="mb-12">
              <p
                class="mb-3 flex items-center gap-3 font-mono text-xs tracking-[0.3em] text-[#ffffff]"
              >
                <span class="h-4 w-0.5 bg-[#ff6b35]"></span>
                04 // EXPERIENCE
                <span
                  class="h-px w-24 bg-linear-to-r from-[#ff6b35]/60 to-transparent"
                ></span>
              </p>
            </div>

            <div class="timeline">
              <div
                v-for="(job, i) in experiences"
                :key="job.company"
                class="tlcontainer"
                :class="i % 2 === 0 ? 'left-container' : 'right-container'"
              >
                <!-- timeline point -->
                <div
                  class="circle font-bold text-lg border-2 border-[#ff6b35]/40 shadow-[0_0_15px_rgba(255,107,53,0.35)]"
                >
                  <div
                    class="bg-white rounded-full h-[12px] w-[12px] md:h-[14px] md:w-[14px] lg:h-[18px] lg:w-[18px]"
                    :class="{ 'animate-pulse duration-300': job.current }"
                  ></div>
                </div>

                <!-- card -->
                <div
                  class="bg-linear-to-br from-[#ff6b35]/3 via-[#14171C] to-[#ff6b35]/3 backdrop-blur-2xl text-box border border-[#ff6b35]/40 rounded-3xl shadow-[0_20px_60px_-20px_rgba(255,107,53,0.15)]"
                >
                  <h2 class="text-sm lg:text-[16px] text-gray-400 mb-2 border-l-4 pl-2 border-[#ff6b35]">
                    {{ job.date }}
                  </h2>
                  <h1 class="text-lg xl:text-2xl font-normal text-white">
                    {{ job.role }}
                  </h1>
                  <h3 class="text-[16px] lg:text-lg text-gray-400 mb-1">
                    {{ job.company }}
                  </h3>
                  <span
                    class="absolute top-7 size-4 rotate-45 bg-[#14171C] border-[#ff6b35]/40"
                    :class="i % 2 === 0
                      ? '-right-[9px] border-t border-r max-md:right-auto max-md:-left-[9px] max-md:border-t-0 max-md:border-r-0 max-md:border-b max-md:border-l'
                      : '-left-[9px] border-b border-l'"
                  ></span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Projects -->
      <span id="projects" class="mt-[-100px] pb-[100px] block">&nbsp;</span>
      <section class="projects">
        <div class="overflow-hidden pb-10 lg:pb-20">
          <div class="max-w-7xl h-auto mx-auto px-4 sm:px-6 lg:px-8">
          <!-- title -->
          <div class="mb-12">
              <p
                class="mb-3 flex items-center gap-3 font-mono text-xs tracking-[0.3em] text-[#ffffff]"
              >
                <span class="h-4 w-0.5 bg-[#ff6b35]"></span>
                05 // PROJECTS
                <span
                  class="h-px w-24 bg-linear-to-r from-[#ff6b35]/60 to-transparent"
                ></span>
              </p>
            </div>
            <div>
              <div
                class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 justify-center items-center gap-10 lg:gap-6 xl:gap-8 xl:mx-5"
              >
                <!-- Project Card -->
                <div v-for="(project, i) in projects" :key="project.name">
                  <article
                  @mousemove="onMove"
                  class="group relative bg-[#0b0b0d] border border-white/10 hover:border-[#ff6b35]/40
                        rounded-md overflow-hidden transition-all duration-500 hover:-translate-y-1.5"
                >
                  <!-- cursor-following orange spotlight -->
                  <div
                    class="pointer-events-none absolute inset-0 z-10 opacity-0 group-hover:opacity-100 transition-opacity duration-500"
                    style="background: radial-gradient(420px circle at var(--x, 50%) var(--y, 50%), rgba(255,107,53,0.14), transparent 45%)"
                  ></div>

                  <!-- HUD corner brackets -->
                  <span class="absolute top-0 left-0 z-20 w-3 h-3 border-t-2 border-l-2 border-[#ff6b35] group-hover:w-7 group-hover:h-7 transition-all duration-500"></span>
                  <span class="absolute top-0 right-0 z-20 w-3 h-3 border-t-2 border-r-2 border-[#ff6b35] group-hover:w-7 group-hover:h-7 transition-all duration-500"></span>
                  <span class="absolute bottom-0 left-0 z-20 w-3 h-3 border-b-2 border-l-2 border-[#ff6b35] group-hover:w-7 group-hover:h-7 transition-all duration-500"></span>
                  <span class="absolute bottom-0 right-0 z-20 w-3 h-3 border-b-2 border-r-2 border-[#ff6b35] group-hover:w-7 group-hover:h-7 transition-all duration-500"></span>

                  <!-- IMAGE -->
                  <div class="relative m-3 aspect-[16/10] overflow-hidden rounded">
                    <img
                      :src="project.image"
                      :alt="project.title"
                      class="w-full h-full object-cover transition-all duration-700 ease-out
                            lg:grayscale lg:brightness-75 lg:contrast-110
                            group-hover:grayscale-0 group-hover:brightness-100 group-hover:scale-105"
                    />

                    <!-- scanlines (fade out on hover) -->
                    <div
                      class="absolute inset-0 pointer-events-none opacity-10 group-hover:opacity-0 transition-opacity duration-500"
                      style="background: repeating-linear-gradient(0deg, rgba(0,0,0,0.35) 0 1px, transparent 1px 3px)"
                    ></div>
                    <div class="absolute inset-0 bg-gradient-to-t from-[#0b0b0d]/90 via-transparent to-transparent"></div>

                    <!-- status pill -->
                    <span class="absolute top-3 left-3 flex items-center gap-2 font-mono text-[10px] tracking-[0.25em]
                                text-white/80 bg-black/60 backdrop-blur-md px-2.5 py-1 rounded-full border border-white/10">
                      <span class="relative flex h-1.5 w-1.5">
                        <span class="absolute inline-flex h-full w-full rounded-full bg-[#ff6b35] opacity-75 animate-ping"></span>
                        <span class="relative inline-flex h-1.5 w-1.5 rounded-full bg-[#ff6b35]"></span>
                      </span>
                      LIVE
                    </span>

                    <!-- big outlined index number -->
                    <span
                      class="absolute bottom-1 right-3 font-black text-6xl leading-none text-transparent select-none
                            group-hover:-translate-y-1 transition-transform duration-500"
                      style="-webkit-text-stroke: 1px rgba(255,255,255,0.45)"
                    >{{ String(i + 1).padStart(2, '0') }}</span>
                  </div>

                  <!-- BODY -->
                  <div class="px-5 pt-2 pb-5 relative z-20">
                    <div class="flex items-start justify-between gap-4">
                      <div>
                        <p class="font-mono text-[10px] tracking-[0.3em] text-[#ff6b35] mb-1">{{ project.number }}</p>
                        <h3 class="text-xl md:text-2xl font-bold text-white tracking-tight">{{ project.title }}</h3>
                      </div>

                      <!-- arrow button -->
                      <a
                        :href="project.live"
                        target="_blank"
                        aria-label="Open live demo"
                        class="shrink-0 w-10 h-10 rounded-full border border-white/15 flex items-center justify-center
                              text-white/70 group-hover:bg-[#ff6b35] group-hover:border-[#ff6b35] group-hover:text-black
                              group-hover:-rotate-45 transition-all duration-500"
                      >
                        <ArrowRight />
                      </a>
                    </div>

                    <!-- stack line -->
                    <p class="mt-3 font-mono text-[11px] tracking-widest uppercase text-white/50">
                      <template v-for="(tech, i) in project.stack" :key="tech">
                        {{ tech }}
                        <span v-if="i < project.stack.length - 1" class="text-[#ff6b35]">/&nbsp;</span>
                      </template>
                    </p>

                    <!-- divider + links -->
                    <div class="mt-4 pt-4 border-t border-dashed border-white/10 flex items-center gap-6 font-mono text-xs tracking-wider">
                      <!-- <a v-if="project.live" :href="project.live" target="_blank"
                        class="relative text-white/70 hover:text-[#ff6b35] transition-colors
                                after:absolute after:left-0 after:-bottom-1 after:h-px after:w-0 after:bg-[#ff6b35] hover:after:w-full after:transition-all after:duration-300">
                        LIVE ↗
                      </a> -->
                      <a v-if="project.github" :href="project.github" target="_blank"
                        class="relative text-white/70 hover:text-[#ff6b35] transition-colors
                                after:absolute after:left-0 after:-bottom-1 after:h-px after:w-0 after:bg-[#ff6b35] hover:after:w-full after:transition-all after:duration-300">
                        VIEW CODE
                      </a>
                    </div>
                  </div>
                </article>
                </div>

                <!-- card 2 -->
                <!-- <div
                  class="shadow-[0_0_20px_5px_rgba(59,130,246,0.2)] w-full h-[300px] md:h-[350px] lg:h-[360px] xl:h-[365px] group relative bg-[#040f1d] rounded-xl overflow-hidden transition-all duration-500 hover:-translate-y-2"
                >
                  <div
                    class="relative overflow-hidden h-50 md:h-60 lg:h-65 w-full"
                  >
                    <img
                      src="/images/spylt.png"
                      alt="SPYLT"
                      class="w-full h-full object-cover object-center transition-transform duration-700"
                    />
                    <div
                      class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"
                    ></div>
                    <div
                      class="absolute bottom-0 left-0 right-0 p-4 translate-y-10 opacity-100 lg:opacity-0 group-hover:translate-y-0 lg:group-hover:opacity-100 transition-all duration-500"
                    >
                      <div
                        class="flex flex-col mb-10 lg:flex-row lg:mb-0 justify-end items-end gap-3"
                      >
                        <div
                          class="border border-gray-800 cursor-pointer w-9 h-9 md:w-10 md:h-10 rounded-full bg-white text-center flex justify-center items-center p-2"
                        >
                          <a
                            href="https://animated-spylt.vercel.app"
                            target="_blank"
                          >
                            <img src="/images/icons/play.png" alt="" />
                          </a>
                        </div>
                        <div
                          class="border border-gray-800 cursor-pointer w-9 h-9 md:w-10 md:h-10 rounded-full bg-white text-center flex justify-center items-center p-2"
                        >
                          <a
                            href="https://github.com/HiteshGothankar/SPYLT"
                            target="_blank"
                          >
                            <img src="/images/github.png" alt="" />
                          </a>
                        </div>
                      </div>
                    </div>
                  </div>

                  <div class="p-5 w-full h-auto">
                    <div class="flex justify-between items-start">
                      <div>
                        <h3
                          class="text-xl md:text-2xl font-bold text-white mb-2"
                        >
                          Spylt<i
                            class="fa-solid fa-arrow-up-right-from-square"
                            style="color: #395886"
                          ></i>
                        </h3>
                        <p class="text-[13px] md:text-sm font-semibold">
                          <span class="text-[#3aafcf]">#REACT&nbsp;&nbsp;</span>
                          <span class="text-sky-600"
                            >#Tailwind CSS&nbsp;&nbsp;</span
                          >
                          <span class="text-[#fffde2]">#GSAP&nbsp;&nbsp;</span>
                        </p>
                      </div>
                    </div>
                  </div>
                </div> -->

                <!-- Card 3 -->
                <!-- <div
                  class="shadow-[0_0_20px_5px_rgba(59,130,246,0.2)] w-full h-[300px] md:h-[350px] lg:h-[360px] xl:h-[365px] group relative bg-[#040f1d] rounded-xl overflow-hidden transition-all duration-500 hover:-translate-y-2"
                >
                  <div
                    class="relative overflow-hidden h-50 md:h-60 lg:h-65 w-full"
                  >
                    <img
                      src="/images/NoteGrid.jpg"
                      alt="Weather App"
                      class="w-full h-full object-cover object-center transition-transform duration-700"
                    />
                    <div
                      class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"
                    ></div>
                    <div
                      class="absolute bottom-0 left-0 right-0 p-4 translate-y-10 opacity-100 lg:opacity-0 group-hover:translate-y-0 lg:group-hover:opacity-100 transition-all duration-500"
                    >
                      <div
                        class="flex flex-col mb-10 lg:flex-row lg:mb-0 justify-end items-end gap-3"
                      >
                        <div
                          class="border border-gray-800 cursor-pointer w-9 h-9 md:w-10 md:h-10 rounded-full bg-white text-center flex justify-center items-center p-2"
                        >
                          <a
                            href="https://mern-notes-app-kohl.vercel.app"
                            target="_blank"
                          >
                            <img src="/images/icons/play.png" alt="" />
                          </a>
                        </div>
                        <div
                          class="border border-gray-800 cursor-pointer w-9 h-9 md:w-10 md:h-10 rounded-full bg-white text-center flex justify-center items-center p-2"
                        >
                          <a
                            href="https://github.com/HiteshGothankar/MERN_NOTES_APP"
                            target="_blank"
                          >
                            <img src="/images/github.png" alt="" />
                          </a>
                        </div>
                      </div>
                    </div>
                  </div>

                  <div class="p-5 w-full h-auto">
                    <div class="flex justify-between items-start">
                      <div>
                        <h3
                          class="text-xl md:text-2xl font-bold text-white mb-2"
                        >
                          NoteGrid<i
                            class="fa-solid fa-arrow-up-right-from-square"
                            style="color: #395886"
                          ></i>
                        </h3>
                        <p class="text-[13px] md:text-sm font-semibold">
                          <span class="text-green-600"
                            >#MERN Stack&nbsp;&nbsp;</span
                          >
                          <span class="text-sky-600">#Tailwind CSS</span>
                        </p>
                      </div>
                    </div>
                  </div>
                </div> -->
              </div>
            </div>
          </div>
        </div>
      </section>
    </div>

    <section id="footer">
      <Footer />
    </section>

    <!-- scroll to top -->
    <ScrollToTopButton />
  </div>
</template>

<style scoped>
.poppins-text {
  font-family: "Poppins", sans-serif;
}

/* css for name */
.shiny-name {
  color: transparent;
  background: linear-gradient(
    120deg,
    rgb(253, 224, 71),
    rgb(202, 138, 4),
    rgb(253, 224, 71)
  );
  background-size: 200% 100%;
  -webkit-background-clip: text;
  background-clip: text;
  display: inline-block;
  animation: shine 5s ease-in-out infinite;
}

.shiny-name.disabled {
  animation: none;
}

/* .shiny-title {
  color: transparent;
  background: linear-gradient(120deg,
      rgb(235, 238, 240),
      rgb(255, 255, 255),
      rgb(235, 238, 240));
  background-size: 200% 100%;
  -webkit-background-clip: text;
  background-clip: text;
  display: inline-block;
  animation: shine 5s ease-in-out infinite;
}

.shiny-title.disabled {
  animation: none;
} */

@keyframes shine {
  0% {
    background-position: 100%;
  }

  100% {
    background-position: -100%;
  }
}

* {
  font-family: "Poppins";
}

/* css for scroll dot */
.animate-scroll-dot {
  animation: scroll 2s ease-in-out infinite;
}

@keyframes scroll {
  0%,
  100% {
    transform: translateY(0px);
  }

  50% {
    transform: translateY(3px);
  }
}

/* css for experience section */
.timeline {
  position: relative;
  max-width: 980px;
  margin: 40px auto;
}

.tlcontainer {
  padding: 10px 50px;
  position: relative;
  width: 50%;
  opacity: 0;
  transform: translateY(40px);
  transition: all 0.6s linear;
}

.tlcontainer.show-animation {
  opacity: 1;
  transform: translateY(0);
}

.text-box {
  padding: 20px 30px;
  /* background-color: #38bdf8; */
  position: relative;
  border-radius: 6px;
}

.left-container {
  left: 0;
}

.right-container {
  left: 50%;
}

.tlcontainer .circle {
  position: absolute;
  width: 30px;
  height: 30px;
  text-align: center;
  border-radius: 50%;
  right: -12px;
  top: 38px;
  z-index: 20;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #ff6b35;
}

.right-container .circle {
  left: -17px;
}

.timeline::after {
  content: "";
  position: absolute;
  width: 2px;
  height: 100%;
  background: linear-gradient(to bottom, transparent, #ff6b35 15%, #ff6b35 85%, transparent);
  box-shadow: 0 0 5px 1px #ff6b3530;
  left: 50%;
  top: 0;
  margin-left: -3px;
  z-index: -1;
  animation: moveline 4s linear forwards;
}

@keyframes moveline {
  0% {
    height: 0;
  }

  100% {
    height: 100%;
  }
}

.text-box h2 {
  font-weight: 600;
}

.left-container-arrow {
  height: 0;
  width: 0;
  position: absolute;
  top: 28px;
  z-index: 1;
  border-top: 15px solid transparent;
  border-bottom: 15px solid transparent;
  border-left: 15px solid #14171C;
  right: -15px;
}

.right-container-arrow {
  height: 0;
  width: 0;
  position: absolute;
  top: 28px;
  z-index: 1;
  border-top: 15px solid transparent;
  border-bottom: 15px solid transparent;
  border-right: 15px solid #14171C;
  left: -15px;
}

/* Mobile Responsive */
@media screen and (max-width: 600px) {
  .text-box {
    padding: 20px 20px;
  }

  .timeline {
    margin: 20px auto;
  }

  .timeline::after {
    left: 20px;
  }

  .tlcontainer {
    width: 100%;
    padding-left: 55px;
    padding-right: 0px;
  }

  .tlcontainer .circle {
    right: -20px;
  }

  .right-container {
    left: 0;
  }

  .left-container .circle,
  .right-container .circle {
    left: 3px;
  }

}
</style>
