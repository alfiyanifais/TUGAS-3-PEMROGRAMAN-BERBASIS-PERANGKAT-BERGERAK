<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Data Cryptocurrency</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content>
      <div class="container">
        <ion-button @click="getCryptoData" class="refresh-btn">
          Refresh
        </ion-button>

        <div v-if="loading" class="message">Memuat data cryptocurrency...</div>

        <div v-else-if="errorMessage" class="message error">
          {{ errorMessage }}
        </div>

        <ion-list v-else>
          <ion-item
            v-for="coin in cryptoData"
            :key="coin.id"
            class="crypto-card"
          >
            <div class="rank-box">
              <span>Rank</span>
              <strong>{{ coin.rank }}</strong>
            </div>

            <ion-label>
              <p>{{ coin.name }}</p>
              <h2>{{ coin.symbol }}</h2>
            </ion-label>

            <div class="price-box">
              <span>USD</span>
              <strong>{{ coin.price_usd }}</strong>
            </div>
          </ion-item>
        </ion-list>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonList,
  IonItem,
  IonLabel,
  IonButton,
} from "@ionic/vue";

import { ref, onMounted } from "vue";
import axios from "axios";

interface CryptoItem {
  id: string;
  rank: string;
  name: string;
  symbol: string;
  price_usd: string;
}

const cryptoData = ref<CryptoItem[]>([]);
const loading = ref(true);
const errorMessage = ref("");

const apiUrl = "https://api.coinlore.net/api/tickers/";

const getCryptoData = async () => {
  try {
    loading.value = true;
    errorMessage.value = "";

    const response = await axios.get(apiUrl);

    cryptoData.value = response.data.data.slice(0, 10);
  } catch (error) {
    errorMessage.value = "Data cryptocurrency gagal diambil.";
    console.error(error);
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  getCryptoData();
});
</script>

<style scoped>
.container {
  max-width: 430px;
  margin: 20px auto;
  padding: 10px;
}

.refresh-btn {
  width: 100%;
  margin-bottom: 14px;
  --border-radius: 10px;
}

.crypto-card {
  --background: #fff3cd;
  --padding-start: 12px;
  --inner-padding-end: 12px;

  margin-bottom: 8px;
  border-radius: 10px;
  border: 1px solid #e5cf85;
}

.rank-box {
  width: 55px;
  text-align: center;
  margin-right: 12px;
}

.rank-box span {
  display: block;
  font-size: 11px;
  color: #555;
}

.rank-box strong {
  font-size: 24px;
  color: #111;
}

ion-label p {
  margin: 0;
  font-size: 12px;
  color: #555;
}

ion-label h2 {
  margin: 2px 0 0;
  font-size: 24px;
  font-weight: bold;
  color: #111;
}

.price-box {
  text-align: right;
  min-width: 100px;
}

.price-box span {
  display: block;
  font-size: 11px;
  color: #555;
}

.price-box strong {
  font-size: 18px;
  color: #111;
}

.message {
  text-align: center;
  margin-top: 30px;
  color: #555;
}

.error {
  color: red;
}
</style>
