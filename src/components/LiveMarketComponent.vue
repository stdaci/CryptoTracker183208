<script setup>
import { ref, computed } from "vue";
import { useCoinsStore } from "../store/coinsStore";

const coinStore = useCoinsStore();
const sortBy = ref(null);

const sortedCoins = computed(() => {
  const coins = [...coinStore.coinDataTop50];

  if (sortBy.value === "change") {
    return coins.sort(
      (a, b) =>
        Number(b.changePercent24Hr) - Number(a.changePercent24Hr)
    );
  }

  if (sortBy.value === "volume") {
    return coins.sort(
      (a, b) =>
        Number(b.volumeUsd24Hr) - Number(a.volumeUsd24Hr)
    );
  }

  return coins;
});

</script>
<template>
    <div class="bg-[#1B2028] w-full rounded-[10px] p-[20px] mt-[20px] mb-[15px] mx-auto max-w-7xl">
        <h1 class="text-white font-bold text-3xl">Live Market</h1>
        <div class="mb-4 flex gap-4 mt-[20px]">
      <button @click="sortBy = 'change'"
        :class="[
          'px-5 py-2 rounded-full font-semibold transition-colors duration-300 shadow-sm',
          sortBy === 'change'
            ? 'bg-teal-400 text-white shadow-teal-300'
            : 'bg-teal-200 text-teal-800 hover:bg-teal-300'
        ]">Sort by Change %</button>
    <button @click="sortBy = 'volume'"
        :class="[
          'px-5 py-2 rounded-full font-semibold transition-colors duration-300 shadow-sm',
          sortBy === 'volume'
            ? 'bg-blue-400 text-white shadow-blue-300'
            : 'bg-blue-200 text-blue-800 hover:bg-blue-300'
        ]">Sort by Volume 24h</button>
        </div>
        <div class="grid grid-cols-5 gap-4 mt-[20px] text-gray-400">
            <p>Coin</p>
            <p>Change</p>
            <p>Market Cap</p>
            <p>24h Volume</p>
            <p>Price</p>
        </div>
        <div class="max-h-[400px] overflow-y-scroll">
          <div v-for="coin in sortedCoins" class="grid grid-cols-5 gap-4 mt-[20px] text-gray-300">
            <p>{{ coin.name }}</p>
            <p  :class="(coin.changePercent24Hr) < 0 ? 'font-bold text-red-500' : 'font-bold text-[#1ECB4F]'">{{ Number(coin.changePercent24Hr).toFixed(2)}}%</p>
            <p>${{ Number(coin.marketCapUsd).toFixed(0) }}M</p>
            <p>${{ Number(coin.volumeUsd24Hr).toFixed(0)}}M</p>
            <p>${{ Number(coin.priceUsd).toFixed(4) }}</p>
        </div>
        </div>

        <div>

        </div>
    </div>
</template>