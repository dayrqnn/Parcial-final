<template>
  <div id="app">
    <!-- Navigation header with responsive design -->
    <nav>
      <div class="container">
        <div class="nav-brand">
          <img src="/images/LOGO 1.jpg" alt="OLP IMPORTACIONES" class="nav-logo">
          <h1>Tienda de Belleza</h1>
        </div>
        <ul>
          <li><router-link to="/">Home</router-link></li>
          <li><router-link to="/products">Productos</router-link></li>
          <li><router-link to="/about">Sobre Nosotros</router-link></li>
          <li><router-link to="/contact">Contáctanos</router-link></li>
        </ul>
        <div class="cart-icon">
          <router-link to="/cart" class="cart-link">
            🛒
            <span v-if="cart.getItemCount() > 0" class="cart-count">{{ cart.getItemCount() }}</span>
          </router-link>
        </div>
      </div>
    </nav>

    <!-- Main content area for routed views -->
    <main>
      <router-view />
    </main>

    <!-- Footer for consistency -->
    <footer>
      <div class="container">
        <p>&copy; 2023 OLP IMPORTACIONES. Todos los derechos reservados.</p>
      </div>
    </footer>
  </div>
</template>

<script>
import { reactive, provide } from 'vue'

export default {
  name: 'App',
  setup() {
    const cart = reactive({
      items: [],
      addItem(product) {
        const existingItem = this.items.find(item => item.id === product.id)
        if (existingItem) {
          existingItem.quantity += 1
        } else {
          this.items.push({ ...product, quantity: 1 })
        }
      },
      removeItem(productId) {
        const index = this.items.findIndex(item => item.id === productId)
        if (index > -1) {
          this.items.splice(index, 1)
        }
      },
      updateQuantity(productId, quantity) {
        const item = this.items.find(item => item.id === productId)
        if (item) {
          item.quantity = quantity
          if (item.quantity <= 0) {
            this.removeItem(productId)
          }
        }
      },
      getTotal() {
        return this.items.reduce((total, item) => total + (item.price * item.quantity), 0)
      },
      getItemCount() {
        return this.items.reduce((count, item) => count + item.quantity, 0)
      },
      clearCart() {
        this.items = []
      }
    })

    provide('cart', cart)
    return { cart }
  }
}
</script>

<style scoped>
.cart-icon {
  position: relative;
}

.cart-link {
  font-size: 1.5rem;
  text-decoration: none;
  color: var(--text-primary);
  position: relative;
  padding: 0.5rem;
  border-radius: 50%;
  transition: background-color var(--transition-fast);
}

.cart-link:hover {
  background-color: var(--surface-secondary);
}

.cart-count {
  position: absolute;
  top: -8px;
  right: -8px;
  background: var(--error-color);
  color: white;
  border-radius: 50%;
  padding: 2px 6px;
  font-size: 0.8rem;
  font-weight: bold;
  min-width: 18px;
  text-align: center;
  box-shadow: var(--shadow-sm);
}

.nav-brand {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.nav-logo {
  height: 50px;
  width: auto;
  object-fit: contain;
}

/* Responsive navigation */
@media (max-width: 768px) {
  .nav-brand {
    gap: 0.5rem;
  }

  .nav-logo {
    height: 35px;
  }

  nav h1 {
    font-size: 1.2rem;
  }

  nav ul {
    display: none; /* Hide navigation links on mobile for cleaner look */
  }

  .cart-icon {
    margin-left: auto;
  }
}
</style>