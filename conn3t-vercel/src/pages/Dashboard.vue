<template>
  <div class="min-h-screen bg-gradient-to-b from-gray-950 to-black text-gray-100 p-8">
    <h1 class="text-3xl font-bold mb-8">Dashboard</h1>
    <div class="grid md:grid-cols-3 gap-6">
      <div class="bg-white/5 p-4 rounded-2xl backdrop-blur-md">
        <h2 class="font-semibold text-lg mb-2 text-purple-400">Portfolio</h2>
        <ul>
          <li v-for="coin in portfolio" :key="coin.symbol" class="flex justify-between py-2 border-b border-gray-700">
            <span>{{ coin.symbol }}</span>
            <span>{{ coin.amount }} ≈ ${{ coin.value }}</span>
          </li>
        </ul>
      </div>
      <div class="bg-white/5 p-4 rounded-2xl backdrop-blur-md">
        <h2 class="font-semibold text-lg mb-2 text-blue-400">Leaderboard</h2>
        <ol>
          <li v-for="(user, i) in leaderboard" :key="user.name" class="flex justify-between py-1">
            <span>{{ i + 1 }}. {{ user.name }}</span>
            <span>${{ user.value }}</span>
          </li>
        </ol>
      </div>
      <div class="bg-white/5 p-4 rounded-2xl backdrop-blur-md">
        <h2 class="font-semibold text-lg mb-2 text-pink-400">X-Tasks</h2>
        <ul>
          <li v-for="task in xtasks" :key="task.id" class="flex justify-between py-1">
            <span>{{ task.title }}</span>
            <span class="text-sm text-gray-400">+{{ task.points }} XP</span>
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const portfolio = ref([])
const leaderboard = ref([])
const xtasks = ref([
  { id: 1, title: 'Post in the forum', points: 20 },
  { id: 2, title: 'Complete a trade simulation', points: 50 },
  { id: 3, title: 'Refer a friend', points: 30 }
])

onMounted(async () => {
  const res = await axios.get('/api/portfolio.json')
  portfolio.value = res.data
  leaderboard.value = [
    { name: 'Nova', value: 12450 },
    { name: 'Orion', value: 11800 },
    { name: 'Zenith', value: 11200 }
  ]
})
</script>
