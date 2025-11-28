<template>
  <div class="checkout">
    <div class="container">
      <h1>Checkout</h1>

      <div v-if="cart.items.length === 0" class="empty-checkout">
        <h2>No hay productos en el carrito</h2>
        <router-link to="/products" class="btn-primary">Ver Productos</router-link>
      </div>

      <div v-else class="checkout-content">
        <div class="checkout-summary">
          <h2>Resumen del Pedido</h2>
          <div class="order-items">
            <div v-for="item in cart.items" :key="item.id" class="order-item">
              <span>{{ item.name }} x {{ item.quantity }}</span>
              <span>${{ (item.price * item.quantity).toFixed(2) }}</span>
            </div>
          </div>
          <div class="order-total">
            <strong>Total: ${{ cart.getTotal().toFixed(2) }}</strong>
          </div>
        </div>

        <form @submit.prevent="processPayment" class="payment-form">
          <h2>Información de Pago</h2>

          <div class="form-group">
            <label for="name">Nombre Completo</label>
            <input type="text" id="name" v-model="paymentData.name" required>
          </div>

          <div class="form-group">
            <label for="email">Correo Electrónico</label>
            <input type="email" id="email" v-model="paymentData.email" required>
          </div>

          <div class="form-group">
            <label for="address">Dirección de Envío</label>
            <textarea id="address" v-model="paymentData.address" required></textarea>
          </div>

          <div class="form-group">
            <label for="cardNumber">Número de Tarjeta</label>
            <input type="text" id="cardNumber" v-model="paymentData.cardNumber" placeholder="1234 5678 9012 3456" required>
          </div>

          <div class="form-row">
            <div class="form-group">
              <label for="expiry">Fecha de Expiración</label>
              <input type="text" id="expiry" v-model="paymentData.expiry" placeholder="MM/YY" required>
            </div>
            <div class="form-group">
              <label for="cvv">CVV</label>
              <input type="text" id="cvv" v-model="paymentData.cvv" placeholder="123" required>
            </div>
          </div>

          <button type="submit" class="btn-primary" :disabled="isProcessing">
            {{ isProcessing ? 'Procesando...' : 'Confirmar Pago' }}
          </button>
        </form>
      </div>
    </div>
  </div>
</template>

<script>
import { inject, ref } from 'vue'
import { useRouter } from 'vue-router'

export default {
  name: 'CheckoutView',
  setup() {
    const cart = inject('cart')
    const router = useRouter()
    const isProcessing = ref(false)

    const paymentData = ref({
      name: '',
      email: '',
      address: '',
      cardNumber: '',
      expiry: '',
      cvv: ''
    })

    const processPayment = async () => {
      if (!validateForm()) return

      isProcessing.value = true

      // Simulate payment processing
      setTimeout(() => {
        alert('¡Pago procesado exitosamente! Gracias por tu compra.')
        cart.clearCart()
        router.push('/')
      }, 2000)
    }

    const validateForm = () => {
      // Basic validation
      if (!paymentData.value.name.trim()) {
        alert('Por favor ingresa tu nombre')
        return false
      }
      if (!paymentData.value.email.includes('@')) {
        alert('Por favor ingresa un correo válido')
        return false
      }
      if (!paymentData.value.address.trim()) {
        alert('Por favor ingresa tu dirección')
        return false
      }
      if (paymentData.value.cardNumber.replace(/\s/g, '').length < 16) {
        alert('Por favor ingresa un número de tarjeta válido')
        return false
      }
      return true
    }

    return {
      cart,
      paymentData,
      isProcessing,
      processPayment
    }
  }
}
</script>

<style scoped>
.checkout {
  padding: var(--spacing-3xl) 0;
  min-height: 70vh;
  background: var(--surface-primary);
}

.checkout-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-3xl);
  max-width: 1000px;
  margin: 0 auto;
}

.checkout-summary {
  background: var(--surface-primary);
  padding: var(--spacing-2xl);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-md);
  border: 1px solid var(--surface-tertiary);
}

.checkout-summary h2 {
  margin-top: 0;
  color: var(--primary-color);
  font-size: var(--font-size-xl);
  font-weight: var(--font-weight-semibold);
}

.order-items {
  margin: var(--spacing-lg) 0;
}

.order-item {
  display: flex;
  justify-content: space-between;
  padding: var(--spacing-md) 0;
  border-bottom: 1px solid var(--surface-tertiary);
  align-items: center;
}

.order-item span:first-child {
  color: var(--text-secondary);
  font-size: var(--font-size-base);
}

.order-item span:last-child {
  color: var(--text-primary);
  font-weight: var(--font-weight-medium);
  font-size: var(--font-size-base);
}

.order-total {
  margin-top: var(--spacing-lg);
  padding-top: var(--spacing-lg);
  border-top: 2px solid var(--primary-color);
  text-align: right;
  font-size: var(--font-size-xl);
  color: var(--primary-color);
  font-weight: var(--font-weight-bold);
}

.payment-form {
  background: var(--surface-primary);
  padding: var(--spacing-2xl);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-md);
  border: 1px solid var(--surface-tertiary);
}

.payment-form h2 {
  margin-top: 0;
  color: var(--primary-color);
  font-size: var(--font-size-xl);
  font-weight: var(--font-weight-semibold);
  margin-bottom: var(--spacing-lg);
}

.form-group {
  margin-bottom: var(--spacing-lg);
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-lg);
}

.form-label {
  display: block;
  margin-bottom: var(--spacing-sm);
  font-weight: var(--font-weight-medium);
  color: var(--text-primary);
  font-size: var(--font-size-base);
}

.form-input,
.form-textarea {
  width: 100%;
  padding: var(--spacing-md);
  border: 2px solid var(--surface-tertiary);
  border-radius: var(--border-radius-md);
  font-family: var(--font-family-primary);
  font-size: var(--font-size-base);
  background-color: var(--surface-primary);
  transition: border-color var(--transition-fast);
  color: var(--text-primary);
}

.form-input:focus,
.form-textarea:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(173, 20, 87, 0.1);
}

.form-textarea {
  resize: vertical;
  min-height: 100px;
  line-height: 1.5;
}

.btn-primary {
  width: 100%;
  padding: var(--spacing-lg);
  background: var(--primary-color);
  color: white;
  border: none;
  border-radius: var(--border-radius-md);
  font-size: var(--font-size-lg);
  font-weight: var(--font-weight-medium);
  cursor: pointer;
  margin-top: var(--spacing-lg);
  transition: all var(--transition-normal);
  box-shadow: var(--shadow-sm);
}

.btn-primary:hover:not(:disabled) {
  background: var(--primary-dark);
  transform: translateY(-1px);
  box-shadow: var(--shadow-md);
}

.btn-primary:disabled {
  background: var(--text-light);
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

.empty-checkout {
  text-align: center;
  padding: var(--spacing-3xl) var(--spacing-lg);
  max-width: 500px;
  margin: 0 auto;
}

.empty-checkout h2 {
  color: var(--text-secondary);
  margin-bottom: var(--spacing-2xl);
  font-size: var(--font-size-2xl);
}

@media (max-width: 768px) {
  .checkout {
    padding: var(--spacing-2xl) 0;
  }

  .checkout-content {
    grid-template-columns: 1fr;
    gap: var(--spacing-2xl);
  }

  .checkout-summary,
  .payment-form {
    padding: var(--spacing-lg);
  }

  .form-row {
    grid-template-columns: 1fr;
    gap: var(--spacing-md);
  }

  .order-total {
    text-align: center;
    font-size: var(--font-size-lg);
  }
}

@media (max-width: 480px) {
  .checkout-summary,
  .payment-form {
    padding: var(--spacing-md);
  }

  .checkout-summary h2,
  .payment-form h2 {
    font-size: var(--font-size-lg);
  }
}
</style>