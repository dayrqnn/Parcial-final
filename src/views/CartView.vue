<template>
  <div class="cart">
    <div class="container">
      <h1>Carrito de Compras</h1>

      <div v-if="cart.items.length === 0" class="empty-cart">
        <h2>Tu carrito está vacío</h2>
        <p>Agrega algunos productos desde nuestra tienda.</p>
        <router-link to="/products" class="btn-primary">Ver Productos</router-link>
      </div>

      <div v-else class="cart-content">
        <div class="cart-items">
          <div v-for="item in cart.items" :key="item.id" class="cart-item">
            <img :src="item.image" :alt="item.name" class="cart-item-image">
            <div class="cart-item-details">
              <h3>{{ item.name }}</h3>
              <p class="cart-item-price">${{ item.price }}</p>
            </div>
            <div class="cart-item-controls">
              <div class="quantity-controls">
                <button @click="updateQuantity(item.id, item.quantity - 1)" class="quantity-btn">-</button>
                <span class="quantity">{{ item.quantity }}</span>
                <button @click="updateQuantity(item.id, item.quantity + 1)" class="quantity-btn">+</button>
              </div>
              <p class="item-total">${{ (item.price * item.quantity).toFixed(2) }}</p>
              <button @click="removeItem(item.id)" class="remove-btn">🗑️</button>
            </div>
          </div>
        </div>

        <div class="cart-summary">
          <div class="cart-total">
            <h3>Total: ${{ cart.getTotal().toFixed(2) }}</h3>
          </div>
          <div class="cart-actions">
            <router-link to="/products" class="btn-secondary">Continuar Comprando</router-link>
            <router-link to="/checkout" class="btn-primary">Proceder al Pago</router-link>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { inject } from 'vue'

export default {
  name: 'CartView',
  setup() {
    const cart = inject('cart')

    const updateQuantity = (productId, quantity) => {
      cart.updateQuantity(productId, quantity)
    }

    const removeItem = (productId) => {
      cart.removeItem(productId)
    }

    return {
      cart,
      updateQuantity,
      removeItem
    }
  }
}
</script>

<style scoped>
.cart {
  padding: var(--spacing-3xl) 0;
  min-height: 70vh;
  background: var(--surface-primary);
}

.empty-cart {
  text-align: center;
  padding: var(--spacing-3xl) var(--spacing-lg);
  max-width: 500px;
  margin: 0 auto;
}

.empty-cart h2 {
  color: var(--text-secondary);
  margin-bottom: var(--spacing-lg);
  font-size: var(--font-size-2xl);
}

.empty-cart p {
  color: var(--text-light);
  margin-bottom: var(--spacing-2xl);
  font-size: var(--font-size-lg);
}

.cart-content {
  max-width: 1000px;
  margin: 0 auto;
}

.cart-items {
  margin-bottom: var(--spacing-2xl);
}

.cart-item {
  display: flex;
  align-items: center;
  padding: var(--spacing-lg);
  border: 1px solid var(--surface-tertiary);
  border-radius: var(--border-radius-lg);
  margin-bottom: var(--spacing-lg);
  background: var(--surface-primary);
  box-shadow: var(--shadow-sm);
  transition: all var(--transition-normal);
}

.cart-item:hover {
  box-shadow: var(--shadow-md);
  border-color: var(--primary-light);
}

.cart-item-image {
  width: 100px;
  height: 100px;
  object-fit: cover;
  border-radius: var(--border-radius-md);
  margin-right: var(--spacing-lg);
  box-shadow: var(--shadow-sm);
}

.cart-item-details {
  flex: 1;
}

.cart-item-details h3 {
  margin: 0 0 var(--spacing-sm) 0;
  color: var(--primary-color);
  font-size: var(--font-size-lg);
  font-weight: var(--font-weight-semibold);
}

.cart-item-price {
  color: var(--text-secondary);
  margin: 0;
  font-size: var(--font-size-base);
}

.cart-item-controls {
  display: flex;
  align-items: center;
  gap: var(--spacing-lg);
}

.quantity-controls {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  background: var(--surface-secondary);
  border-radius: var(--border-radius-md);
  padding: var(--spacing-xs);
}

.quantity-btn {
  width: 36px;
  height: 36px;
  border: 1px solid var(--surface-tertiary);
  background: var(--surface-primary);
  border-radius: var(--border-radius-sm);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: var(--font-weight-bold);
  color: var(--text-primary);
  transition: all var(--transition-fast);
}

.quantity-btn:hover {
  background: var(--primary-light);
  border-color: var(--primary-color);
  color: var(--primary-color);
}

.quantity {
  min-width: 40px;
  text-align: center;
  font-weight: var(--font-weight-bold);
  font-size: var(--font-size-lg);
  color: var(--text-primary);
}

.item-total {
  font-weight: var(--font-weight-bold);
  font-size: var(--font-size-lg);
  color: var(--primary-color);
  min-width: 100px;
  text-align: right;
}

.remove-btn {
  background: none;
  border: none;
  font-size: var(--font-size-xl);
  cursor: pointer;
  color: var(--error-color);
  padding: var(--spacing-sm);
  border-radius: var(--border-radius-sm);
  transition: all var(--transition-fast);
}

.remove-btn:hover {
  background: rgba(244, 67, 54, 0.1);
  color: #d32f2f;
}

.cart-summary {
  border-top: 2px solid var(--surface-tertiary);
  padding-top: var(--spacing-2xl);
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: var(--surface-secondary);
  padding: var(--spacing-2xl);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-md);
}

.cart-total h3 {
  margin: 0;
  color: var(--primary-color);
  font-size: var(--font-size-2xl);
  font-weight: var(--font-weight-bold);
}

.cart-actions {
  display: flex;
  gap: var(--spacing-lg);
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .cart {
    padding: var(--spacing-2xl) 0;
  }

  .cart-item {
    flex-direction: column;
    text-align: center;
    padding: var(--spacing-md);
  }

  .cart-item-image {
    margin-right: 0;
    margin-bottom: var(--spacing-md);
  }

  .cart-item-controls {
    flex-direction: column;
    gap: var(--spacing-md);
    width: 100%;
  }

  .quantity-controls {
    justify-content: center;
  }

  .item-total {
    text-align: center;
    min-width: auto;
  }

  .cart-summary {
    flex-direction: column;
    gap: var(--spacing-lg);
    text-align: center;
  }

  .cart-actions {
    flex-direction: column;
    width: 100%;
  }
}

@media (max-width: 480px) {
  .cart-item-controls {
    gap: var(--spacing-sm);
  }

  .quantity-btn {
    width: 32px;
    height: 32px;
    font-size: var(--font-size-sm);
  }

  .quantity {
    min-width: 35px;
    font-size: var(--font-size-base);
  }
}
</style>