<template>
  <div class="home">
    <!-- Hero section with company branding -->
    <section class="hero">
      <div class="container">
        <div class="hero-content">
          <h1>OLP IMPORTACIONES</h1>
          <h2>Productos Profesionales para la Belleza</h2>
          <p>Importadores y distribuidores especializados en herramientas de manicura, pedicura y productos para barbería de las mejores marcas del mercado colombiano.</p>
          <div class="hero-actions">
            <router-link to="/products" class="btn btn--primary">Ver Productos</router-link>
            <router-link to="/about" class="btn btn--secondary">Conócenos</router-link>
          </div>
        </div>
      </div>
    </section>

    <!-- Featured products section -->
    <section class="featured">
      <div class="container">
        <h2>Nuestros Productos Destacados</h2>
        <div class="featured-grid">
          <div class="featured-item">
            <div class="featured-icon">✂️</div>
            <h3>Herramientas de Corte</h3>
            <p>Tijeras profesionales y cortaúñas de alta calidad para resultados precisos.</p>
          </div>
          <div class="featured-item">
            <div class="featured-icon">💅</div>
            <h3>Accesorios de Manicura</h3>
            <p>Pomos, brochas y herramientas especializadas para tratamientos profesionales.</p>
          </div>
          <div class="featured-item">
            <div class="featured-icon">💇</div>
            <h3>Productos para Barbería</h3>
            <p>Cortadoras, alisadores y tratamientos especializados para barberías.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Call to action section -->
    <section class="cta">
      <div class="container">
        <div class="cta-content">
          <h2>¿Listo para elevar tu negocio?</h2>
          <p>Descubre nuestra amplia gama de productos profesionales con los mejores precios del mercado.</p>
          <router-link to="/products" class="btn btn--primary btn--large">Explorar Catálogo</router-link>
        </div>
      </div>
    </section>

    <!-- Company showcase section -->
    <section class="showcase">
      <div class="container">
        <div class="showcase-content">
          <img src="/images/LOGO 2.png" alt="OLP IMPORTACIONES - Productos de Belleza" class="showcase-image">
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'HomeView'
}
</script>

<style scoped>
.home {
  min-height: 100vh;
}

/* Hero Section with Logo Background */
.hero {
  position: relative;
  min-height: 80vh;
  display: flex;
  align-items: center;
  background: linear-gradient(135deg, rgba(252, 228, 236, 0.95) 0%, rgba(255, 255, 255, 0.9) 100%),
              url('/images/LOGO 2.png') center/cover no-repeat;
  background-attachment: fixed;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(173, 20, 87, 0.05);
  z-index: 1;
}

.hero .container {
  position: relative;
  z-index: 2;
}

.hero-content {
  text-align: center;
  max-width: 800px;
  margin: 0 auto;
  color: var(--text-primary);
}

.hero h1 {
  font-size: var(--font-size-5xl);
  font-weight: var(--font-weight-bold);
  margin-bottom: var(--spacing-md);
  color: var(--primary-color);
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.hero h2 {
  font-size: var(--font-size-2xl);
  font-weight: var(--font-weight-medium);
  margin-bottom: var(--spacing-lg);
  color: var(--text-primary);
}

.hero p {
  font-size: var(--font-size-lg);
  line-height: 1.6;
  margin-bottom: var(--spacing-2xl);
  color: var(--text-secondary);
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.hero-actions {
  display: flex;
  gap: var(--spacing-lg);
  justify-content: center;
  flex-wrap: wrap;
}

.btn {
  padding: var(--spacing-md) var(--spacing-xl);
  border-radius: var(--border-radius-md);
  font-weight: var(--font-weight-medium);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: all var(--transition-normal);
  box-shadow: var(--shadow-sm);
  min-height: 48px;
}

.btn--primary {
  background: var(--primary-color);
  color: white;
}

.btn--primary:hover {
  background: var(--primary-dark);
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.btn--secondary {
  background: var(--surface-primary);
  color: var(--text-primary);
  border: 2px solid var(--primary-color);
}

.btn--secondary:hover {
  background: var(--primary-color);
  color: white;
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.btn--large {
  padding: var(--spacing-lg) var(--spacing-2xl);
  font-size: var(--font-size-lg);
}

/* Featured Section */
.featured {
  padding: var(--spacing-3xl) 0;
  background: var(--surface-primary);
}

.featured h2 {
  text-align: center;
  font-size: var(--font-size-3xl);
  color: var(--primary-color);
  margin-bottom: var(--spacing-2xl);
}

.featured-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--spacing-xl);
  margin-top: var(--spacing-xl);
}

.featured-item {
  background: var(--surface-primary);
  padding: var(--spacing-xl);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-md);
  text-align: center;
  border: 1px solid var(--surface-tertiary);
  transition: all var(--transition-normal);
}

.featured-item:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
  border-color: var(--primary-light);
}

.featured-icon {
  font-size: var(--font-size-4xl);
  margin-bottom: var(--spacing-md);
  display: block;
}

.featured-item h3 {
  font-size: var(--font-size-xl);
  color: var(--primary-color);
  margin-bottom: var(--spacing-md);
  font-weight: var(--font-weight-semibold);
}

.featured-item p {
  color: var(--text-secondary);
  line-height: 1.6;
}

/* Call to Action Section */
.cta {
  background: linear-gradient(135deg, var(--primary-color) 0%, var(--primary-dark) 100%);
  padding: var(--spacing-3xl) 0;
  color: white;
}

.cta-content {
  text-align: center;
  max-width: 600px;
  margin: 0 auto;
}

.cta h2 {
  font-size: var(--font-size-3xl);
  margin-bottom: var(--spacing-lg);
  font-weight: var(--font-weight-bold);
}

.cta p {
  font-size: var(--font-size-lg);
  margin-bottom: var(--spacing-2xl);
  opacity: 0.9;
}

/* Showcase Section */
.showcase {
  padding: var(--spacing-3xl) 0;
  background: var(--surface-secondary);
}

.showcase-content {
  text-align: center;
}

.showcase-image {
  max-width: 100%;
  height: auto;
  max-height: 400px;
  object-fit: contain;
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-lg);
  border: 2px solid var(--surface-tertiary);
}

/* Responsive Design */
@media (max-width: 768px) {
  .hero {
    min-height: 60vh;
    background-attachment: scroll;
  }

  .hero h1 {
    font-size: var(--font-size-4xl);
  }

  .hero h2 {
    font-size: var(--font-size-xl);
  }

  .hero p {
    font-size: var(--font-size-base);
  }

  .hero-actions {
    flex-direction: column;
    align-items: center;
  }

  .btn {
    width: 100%;
    max-width: 300px;
  }

  .featured-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-lg);
  }

  .featured-item {
    padding: var(--spacing-lg);
  }

  .cta {
    padding: var(--spacing-2xl) 0;
  }

  .cta h2 {
    font-size: var(--font-size-2xl);
  }
}

@media (max-width: 480px) {
  .hero h1 {
    font-size: var(--font-size-3xl);
  }

  .hero h2 {
    font-size: var(--font-size-lg);
  }

  .featured h2 {
    font-size: var(--font-size-2xl);
  }

  .cta h2 {
    font-size: var(--font-size-xl);
  }

  .showcase {
    padding: var(--spacing-2xl) 0;
  }

  .showcase-image {
    max-height: 300px;
  }
}
</style>