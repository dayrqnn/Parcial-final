<template>
  <div class="about">
    <!-- Hero Section -->
    <section class="hero">
      <div class="container">
        <div class="hero-content">
          <h1>Sobre Nosotros</h1>
          <h2>Conoce nuestra historia y compromiso</h2>
          <p>Desde 2020, OLP IMPORTACIONES ha sido el puente entre las mejores marcas internacionales y los profesionales de la belleza en Colombia.</p>
        </div>
      </div>
    </section>

    <!-- Main Content -->
    <section class="about-content">
      <div class="container">
        <div class="content-grid">
          <!-- Company Story -->
          <div class="story-section">
            <div class="story-header">
              <div class="story-icon">🏢</div>
              <h2>Nuestra Historia</h2>
            </div>
            <p>
              OLP IMPORTACIONES S.A.S. nació con la visión de revolucionar el mercado colombiano de productos profesionales de belleza.
              Fundada en 2020, nuestra empresa se ha convertido en el principal importador y distribuidor de herramientas y accesorios
              para manicura, pedicura y barbería de las marcas más reconocidas internacionalmente.
            </p>
            <p>
              Con más de 3 años de experiencia, hemos construido relaciones sólidas con proveedores de primer nivel y hemos
              establecido una red de distribución que cubre todo el territorio colombiano, desde las principales ciudades
              hasta las zonas más remotas.
            </p>
          </div>

          <!-- Mission & Vision -->
          <div class="values-section">
            <div class="value-card">
              <div class="value-icon">🎯</div>
              <h3>Misión</h3>
              <p>
                Ser la empresa líder en importación y distribución de productos profesionales de belleza en Colombia,
                ofreciendo calidad, innovación y servicio excepcional a nuestros clientes, contribuyendo al desarrollo
                del sector de la belleza nacional.
              </p>
            </div>

            <div class="value-card">
              <div class="value-icon">🔭</div>
              <h3>Visión</h3>
              <p>
                Convertirnos en el referente nacional e internacional en productos de belleza profesional,
                expandiendo nuestro alcance y consolidando alianzas estratégicas con las mejores marcas del mundo,
                manteniendo siempre nuestro compromiso con la calidad y el servicio.
              </p>
            </div>
          </div>

          <!-- Corporate Values -->
          <div class="corporate-values">
            <h2>Valores Corporativos</h2>
            <div class="values-grid">
              <div class="value-item">
                <div class="value-number">01</div>
                <h4>Calidad Suprema</h4>
                <p>Solo trabajamos con productos de la más alta calidad, garantizando durabilidad y rendimiento excepcional.</p>
              </div>

              <div class="value-item">
                <div class="value-number">02</div>
                <h4>Compromiso con el Cliente</h4>
                <p>Nuestros clientes son nuestra prioridad. Ofrecemos asesoría especializada y soporte continuo.</p>
              </div>

              <div class="value-item">
                <div class="value-number">03</div>
                <h4>Innovación Constante</h4>
                <p>Mantenemos actualizado nuestro portafolio con las últimas tendencias y tecnologías del mercado.</p>
              </div>

              <div class="value-item">
                <div class="value-number">04</div>
                <h4>Responsabilidad Social</h4>
                <p>Contribuimos al desarrollo de la comunidad y apoyamos iniciativas sociales en el sector de la belleza.</p>
              </div>

              <div class="value-item">
                <div class="value-number">05</div>
                <h4>Excelencia en el Servicio</h4>
                <p>Brindamos un servicio excepcional con entregas oportunas y atención personalizada.</p>
              </div>

              <div class="value-item">
                <div class="value-number">06</div>
                <h4>Integridad Empresarial</h4>
                <p>Operamos con total transparencia, ética y cumplimiento de todas las normativas vigentes.</p>
              </div>
            </div>
          </div>

          <!-- Statistics -->
          <div class="stats-section">
            <h2>Nuestros Números</h2>
            <div class="stats-grid">
              <div class="stat-item">
                <div class="stat-number">3+</div>
                <div class="stat-label">Años de Experiencia</div>
              </div>

              <div class="stat-item">
                <div class="stat-number">50+</div>
                <div class="stat-label">Marcas Representadas</div>
              </div>

              <div class="stat-item">
                <div class="stat-number">1000+</div>
                <div class="stat-label">Clientes Satisfechos</div>
              </div>

              <div class="stat-item">
                <div class="stat-number">24/7</div>
                <div class="stat-label">Soporte Disponible</div>
              </div>
            </div>
          </div>

          <!-- Team Section -->
          <div class="team-section">
            <h2>Nuestro Equipo</h2>
            <p>
              Contamos con un equipo multidisciplinario de profesionales apasionados por el sector de la belleza.
              Nuestros expertos en importación, logística, mercadeo y atención al cliente trabajan coordinadamente
              para ofrecer la mejor experiencia a nuestros clientes.
            </p>

            <div class="team-highlights">
              <div class="team-highlight">
                <div class="highlight-icon">👥</div>
                <h4>Equipo Especializado</h4>
                <p>Profesionales con amplia experiencia en el sector de la belleza y la distribución.</p>
              </div>

              <div class="team-highlight">
                <div class="highlight-icon">🎓</div>
                <h4>Capacitación Continua</h4>
                <p>Mantenemos actualizados nuestros conocimientos con las últimas tendencias del mercado.</p>
              </div>

              <div class="team-highlight">
                <div class="highlight-icon">🤝</div>
                <h4>Relaciones Estratégicas</h4>
                <p>Construimos alianzas sólidas con proveedores y clientes para garantizar el éxito mutuo.</p>
              </div>
            </div>
          </div>

          <!-- Company Image -->
          <div class="company-showcase">
            <div class="showcase-placeholder">
              <div class="showcase-icon">🏢</div>
              <h3>OLP IMPORTACIONES S.A.S.</h3>
              <p>Tu socio confiable en productos de belleza profesional</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Call to Action -->
    <section class="cta-section">
      <div class="container">
        <div class="cta-content">
          <h2>¿Listo para trabajar con nosotros?</h2>
          <p>Descubre nuestro catálogo completo y encuentra los productos perfectos para tu negocio.</p>
          <div class="cta-buttons">
            <router-link to="/products" class="btn btn--primary btn--large">Ver Productos</router-link>
            <router-link to="/contact" class="btn btn--secondary btn--large">Contáctanos</router-link>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'AboutView'
}
</script>

<style scoped>
.about {
  min-height: 100vh;
}

/* Hero Section */
.hero {
  background: linear-gradient(135deg, var(--primary-light) 0%, rgba(255, 255, 255, 0.9) 100%);
  padding: var(--spacing-3xl) 0;
  text-align: center;
}

.hero-content h1 {
  font-size: var(--font-size-4xl);
  color: var(--primary-color);
  margin-bottom: var(--spacing-md);
  font-weight: var(--font-weight-bold);
}

.hero-content h2 {
  font-size: var(--font-size-xl);
  color: var(--text-secondary);
  margin-bottom: var(--spacing-lg);
  font-weight: var(--font-weight-medium);
}

.hero-content p {
  font-size: var(--font-size-lg);
  color: var(--text-secondary);
  max-width: 600px;
  margin: 0 auto;
  line-height: 1.6;
}

/* Main Content */
.about-content {
  padding: var(--spacing-3xl) 0;
  background: var(--surface-primary);
}

.content-grid {
  display: grid;
  gap: var(--spacing-3xl);
  max-width: 1200px;
  margin: 0 auto;
}

/* Story Section */
.story-section {
  background: var(--surface-primary);
  padding: var(--spacing-2xl);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-md);
  border: 1px solid var(--surface-tertiary);
}

.story-header {
  display: flex;
  align-items: center;
  gap: var(--spacing-lg);
  margin-bottom: var(--spacing-xl);
}

.story-icon {
  font-size: var(--font-size-4xl);
  background: var(--primary-light);
  padding: var(--spacing-md);
  border-radius: var(--border-radius-md);
}

.story-section h2 {
  font-size: var(--font-size-3xl);
  color: var(--primary-color);
  margin: 0;
  font-weight: var(--font-weight-semibold);
}

.story-section p {
  color: var(--text-secondary);
  line-height: 1.7;
  font-size: var(--font-size-base);
  margin-bottom: var(--spacing-lg);
}

/* Values Section */
.values-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-xl);
}

.value-card {
  background: var(--surface-primary);
  padding: var(--spacing-xl);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-md);
  border: 1px solid var(--surface-tertiary);
  transition: all var(--transition-normal);
}

.value-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
}

.value-icon {
  font-size: var(--font-size-3xl);
  margin-bottom: var(--spacing-md);
  display: block;
}

.value-card h3 {
  font-size: var(--font-size-xl);
  color: var(--primary-color);
  margin-bottom: var(--spacing-md);
  font-weight: var(--font-weight-semibold);
}

.value-card p {
  color: var(--text-secondary);
  line-height: 1.6;
  font-size: var(--font-size-base);
}

/* Corporate Values */
.corporate-values {
  background: var(--surface-secondary);
  padding: var(--spacing-3xl);
  border-radius: var(--border-radius-lg);
}

.corporate-values h2 {
  font-size: var(--font-size-3xl);
  color: var(--primary-color);
  text-align: center;
  margin-bottom: var(--spacing-2xl);
  font-weight: var(--font-weight-semibold);
}

.values-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--spacing-xl);
}

.value-item {
  background: var(--surface-primary);
  padding: var(--spacing-xl);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-sm);
  border-left: 4px solid var(--primary-color);
  transition: all var(--transition-normal);
}

.value-item:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.value-number {
  font-size: var(--font-size-2xl);
  font-weight: var(--font-weight-bold);
  color: var(--primary-color);
  margin-bottom: var(--spacing-sm);
  display: block;
}

.value-item h4 {
  font-size: var(--font-size-lg);
  color: var(--primary-color);
  margin-bottom: var(--spacing-md);
  font-weight: var(--font-weight-semibold);
}

.value-item p {
  color: var(--text-secondary);
  line-height: 1.6;
  font-size: var(--font-size-base);
  margin: 0;
}

/* Stats Section */
.stats-section {
  background: linear-gradient(135deg, var(--primary-color) 0%, var(--primary-dark) 100%);
  padding: var(--spacing-3xl);
  border-radius: var(--border-radius-lg);
  color: white;
  text-align: center;
}

.stats-section h2 {
  font-size: var(--font-size-3xl);
  margin-bottom: var(--spacing-2xl);
  font-weight: var(--font-weight-semibold);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: var(--spacing-xl);
}

.stat-item {
  background: rgba(255, 255, 255, 0.1);
  padding: var(--spacing-xl);
  border-radius: var(--border-radius-lg);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.stat-number {
  font-size: var(--font-size-4xl);
  font-weight: var(--font-weight-bold);
  margin-bottom: var(--spacing-sm);
  display: block;
}

.stat-label {
  font-size: var(--font-size-base);
  opacity: 0.9;
  font-weight: var(--font-weight-medium);
}

/* Team Section */
.team-section {
  background: var(--surface-primary);
  padding: var(--spacing-2xl);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-md);
  border: 1px solid var(--surface-tertiary);
}

.team-section h2 {
  font-size: var(--font-size-3xl);
  color: var(--primary-color);
  margin-bottom: var(--spacing-lg);
  font-weight: var(--font-weight-semibold);
  text-align: center;
}

.team-section > p {
  color: var(--text-secondary);
  line-height: 1.7;
  font-size: var(--font-size-lg);
  text-align: center;
  margin-bottom: var(--spacing-2xl);
  max-width: 800px;
  margin-left: auto;
  margin-right: auto;
}

.team-highlights {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: var(--spacing-xl);
}

.team-highlight {
  text-align: center;
  padding: var(--spacing-lg);
  background: var(--surface-secondary);
  border-radius: var(--border-radius-lg);
  transition: all var(--transition-normal);
}

.team-highlight:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.highlight-icon {
  font-size: var(--font-size-4xl);
  margin-bottom: var(--spacing-md);
  display: block;
}

.team-highlight h4 {
  font-size: var(--font-size-lg);
  color: var(--primary-color);
  margin-bottom: var(--spacing-md);
  font-weight: var(--font-weight-semibold);
}

.team-highlight p {
  color: var(--text-secondary);
  line-height: 1.6;
  font-size: var(--font-size-base);
  margin: 0;
}

/* Company Showcase */
.company-showcase {
  background: var(--surface-primary);
  padding: var(--spacing-2xl);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-md);
  border: 1px solid var(--surface-tertiary);
  text-align: center;
}

.showcase-placeholder {
  background: linear-gradient(135deg, var(--primary-light) 0%, var(--surface-secondary) 100%);
  padding: var(--spacing-3xl);
  border-radius: var(--border-radius-lg);
  border: 2px dashed var(--primary-color);
  transition: all var(--transition-normal);
}

.showcase-placeholder:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
}

.showcase-icon {
  font-size: var(--font-size-5xl);
  margin-bottom: var(--spacing-lg);
  display: block;
}

.showcase-placeholder h3 {
  font-size: var(--font-size-xl);
  color: var(--primary-color);
  margin-bottom: var(--spacing-md);
  font-weight: var(--font-weight-semibold);
}

.showcase-placeholder p {
  color: var(--text-secondary);
  font-size: var(--font-size-base);
  margin: 0;
}

/* Call to Action Section */
.cta-section {
  background: var(--surface-secondary);
  padding: var(--spacing-3xl) 0;
}

.cta-content {
  text-align: center;
  max-width: 600px;
  margin: 0 auto;
}

.cta-content h2 {
  font-size: var(--font-size-3xl);
  color: var(--primary-color);
  margin-bottom: var(--spacing-lg);
  font-weight: var(--font-weight-semibold);
}

.cta-content p {
  font-size: var(--font-size-lg);
  color: var(--text-secondary);
  margin-bottom: var(--spacing-2xl);
  line-height: 1.6;
}

.cta-buttons {
  display: flex;
  gap: var(--spacing-lg);
  justify-content: center;
  flex-wrap: wrap;
}

/* Responsive Design */
@media (max-width: 768px) {
  .about {
    padding: 0;
  }

  .hero {
    padding: var(--spacing-2xl) var(--spacing-md);
  }

  .hero-content h1 {
    font-size: var(--font-size-3xl);
  }

  .hero-content h2 {
    font-size: var(--font-size-lg);
  }

  .hero-content p {
    font-size: var(--font-size-base);
  }

  .content-grid {
    gap: var(--spacing-2xl);
  }

  .values-section {
    grid-template-columns: 1fr;
  }

  .corporate-values {
    padding: var(--spacing-2xl);
  }

  .values-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-lg);
  }

  .stats-section {
    padding: var(--spacing-2xl);
  }

  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: var(--spacing-lg);
  }

  .team-highlights {
    grid-template-columns: 1fr;
  }

  .cta-section {
    padding: var(--spacing-2xl) 0;
  }

  .cta-buttons {
    flex-direction: column;
    align-items: center;
  }
}

@media (max-width: 480px) {
  .hero-content h1 {
    font-size: var(--font-size-2xl);
  }

  .hero-content h2 {
    font-size: var(--font-size-base);
  }

  .stats-grid {
    grid-template-columns: 1fr;
  }

  .corporate-values h2,
  .stats-section h2,
  .team-section h2,
  .cta-content h2 {
    font-size: var(--font-size-2xl);
  }
}
</style>