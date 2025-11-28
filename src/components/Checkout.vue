<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useCartStore } from '../stores/cart'
import PaystackPop from '@paystack/inline-js'

const cartStore = useCartStore()
const router = useRouter()

const email = ref('')
const loading = ref(false)

// REPLACE WITH YOUR PUBLIC KEY
const publicKey = 'pk_test_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
const apexPublicKey = 'pk_qsfrw9pfslcylrijmwqxxjteh191tfrv'

const formatPrice = (price) => {
  return '₦' + price.toLocaleString()
}

const payWithPaystack = () => {
  if (!email.value) {
    alert('Please enter your email address')
    return
  }

  loading.value = true

  const paystack = new PaystackPop()
  paystack.newTransaction({
    key: publicKey,
    email: email.value,
    amount: cartStore.totalPrice * 100, // Paystack expects amount in kobo
    onSuccess: (transaction) => {
      console.log(transaction)
      loading.value = false
      cartStore.clearCart()
      router.push('/success')
    },
    onCancel: () => {
      loading.value = false
      alert('Transaction was cancelled')
    }
  })
}

const payWithApex = () => {
  ApexPay.invoice({
    publicKey: apexPublicKey,
    amount: cartStore.totalPrice,
    email: email.value,
    paymentOptions: ['crypto'],
    asset: 'ngn',
    onSuccess: (transaction) => {
      console.log(transaction)
      loading.value = false
      cartStore.clearCart()
      router.push('/success')
    },
    onCancel: () => {
      loading.value = false
      alert('Transaction was cancelled')
    }
  })
}
</script>

<template>
  <div class="checkout-page">
    <h1>Checkout</h1>

    <div class="checkout-container">
      <form @submit.prevent="payWithApex" class="checkout-form">
        <h2>Contact Information</h2>
        <div class="form-group">
          <label for="email">Email Address</label>
          <input
            type="email"
            id="email"
            v-model="email"
            placeholder="Enter your email"
            required
          >
        </div>

        <button
          type="submit"
          :disabled="loading || cartStore.items.length === 0"
          class="pay-btn"
        >
          {{ loading ? 'Processing...' : `Pay ${formatPrice(cartStore.totalPrice)}` }}
        </button>
      </form>

      <div class="order-summary">
        <h2>Order Summary</h2>
        <div v-for="item in cartStore.items" :key="item.id" class="summary-item">
          <div class="item-info">
            <span class="name">{{ item.name }}</span>
            <span class="qty">x{{ item.quantity }}</span>
          </div>
          <span class="price">{{ formatPrice(item.price * item.quantity) }}</span>
        </div>
        <div class="total-row">
          <span>Total</span>
          <span>{{ formatPrice(cartStore.totalPrice) }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.checkout-page {
  padding: 1rem 0;
}

h1 {
  margin-bottom: 2rem;
  font-size: 2rem;
}

.checkout-container {
  display: grid;
  grid-template-columns: 1fr 400px;
  gap: 3rem;
}

@media (max-width: 768px) {
  .checkout-container {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
}

.checkout-form, .order-summary {
  background: #fff;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
}

h2 {
  margin-top: 0;
  margin-bottom: 1.5rem;
  font-size: 1.5rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #333;
}

input {
  width: 100%;
  padding: 0.8rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 1rem;
  box-sizing: border-box;
}

input:focus {
  outline: none;
  border-color: #42b883;
}

.pay-btn {
  width: 100%;
  background-color: #42b883;
  color: white;
  border: none;
  padding: 1rem;
  border-radius: 8px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
}

.pay-btn:hover:not(:disabled) {
  background-color: #3aa876;
}

.pay-btn:disabled {
  background-color: #a8d5c2;
  cursor: not-allowed;
}

.summary-item {
  display: flex;
  justify-content: space-between;
  margin-bottom: 1rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid #eee;
}

.item-info {
  display: flex;
  flex-direction: column;
}

.item-info .name {
  font-weight: 500;
}

.item-info .qty {
  font-size: 0.9rem;
  color: #666;
}

.total-row {
  display: flex;
  justify-content: space-between;
  margin-top: 1rem;
  font-weight: 700;
  font-size: 1.2rem;
  color: #333;
}
</style>
