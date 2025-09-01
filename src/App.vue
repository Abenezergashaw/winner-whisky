<script setup>
import { ref, computed } from "vue";
import gold from "./assets/gold.jpeg";
import black from "./assets/black.png";
import double from "./assets/double.jpeg";
import red from "./assets/red.jpeg";
import gordon from "./assets/gordon.jpeg";
import stoli from "./assets/stoli.jpeg";
import amarula from "./assets/amarula.jpeg";
import jaga from "./assets/jaga.jpeg";
import aca from "./assets/aca.jpeg";
import wine from "./assets/wine.jpeg";

const getImage = (index) => {
  return index === 0
    ? gold
    : index === 1
    ? double
    : index === 2
    ? black
    : index === 3
    ? red
    : index === 4
    ? gordon
    : index === 5
    ? stoli
    : index === 6
    ? amarula
    : index === 7
    ? jaga
    : index === 8
    ? aca
    : index === 9
    ? wine
    : index === 10
    ? aca
    : index === 11
    ? wine
    : index === 12
    ? wine
    : wine;
};

const isSpecial = ref(false);

const fast = ref([
  {
    name: "Gold Label",
    price: 18000,
    category: "MAIN COURSE",
    mini: 1,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Double Black Label",
    price: 16000,
    category: "MAIN COURSE",
    mini: 2,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Double Black Label Half",
    price: 8000,
    category: "MAIN COURSE",
    mini: 2,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Double Black Label cc",
    price: 600,
    category: "MAIN COURSE",
    mini: 2,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Black Label",
    price: 13500,
    category: "MAIN COURSE",
    mini: 3,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Black Label Half",
    price: 6750,
    category: "MAIN COURSE",
    mini: 3,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Black Label Half",
    price: 600,
    category: "MAIN COURSE",
    mini: 3,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Red Label",
    price: 10000,
    category: "MAIN COURSE",
    mini: 4,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Red Label Half",
    price: 5500,
    category: "MAIN COURSE",
    mini: 4,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Red Label cc",
    price: 500,
    category: "MAIN COURSE",
    mini: 4,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Gordon",
    price: 9000,
    category: "MAIN COURSE",
    mini: 5,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Gordon Half",
    price: 5000,
    category: "MAIN COURSE",
    mini: 5,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Gordon cc",
    price: 400,
    category: "MAIN COURSE",
    mini: 5,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Stolichnaya Big",
    price: 9000,
    category: "MAIN COURSE",
    mini: 6,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Stolichnaya Mid",
    price: 7000,
    category: "MAIN COURSE",
    mini: 6,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Stolichnaya Small",
    price: 5000,
    category: "MAIN COURSE",
    mini: 6,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Amarula",
    price: 10000,
    category: "MAIN COURSE",
    mini: 9,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Amarula Half",
    price: 5500,
    category: "MAIN COURSE",
    mini: 9,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Amarula cc",
    price: 500,
    category: "MAIN COURSE",
    mini: 9,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Jagamaster",
    price: 10000,
    category: "MAIN COURSE",
    mini: 10,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Jagamaster Half",
    price: 5500,
    category: "MAIN COURSE",
    mini: 10,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Jagamaster cc",
    price: 500,
    category: "MAIN COURSE",
    mini: 10,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "Acacia",
    price: 1500,
    category: "MAIN COURSE",
    mini: 11,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "ጉደር ትልቁ",
    price: 500,
    category: "MAIN COURSE",
    mini: 12,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "አዋሽ",
    price: 550,
    category: "MAIN COURSE",
    mini: 12,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "አክሱማዊት",
    price: 800,
    category: "MAIN COURSE",
    mini: 12,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
  {
    name: "ከሚላ",
    price: 800,
    category: "MAIN COURSE",
    mini: 12,
    description: "Juicy beef patty with melted cheese on a toasted bun",
  },
]);

const chunkedItems = computed(() => {
  const groups = {};
  fast.value.forEach((item) => {
    if (!groups[item.mini]) {
      groups[item.mini] = [];
    }
    groups[item.mini].push(item);
  });
  return Object.values(groups);
});
</script>

<template>
  <div
    class="max-w-[500px] mx-auto p-2 bg-gradient-to-b from-[#090909] via-gray-800 to-[#151514] shadow-xl"
  >
    <div class="text-center mb-4">
      <!-- Restaurant Name with Gradient -->
      <h1
        class="text-3xl md:text-4xl font-extrabold tracking-widest text-transparent bg-clip-text bg-gradient-to-r from-yellow-400 via-amber-500 to-red-500 drop-shadow-lg animate-gradient-x"
      >
        Winner Whisky House
      </h1>

      <!-- Contact Info -->
      <p
        class="text-gray-300 text-sm tracking-wider mt-2 flex justify-center items-center gap-3"
      >
        <svg
          class="w-5 h-5 text-amber-600"
          fill="currentColor"
          viewBox="0 0 24 24"
        >
          <path
            d="M2.25 4.5A2.25 2.25 0 014.5 2.25h3a2.25 2.25 0 012.25 2.25v3a2.25 2.25 0 01-2.25 2.25H5.81l1.95 4.29a16.061 16.061 0 006.45 6.45l4.29-1.95v-1.94a2.25 2.25 0 012.25-2.25h3a2.25 2.25 0 012.25 2.25v3a2.25 2.25 0 01-2.25 2.25c-10.493 0-19-8.507-19-19z"
          />
        </svg>

        +251-933-967-236 | Maraki St., Gondar
      </p>
    </div>

    <hr class="my-2 border" />

    <div v-if="!isSpecial">
      <div
        v-for="(group, index) in chunkedItems"
        :key="index"
        class="flex justify-between items-center text-white my-6"
      >
        <!-- Odd groups (index 0,2,4...) => list left, circle right -->
        <template v-if="index % 2 === 0">
          <div class="w-[58%] text-sm">
            <div
              v-for="item in group"
              :key="item.name"
              class="flex justify-center gap-3 items-center mb-2 text-[13px]"
            >
              <div
                class="font-bold tracking-wider text-center text-transparent bg-clip-text bg-gradient-to-r from-yellow-400 via-yellow-300 to-yellow-500"
              >
                {{ item.name }}
              </div>
              <div
                class="font-bold tracking-wider text-center text-transparent bg-clip-text bg-gradient-to-r from-yellow-400 via-yellow-300 to-yellow-500"
              >
                {{ item.price }} Br
              </div>
            </div>
          </div>
          <div
            class="w-[40%] aspect-square rounded-tl-full rounded-bl-full bg-[#F78400] flex justify-center items-center"
          >
            <div
              class="w-[95%] aspect-square bg-[#322c2c] rounded-full flex justify-center items-center"
            >
              <img
                :src="getImage(index)"
                alt=""
                class="h-[100%] rounded-full"
              />
            </div>
          </div>
        </template>

        <!-- Even groups (index 1,3,5...) => circle left, list right -->
        <template v-else>
          <div
            class="w-[40%] aspect-square rounded-tr-full rounded-br-full bg-[#F78400] flex justify-center items-center"
          >
            <div
              class="w-[95%] aspect-square bg-[#322c2c] rounded-full flex justify-center items-center"
            >
              <img
                :src="getImage(index)"
                alt=""
                class="h-[100%] rounded-full"
              />
            </div>
          </div>
          <div class="w-[58%] text-sm">
            <div
              v-for="item in group"
              :key="item.name"
              class="flex justify-center gap-3 items-center mb-2 text-[13px]"
            >
              <div
                class="font-bold tracking-wider text-transparent text-center bg-clip-text bg-gradient-to-r from-yellow-400 via-yellow-300 to-yellow-500"
              >
                {{ item.name }}
              </div>
              <div
                class="font-bold tracking-wider text-transparent text-center bg-clip-text bg-gradient-to-r from-yellow-400 via-yellow-300 to-yellow-500"
              >
                {{ item.price }} Br
              </div>
            </div>
          </div>
        </template>
      </div>
    </div>
    <footer class="text-center text-white tracking-wider my-2">
      Winner Whisky House &copy; 2025
    </footer>
  </div>
</template>
<style>
body {
  font-family: "Inter", sans-serif;
  background-color: #0f0f0f;
  padding: 0.42rem;
}
</style>
