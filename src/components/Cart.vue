<script setup>
import { useCartStore } from '../stores/cart'
import { RouterLink } from 'vue-router'

const cartStore = useCartStore()

const formatPrice = (price) => {
  return '₦' + price.toLocaleString()
}
</script>

<template>
  <div class="cart-page">
    <h1>Your Cart</h1>

    <div v-if="cartStore.items.length === 0" class="empty-cart">
      <p>Your cart is empty.</p>
      <RouterLink to="/" class="continue-shopping">Start Shopping</RouterLink>
    </div>

    <div v-else class="cart-content">
      <div class="cart-items">
        <div v-for="item in cartStore.items" :key="item.id" class="cart-item">
          <div class="item-image">
            <img :src="item.image" :alt="item.name" />
          </div>
          <div class="item-details">
            <h3>{{ item.name }}</h3>
            <p class="price">{{ formatPrice(item.price) }}</p>
          </div>
          <div class="item-actions">
            <div class="quantity-controls">
              <button @click="cartStore.updateQuantity(item.id, item.quantity - 1)" class="qty-btn">-</button>
              <span class="qty">{{ item.quantity }}</span>
              <button @click="cartStore.updateQuantity(item.id, item.quantity + 1)" class="qty-btn">+</button>
            </div>
            <button @click="cartStore.removeFromCart(item.id)" class="remove-btn">Remove</button>
          </div>
          <div class="item-total">
            {{ formatPrice(item.price * item.quantity) }}
          </div>
        </div>
      </div>

      <div class="cart-summary">
        <h2>Summary</h2>
        <div class="summary-row">
          <span>Subtotal</span>
          <span>{{ formatPrice(cartStore.totalPrice) }}</span>
        </div>
        <div class="summary-row total">
          <span>Total</span>
          <span>{{ formatPrice(cartStore.totalPrice) }}</span>
        </div>
        <RouterLink to="/checkout" class="checkout-btn">Proceed to Checkout</RouterLink>
      </div>
    </div>
  </div>
</template>

<style scoped>
.cart-page {
  padding: 1rem 0;
}

h1 {
  margin-bottom: 2rem;
  font-size: 2rem;
}

.empty-cart {
  text-align: center;
  padding: 4rem 0;
  color: #666;
}

.continue-shopping {
  display: inline-block;
  margin-top: 1rem;
  color: #42b883;
  text-decoration: none;
  font-weight: 600;
}

.cart-content {
  display: grid;
  grid-template-columns: 1fr 350px;
  gap: 2rem;
}

@media (max-width: 768px) {
  .cart-content {
    grid-template-columns: 1fr;
  }
}

.cart-items {
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
  overflow: hidden;
}

.cart-item {
  display: flex;
  align-items: center;
  padding: 1.5rem;
  border-bottom: 1px solid #eee;
}

.cart-item:last-child {
  border-bottom: none;
}

.item-image {
  width: 80px;
  height: 80px;
  border-radius: 8px;
  overflow: hidden;
  margin-right: 1.5rem;
  background: #f1f1f1;
}

.item-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.item-details {
  flex-grow: 1;
}

.item-details h3 {
  margin: 0 0 0.5rem;
  font-size: 1.1rem;
}

.item-details .price {
  color: #666;
  margin: 0;
}

.item-actions {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  margin: 0 1.5rem;
}

.quantity-controls {
  display: flex;
  align-items: center;
  background: #f8f9fa;
  border-radius: 6px;
  padding: 0.2rem;
  margin-bottom: 0.5rem;
}

.qty-btn {
  background: none;
  border: none;
  padding: 0.4rem 0.8rem;
  font-size: 1rem;
  color: #333;
  cursor: pointer;
}

.qty-btn:hover {
  background: #e9ecef;
  border-radius: 4px;
}

.qty {
  padding: 0 0.8rem;
  font-weight: 600;
}

.remove-btn {
  background: none;
  border: none;
  color: #ff4757;
  font-size: 0.9rem;
  cursor: pointer;
  padding: 0;
}

.remove-btn:hover {
  text-decoration: underline;
}

.item-total {
  font-weight: 700;
  font-size: 1.1rem;
  min-width: 100px;
  text-align: right;
}

.cart-summary {
  background: #fff;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
  height: fit-content;
}

.cart-summary h2 {
  margin-top: 0;
  margin-bottom: 1.5rem;
  font-size: 1.5rem;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 1rem;
  color: #666;
}

.summary-row.total {
  margin-top: 1.5rem;
  padding-top: 1.5rem;
  border-top: 1px solid #eee;
  color: #333;
  font-weight: 700;
  font-size: 1.2rem;
}

.checkout-btn {
  display: block;
  width: 100%;
  background-color: #42b883;
  color: white;
  text-align: center;
  padding: 1rem;
  border-radius: 8px;
  text-decoration: none;
  font-weight: 600;
  margin-top: 2rem;
  transition: background-color 0.2s;
  box-sizing: border-box;
}

.checkout-btn:hover {
  background-color: #3aa876;
}
</style>
