<template>
  <div class="app">
    <h1>Ob-havo ma'lumotlari</h1>
    <input
      v-model="city"
      placeholder="Shahar nomini kiriting"
      @keyup.enter="getWeatherFromInput"
    />
    <button @click="getWeatherFromInput">Qidirish</button>

    <div v-if="weather.main" class="result">
      <h2>{{ weather.name }}</h2>
      <p>Harorat: {{ Math.round(weather.main.temp) }}°C</p>

      <p>Holat: {{ weather.weather[0].description }}</p>
      <p>Namlik: {{ weather.main.humidity }}%</p>
      <p>Shamol: {{ weather.wind.speed }} m/s</p>
    </div>

    <p v-if="error" class="error">{{ error }}</p>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const city = ref('')
const weather = ref({})
const error = ref('')

const API_KEY = import.meta.env.VITE_WEATHER_API_KEY

const getWeather = async (query) => {
  try {
    const res = await fetch(
      `https://api.openweathermap.org/data/2.5/weather?q=${encodeURIComponent(query)}&units=metric&lang=uz&appid=${API_KEY}`
    )
    if (!res.ok) throw new Error('Shahar topilmadi')
    const data = await res.json()
    weather.value = data
    error.value = ''
  } catch (err) {
    error.value = err.message
    weather.value = {}
  }
}

const getWeatherFromInput = () => {
  if (!city.value) {
    error.value = 'Iltimos, shahar nomini kiriting.'
    return
  }
  getWeather(city.value)
}

const getWeatherByLocation = () => {
  if (!navigator.geolocation) {
    error.value = "Brauzeringiz geolokatsiyani qo'llab-quvvatlamaydi."
    return
  }

  navigator.geolocation.getCurrentPosition(
    async (position) => {
      const lat = position.coords.latitude
      const lon = position.coords.longitude

      try {
        const res = await fetch(
          `https://api.openweathermap.org/data/2.5/weather?lat=${lat}&lon=${lon}&units=metric&lang=uz&appid=${API_KEY}`
        )
        if (!res.ok) throw new Error('Maʼlumotlarni olishda xatolik')
        const data = await res.json()
        weather.value = data
        city.value = data.name
        error.value = ''
      } catch (err) {
        error.value = 'Geolokatsiya orqali ob-havo olinmadi.'
        weather.value = {}
      }
    },
    () => {
      error.value = 'Geolokatsiyani olish rad etildi.'
    }
  )
} 


onMounted(() => {
  getWeatherByLocation()
})

</script>

<style>
body {
  margin: 0;
  padding: 0;
  font-family: 'Poppins', sans-serif;
  background: linear-gradient(135deg, #2e335a, #1c1b33);
  color: #fff;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

.app {
  text-align: center;
  max-width: 500px;
  width: 90%;
  padding: 2rem;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.05);
  box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.18);
  animation: fadeIn 1s ease;
}

h1 {
  font-size: 2.2rem;
  margin-bottom: 1.5rem;
  color: #fdd835;
  text-shadow: 1px 1px 3px #000;
}

input {
  padding: 0.75rem 1.2rem;
  border-radius: 12px;
  border: none;
  font-size: 1rem;
  width: 65%;
  outline: none;
  margin-bottom: 1rem;
  transition: all 0.3s ease;
  background-color: rgba(255, 255, 255, 0.15);
  color: #fff;
}

input::placeholder {
  color: #ddd;
}

input:focus {
  box-shadow: 0 0 8px #fdd835;
  background-color: rgba(255, 255, 255, 0.25);
}

button {
  padding: 0.75rem 1.5rem;
  background-color: #fdd835;
  color: #1c1b33;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: bold;
  margin-left: 0.5rem;
}

button:hover {
  background-color: #ffe95c;
  transform: scale(1.05);
}

.result {
  margin-top: 2rem;
  padding: 1.5rem;
  background-color: rgba(255, 255, 255, 0.15);
  color: #fff;
  border-radius: 20px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
  animation: fadeInUp 1s ease;
}

.result h2 {
  margin-bottom: 1rem;
  font-size: 1.8rem;
  color: #ffeb3b;
}

.result p {
  font-size: 1.1rem;
  margin: 0.5rem 0;
}

.error {
  color: #ff6b6b;
  margin-top: 1rem;
  animation: shake 0.5s;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: scale(0.9);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes shake {
  0% { transform: translateX(0); }
  25% { transform: translateX(-5px); }
  50% { transform: translateX(5px); }
  75% { transform: translateX(-5px); }
  100% { transform: translateX(0); }
}
</style>

