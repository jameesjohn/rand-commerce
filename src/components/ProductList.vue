<script setup>
import { ref } from 'vue'
import { useCartStore } from '../stores/cart'

const cartStore = useCartStore()

const products = ref([
  {
    id: 1,
    name: 'Wireless Headphones',
    price: 12000, // in kobo or currency unit? Paystack uses kobo usually, but let's assume Naira for display and convert later. Let's say 12000 Naira.
    image: 'https://placehold.co/300x300/333/fff?text=Headphones',
    description: 'High quality wireless headphones with noise cancellation.'
  },
  {
    id: 2,
    name: 'Smart Watch',
    price: 25000,
    image: 'https://placehold.co/300x300/333/fff?text=Watch',
    description: 'Track your fitness and stay connected.'
  },
  {
    id: 3,
    name: 'Laptop Stand',
    price: 8500,
    image: 'https://placehold.co/300x300/333/fff?text=Stand',
    description: 'Ergonomic aluminum laptop stand.'
  },
  {
    id: 4,
    name: 'Mechanical Keyboard',
    price: 45000,
    image: 'https://placehold.co/300x300/333/fff?text=Keyboard',
    description: 'RGB mechanical keyboard with blue switches.'
  },
  {
    id: 5,
    name: 'Gaming Mouse',
    price: 15000,
    image: 'https://placehold.co/300x300/333/fff?text=Mouse',
    description: 'Precision gaming mouse with programmable buttons.'
  },
  {
    id: 6,
    name: 'USB-C Hub',
    price: 18000,
    image: 'https://placehold.co/300x300/333/fff?text=Hub',
    description: '7-in-1 USB-C hub for all your connectivity needs.'
  }
])

const formatPrice = (price) => {
  return '₦' + price.toLocaleString()
}

const addToCart = (product) => {
  cartStore.addToCart(product)
  // Optional: Show a toast or feedback
}
</script>

<template>
  <div class="product-list">
    <div v-for="product in products" :key="product.id" class="product-card">
      <div class="image-container">
        <img :src="product.image" :alt="product.name" />
      </div>
      <div class="product-info">
        <h3>{{ product.name }}</h3>
        <p class="description">{{ product.description }}</p>
        <div class="price-action">
          <span class="price">{{ formatPrice(product.price) }}</span>
          <button @click="addToCart(product)">Add to Cart</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.product-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 2rem;
  padding: 1rem 0;
}

.product-card {
  background: #fff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05);
  transition: transform 0.2s, box-shadow 0.2s;
  display: flex;
  flex-direction: column;
}

.product-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 15px rgba(0,0,0,0.1);
}

.image-container {
  width: 100%;
  aspect-ratio: 1;
  overflow: hidden;
  background: #f1f1f1;
}

.image-container img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s;
}

.product-card:hover .image-container img {
  transform: scale(1.05);
}

.product-info {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}

h3 {
  margin: 0 0 0.5rem;
  font-size: 1.25rem;
  font-weight: 600;
}

.description {
  color: #666;
  font-size: 0.9rem;
  margin-bottom: 1.5rem;
  flex-grow: 1;
}

.price-action {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: auto;
}

.price {
  font-size: 1.2rem;
  font-weight: 700;
  color: #2c3e50;
}

button {
  background-color: #42b883;
  color: white;
  border: none;
  padding: 0.6rem 1.2rem;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
}

button:hover {
  background-color: #3aa876;
}
</style>
