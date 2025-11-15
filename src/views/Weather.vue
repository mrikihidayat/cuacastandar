<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>
          <ion-icon :icon="locationOutline" slot="start"></ion-icon>
          Prakiraan Cuaca Jakarta
        </ion-title>
      </ion-toolbar>
    </ion-header>

     <ion-content :fullscreen="true">
      <!-- Loading State -->
      <div v-if="loading" class="loading-container">
        <ion-spinner name="crescent" color="primary"></ion-spinner>
        <p>Memuat data cuaca...</p>
      </div>

      <!-- Error State -->
      <ion-card v-if="error" color="danger">
        <ion-card-header>
          <ion-card-title>
            <ion-icon :icon="alertCircleOutline"></ion-icon>
            Error
          </ion-card-title>
        </ion-card-header>
        <ion-card-content>
          {{ error }}
          <ion-button expand="block" @click="fetchWeatherData" class="ion-margin-top">
            Coba Lagi
          </ion-button>
        </ion-card-content>
      </ion-card>

      <!-- Weather Data -->
      <div v-if="!loading && weatherData">
        <!-- Summary Card with Refresh Button -->
        <ion-card class="summary-card">
          <ion-card-header>
            <div class="header-content">
              <div>
                <ion-card-subtitle>Data Temperatur Per Jam</ion-card-subtitle>
                <ion-card-title>Total {{ weatherData.time.length }} Data Prakiraan</ion-card-title>
              </div>
              <ion-button @click="fetchWeatherData" fill="clear" class="refresh-btn">
                <ion-icon :icon="refreshOutline" slot="icon-only"></ion-icon>
              </ion-button>
            </div>
          </ion-card-header>
        </ion-card>

         <!-- Weather List -->
        <ion-list>
          <ion-item v-for="(time, index) in weatherData.time" :key="index" class="weather-item">
            <ion-icon :icon="timeOutline" slot="start" class="time-icon"></ion-icon>
            <ion-label>
              <h2>{{ formatDate(time) }}</h2>
              <p>{{ time }}</p>
            </ion-label>
            <ion-badge slot="end" class="temperature-badge">
              {{ weatherData.temperature_2m[index].toFixed(1) }}°C
            </ion-badge>
          </ion-item>
        </ion-list>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonList,
  IonItem,
  IonLabel,
  IonCard,
  IonCardHeader,
  IonCardTitle,
  IonCardSubtitle,
  IonCardContent,
  IonButton,
  IonIcon,
  IonSpinner,
  IonBadge
} from '@ionic/vue';
import {
  locationOutline,
  timeOutline,
  refreshOutline,
  alertCircleOutline
} from 'ionicons/icons';

interface WeatherData {
  time: string[];
  temperature_2m: number[];
}

const weatherData = ref<WeatherData | null>(null);
const loading = ref(true);
const error = ref<string | null>(null);

const fetchWeatherData = async () => {
  try {
    loading.value = true;
    error.value = null;
    
    const response = await fetch(
      'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
    );
    
    if (!response.ok) {
      throw new Error('Gagal mengambil data cuaca');
    }
    
    const data = await response.json();
    weatherData.value = data.hourly;
  } catch (err) {
    error.value = err instanceof Error ? err.message : 'Terjadi kesalahan';
  } finally {
    loading.value = false;
  }
};

const formatDate = (dateString: string): string => {
  const date = new Date(dateString);
  return date.toLocaleString('id-ID', {
    weekday: 'short',
    day: 'numeric',
    month: 'short',
    hour: '2-digit',
    minute: '2-digit'
  });
};

onMounted(() => {
  fetchWeatherData();
});
</script>

<style scoped>
/* Background */
ion-content {
  --background: #e3f2fd;
}

/* Toolbar */
ion-toolbar {
  --background: #42a5f5;
  --color: white;
}

/* Loading Container */
.loading-container {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  height: 100%;
  gap: 16px;
}

.loading-container p {
  color: #1976d2;
  font-size: 16px;
  font-weight: 500;
}

/* Summary Card */
.summary-card {
  margin: 16px;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(66, 165, 245, 0.2);
}

.summary-card ion-card-header {
  background: #42a5f5;
  color: white;
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.summary-card ion-card-subtitle {
  color: rgba(255, 255, 255, 0.9);
  font-weight: 500;
}

.summary-card ion-card-title {
  color: white;
  font-weight: 600;
}

.refresh-btn {
  --color: white;
  --padding-start: 8px;
  --padding-end: 8px;
  font-size: 24px;
  margin: 0;
}

.refresh-btn:hover {
  opacity: 0.8;
}

/* Weather List */
ion-list {
  background: transparent;
  padding: 0 16px;
}

.weather-item {
  --background: white;
  margin: 10px 0;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(66, 165, 245, 0.15);
  border-left: 4px solid #42a5f5;
}

.time-icon {
  color: #42a5f5;
  font-size: 24px;
}

.weather-item ion-label h2 {
  color: #1565c0;
  font-weight: 600;
  font-size: 16px;
}

.weather-item ion-label p {
  color: #64b5f6;
  font-size: 13px;
}

/* Temperature Badge */
.temperature-badge {
  font-size: 18px;
  font-weight: bold;
  padding: 8px 16px;
  background: #42a5f5;
  color: white;
  border-radius: 20px;
}
</style>