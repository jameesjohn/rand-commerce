<script setup>
import { RouterLink } from 'vue-router'
</script>

<template>
  <div class="success-page">
    <div class="success-content">
      <div class="icon">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor">
          <path fill-rule="evenodd" d="M2.25 12c0-5.385 4.365-9.75 9.75-9.75s9.75 4.365 9.75 9.75-4.365 9.75-9.75 9.75S2.25 17.385 2.25 12zm13.36-1.814a.75.75 0 10-1.22-.872l-3.236 4.53L9.53 12.22a.75.75 0 00-1.06 1.06l2.25 2.25a.75.75 0 001.14-.094l3.75-5.25z" clip-rule="evenodd" />
        </svg>
      </div>
      <h1>Payment Successful!</h1>
      <p>Thank you for your purchase. Your order has been processed successfully.</p>
      <RouterLink to="/" class="home-btn">Continue Shopping</RouterLink>
    </div>
  </div>
</template>

<style scoped>
.success-page {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 60vh;
}

.success-content {
  text-align: center;
  background: #fff;
  padding: 3rem;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05);
  max-width: 500px;
}

.icon {
  width: 80px;
  height: 80px;
  margin: 0 auto 1.5rem;
  color: #42b883;
}

h1 {
  margin-bottom: 1rem;
  font-size: 2rem;
  color: #333;
}

p {
  color: #666;
  margin-bottom: 2rem;
  font-size: 1.1rem;
}

.home-btn {
  display: inline-block;
  background-color: #42b883;
  color: white;
  padding: 0.8rem 1.5rem;
  border-radius: 8px;
  text-decoration: none;
  font-weight: 600;
  transition: background-color 0.2s;
}

.home-btn:hover {
  background-color: #3aa876;
}
</style>
