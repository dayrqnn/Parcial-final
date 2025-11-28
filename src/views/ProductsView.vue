<template>
  <div class="products">
    <div class="container">
      <section class="hero">
        <h1>Productos de Belleza</h1>
        <p>Descubre nuestra colección de herramientas profesionales para el cuidado de uñas y belleza.</p>
      </section>

      <section class="content">
        <h2>Nuestros Productos</h2>
        <div class="products-grid">
          <div v-for="product in products" :key="product.id" class="product">
            <img :src="product.image" :alt="product.name" class="product-image">
            <h3>{{ product.name }}</h3>
            <p>{{ product.description }}</p>
            <p class="price">${{ product.price.toLocaleString() }}</p>
            <button @click="addToCart(product)" class="add-to-cart-btn">Agregar al Carrito</button>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<script>
import { inject, ref } from 'vue'

export default {
  name: 'ProductsView',
  setup() {
    const cart = inject('cart')

    const products = ref([
      {
        id: 1,
        name: 'Cortacutícula Merheje Basico',
        description: 'Herramienta precisa para el cuidado de cutículas.',
        price: 6500,
        image: '/images/Cortacuticula merheje basico-jpg.png'
      },
      {
        id: 2,
        name: 'Cortacuticula Mundial FLEX con Espátula',
        description: 'Cortacutículas flexible con espátula integrada para mayor precisión.',
        price: 8800,
        image: '/images/Cortacuticula-Mundial-Flex-con-espatula.png'
      },
      {
        id: 3,
        name: 'Cortacuticula Mundial Fragance',
        description: 'Cortacutículas con diseño elegante y fragancia incorporada.',
        price: 8500,
        image: '/images/Cortacuticula Mundial Fragance.png'
      },
      {
        id: 4,
        name: 'Cortacuticula Mundial Sandy',
        description: 'Cortacutículas con acabado arenoso para mejor agarre.',
        price: 9000,
        image: '/images/Cortacuticula Mundial Sandy.png'
      },
      {
        id: 5,
        name: 'Cortacuticula Mundial Metálico',
        description: 'Cortacutículas con acabado metálico resistente y duradero.',
        price: 12000,
        image: '/images/Cortacuticula Mundial Metálico.png'
      },
      {
        id: 6,
        name: 'Tijeras para Uñas Enkor',
        description: 'Tijeras de alta calidad para cortes precisos.',
        price: 6700,
        image: '/images/Tijeras para Uñas Enkor.png'
      },
      {
        id: 7,
        name: 'Tijera Mundial Flex Sencilla',
        description: 'Tijeras flexibles para cortes suaves y precisos.',
        price: 4500,
        image: '/images/Tijera Mundial Flex Sencilla.png'
      },
      {
        id: 8,
        name: 'Tijera Mundial Corte Red',
        description: 'Tijeras especializadas para cortes redondeados.',
        price: 8300,
        image: '/images/Tijera Mundial Corte Red.png'
      },
      {
        id: 9,
        name: 'Brochas Eco x5 UND',
        description: 'Brochas profesionales para manicura y pedicura.',
        price: 11000,
        image: '/images/Brochas Eco x5 UND.png'
      },
      {
        id: 10,
        name: 'Pomos Eco x2 UND',
        description: 'Pomos ergonómicos para aplicación de esmaltes.',
        price: 3500,
        image: '/images/Pomos Eco x2 UND.png'
      },
      {
        id: 11,
        name: 'Corta Uñas TRIM',
        description: 'Cortauñas resistente y duradero.',
        price: 5000,
        image: '/images/Corta Uñas TRIM.png'
      }
    ])

    const addToCart = (product) => {
      cart.addItem(product)
    }

    return {
      products,
      addToCart
    }
  }
}
</script>

<style scoped>
.hero {
  text-align: center;
  padding: var(--spacing-3xl) 0;
  background: linear-gradient(135deg, var(--primary-light) 0%, rgba(255, 255, 255, 0.9) 100%);
  border-radius: var(--border-radius-lg);
  margin-bottom: var(--spacing-2xl);
  box-shadow: var(--shadow-md);
}

.hero h1 {
  font-size: var(--font-size-4xl);
  margin-bottom: var(--spacing-md);
  color: var(--primary-color);
  font-weight: var(--font-weight-bold);
}

.hero p {
  font-size: var(--font-size-lg);
  margin-bottom: var(--spacing-lg);
  color: var(--text-secondary);
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: var(--spacing-xl);
  margin-top: var(--spacing-xl);
}

.product {
  background: var(--surface-primary);
  padding: var(--spacing-lg);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-md);
  text-align: center;
  transition: all var(--transition-normal);
  border: 1px solid var(--surface-tertiary);
}

.product:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
  border-color: var(--primary-light);
}

.product-image {
  max-width: 100%;
  height: 220px;
  object-fit: cover;
  border-radius: var(--border-radius-md);
  margin-bottom: var(--spacing-md);
  box-shadow: var(--shadow-sm);
}

.product h3 {
  margin-bottom: var(--spacing-md);
  color: var(--primary-color);
  font-size: var(--font-size-lg);
  font-weight: var(--font-weight-semibold);
  min-height: 3rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.product p {
  color: var(--text-secondary);
  margin-bottom: var(--spacing-lg);
  line-height: 1.5;
  min-height: 3rem;
}

.product .price {
  font-weight: var(--font-weight-bold);
  font-size: var(--font-size-xl);
  color: var(--primary-color);
  margin-bottom: var(--spacing-lg);
  display: block;
}

.add-to-cart-btn {
  background: var(--primary-color);
  color: white;
  border: none;
  padding: var(--spacing-md) var(--spacing-lg);
  border-radius: var(--border-radius-md);
  cursor: pointer;
  font-weight: var(--font-weight-medium);
  font-size: var(--font-size-base);
  width: 100%;
  transition: all var(--transition-normal);
  box-shadow: var(--shadow-sm);
}

.add-to-cart-btn:hover {
  background: var(--primary-dark);
  transform: translateY(-1px);
  box-shadow: var(--shadow-md);
}

.add-to-cart-btn:active {
  transform: translateY(0);
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .hero {
    padding: var(--spacing-2xl) var(--spacing-md);
  }

  .hero h1 {
    font-size: var(--font-size-3xl);
  }

  .hero p {
    font-size: var(--font-size-base);
  }

  .products-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-lg);
  }

  .product {
    padding: var(--spacing-md);
  }

  .product-image {
    height: 180px;
  }
}

@media (max-width: 480px) {
  .hero h1 {
    font-size: var(--font-size-2xl);
  }

  .products-grid {
    gap: var(--spacing-md);
  }
}
</style>