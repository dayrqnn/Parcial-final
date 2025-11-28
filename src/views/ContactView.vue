<template>
  <div class="contact">
    <!-- Hero Section -->
    <section class="hero">
      <div class="container">
        <div class="hero-content">
          <h1>Contáctanos</h1>
          <p>Estamos aquí para ayudarte. Ponte en contacto con nosotros para cualquier consulta sobre nuestros productos o servicios.</p>
        </div>
      </div>
    </section>

    <!-- Contact Information & Form -->
    <section class="contact-section">
      <div class="container">
        <div class="contact-grid">
          <!-- Contact Information -->
          <div class="contact-info">
            <h2>Información de Contacto</h2>

            <div class="info-cards">
              <div class="info-card">
                <div class="info-icon">📍</div>
                <div class="info-content">
                  <h3>Dirección</h3>
                  <p>Bucaramanga, Colombia</p>
                  <p>Cl. 42 #19-09, Bolívar, Bucaramanga, Santander</p>
                </div>
              </div>

              <div class="info-card">
                <div class="info-icon">📞</div>
                <div class="info-content">
                  <h3>Teléfono</h3>
                  <p>+57 3165213436</p>
                  <p>+57 3172131802</p>
                </div>
              </div>

              <div class="info-card">
                <div class="info-icon">✉️</div>
                <div class="info-content">
                  <h3>Email</h3>
                  <p>olp-importaciones@hotmail.com</p>
                </div>
              </div>

              <div class="info-card">
                <div class="info-icon">🕒</div>
                <div class="info-content">
                  <h3>Horario de Atención</h3>
                  <p>Lunes a Viernes: 8:00 AM - 6:00 PM</p>
                  <p>Sábados: 9:00 AM - 2:00 PM</p>
                </div>
              </div>
            </div>

            <!-- Social Media -->
            <div class="social-section">
              <h3>Síguenos</h3>
              <div class="social-links">
                <a href="https://www.facebook.com/bellezaolpbga" target="_blank" class="social-link">📘 Facebook</a>
                <a href="https://www.instagram.com/olpimportaciones_bga?igsh=MTMwcnVjbWtneTFzOQ%3D%3D&utm_source=qr" target="_blank" class="social-link">📷 Instagram</a>
                <a href="https://wa.me/573012345678" target="_blank" class="social-link">💬 WhatsApp</a>
              </div>
            </div>
          </div>

          <!-- Contact Form -->
          <div class="contact-form-container">
            <h2>Envíanos un Mensaje</h2>
            <form @submit.prevent="submitForm" class="contact-form">
              <div class="form-group">
                <label for="name" class="form-label">Nombre Completo</label>
                <input type="text" id="name" v-model="form.name" class="form-input" required>
              </div>

              <div class="form-group">
                <label for="email" class="form-label">Correo Electrónico</label>
                <input type="email" id="email" v-model="form.email" class="form-input" required>
              </div>

              <div class="form-group">
                <label for="phone" class="form-label">Teléfono</label>
                <input type="tel" id="phone" v-model="form.phone" class="form-input">
              </div>

              <div class="form-group">
                <label for="subject" class="form-label">Asunto</label>
                <select id="subject" v-model="form.subject" class="form-select" required>
                  <option value="">Selecciona un asunto</option>
                  <option value="productos">Consulta sobre Productos</option>
                  <option value="precios">Información de Precios</option>
                  <option value="pedidos">Realizar Pedido</option>
                  <option value="soporte">Soporte Técnico</option>
                  <option value="otros">Otros</option>
                </select>
              </div>

              <div class="form-group">
                <label for="message" class="form-label">Mensaje</label>
                <textarea id="message" v-model="form.message" class="form-textarea" rows="5" required
                          placeholder="Describe tu consulta o solicitud..."></textarea>
              </div>

              <button type="submit" class="btn btn--primary btn--large" :disabled="!isFormValid">
                <span v-if="isSubmitting">Enviando...</span>
                <span v-else>Enviar Mensaje</span>
              </button>
            </form>

            <!-- Success message -->
            <div v-if="submitted" class="success-message">
              <div class="success-icon">✅</div>
              <h3>¡Mensaje Enviado!</h3>
              <p>Gracias por contactarnos. Te responderemos lo más pronto posible.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Map Section (Placeholder) -->
    <section class="map-section">
      <div class="container">
        <h2>Encuéntranos</h2>
        <div class="map-placeholder">
          <div class="map-icon">🗺️</div>
          <p>Ubicación de nuestra oficina en Bucaramanga, Colombia</p>
          <p class="map-address">Calle. 42 #19-09, Bolívar, Bucaramanga, Santander, Bucaramanga, Santander</p>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'ContactView',
  data() {
    return {
      form: {
        name: '',
        email: '',
        phone: '',
        subject: '',
        message: ''
      },
      submitted: false,
      isSubmitting: false
    }
  },
  computed: {
    // Computed property for form validation
    isFormValid() {
      return this.form.name &&
             this.form.email &&
             this.form.subject &&
             this.form.message;
    }
  },
  methods: {
    // Method to handle form submission
    async submitForm() {
      if (this.isFormValid) {
        this.isSubmitting = true;

        // Simulate form submission (in a real app, send to server)
        console.log('Form submitted:', this.form);

        // Simulate API call delay
        await new Promise(resolve => setTimeout(resolve, 2000));

        this.submitted = true;
        this.isSubmitting = false;

        // Reset form
        this.form = {
          name: '',
          email: '',
          phone: '',
          subject: '',
          message: ''
        };

        // Hide success message after 5 seconds
        setTimeout(() => {
          this.submitted = false;
        }, 5000);
      }
    }
  }
}
</script>

<style scoped>
.contact {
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
  margin-bottom: var(--spacing-lg);
  font-weight: var(--font-weight-bold);
}

.hero-content p {
  font-size: var(--font-size-lg);
  color: var(--text-secondary);
  max-width: 600px;
  margin: 0 auto var(--spacing-xl);
  line-height: 1.6;
}

/* Contact Section */
.contact-section {
  padding: var(--spacing-3xl) 0;
  background: var(--surface-primary);
}

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-3xl);
  align-items: start;
}

/* Contact Information */
.contact-info h2 {
  font-size: var(--font-size-3xl);
  color: var(--primary-color);
  margin-bottom: var(--spacing-2xl);
  font-weight: var(--font-weight-semibold);
}

.info-cards {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--spacing-lg);
  margin-bottom: var(--spacing-3xl);
}

.info-card {
  display: flex;
  align-items: flex-start;
  gap: var(--spacing-lg);
  padding: var(--spacing-lg);
  background: var(--surface-primary);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-md);
  border: 1px solid var(--surface-tertiary);
  transition: all var(--transition-normal);
}

.info-card:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
}

.info-icon {
  font-size: var(--font-size-3xl);
  background: var(--primary-light);
  padding: var(--spacing-md);
  border-radius: var(--border-radius-md);
  flex-shrink: 0;
}

.info-content h3 {
  font-size: var(--font-size-lg);
  color: var(--primary-color);
  margin-bottom: var(--spacing-sm);
  font-weight: var(--font-weight-semibold);
}

.info-content p {
  color: var(--text-secondary);
  margin: 0;
  line-height: 1.5;
}

/* Social Section */
.social-section h3 {
  font-size: var(--font-size-xl);
  color: var(--primary-color);
  margin-bottom: var(--spacing-lg);
  font-weight: var(--font-weight-semibold);
}

.social-links {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing-md);
}

.social-link {
  display: inline-flex;
  align-items: center;
  gap: var(--spacing-sm);
  padding: var(--spacing-sm) var(--spacing-md);
  background: var(--surface-secondary);
  color: var(--text-primary);
  text-decoration: none;
  border-radius: var(--border-radius-md);
  border: 1px solid var(--surface-tertiary);
  transition: all var(--transition-fast);
  font-weight: var(--font-weight-medium);
}

.social-link:hover {
  background: var(--primary-color);
  color: white;
  transform: translateY(-1px);
  box-shadow: var(--shadow-sm);
}

/* Contact Form */
.contact-form-container h2 {
  font-size: var(--font-size-3xl);
  color: var(--primary-color);
  margin-bottom: var(--spacing-2xl);
  font-weight: var(--font-weight-semibold);
}

.contact-form {
  background: var(--surface-primary);
  padding: var(--spacing-2xl);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-lg);
  border: 1px solid var(--surface-tertiary);
}

.form-group {
  margin-bottom: var(--spacing-lg);
}

.form-label {
  display: block;
  margin-bottom: var(--spacing-sm);
  font-weight: var(--font-weight-medium);
  color: var(--text-primary);
  font-size: var(--font-size-base);
}

.form-input,
.form-textarea,
.form-select {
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
.form-textarea:focus,
.form-select:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(173, 20, 87, 0.1);
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
  line-height: 1.5;
}

.form-select {
  cursor: pointer;
}

/* Success Message */
.success-message {
  background: linear-gradient(135deg, #e8f5e8 0%, #f1f8e9 100%);
  border: 2px solid var(--success-color);
  border-radius: var(--border-radius-lg);
  padding: var(--spacing-2xl);
  text-align: center;
  margin-top: var(--spacing-xl);
  box-shadow: var(--shadow-md);
}

.success-icon {
  font-size: var(--font-size-4xl);
  margin-bottom: var(--spacing-md);
}

.success-message h3 {
  color: var(--success-color);
  margin-bottom: var(--spacing-md);
  font-size: var(--font-size-xl);
}

.success-message p {
  color: var(--text-secondary);
  margin: 0;
  font-size: var(--font-size-base);
}

/* Map Section */
.map-section {
  padding: var(--spacing-3xl) 0;
  background: var(--surface-secondary);
}

.map-section h2 {
  text-align: center;
  font-size: var(--font-size-3xl);
  color: var(--primary-color);
  margin-bottom: var(--spacing-2xl);
  font-weight: var(--font-weight-semibold);
}

.map-placeholder {
  background: var(--surface-primary);
  padding: var(--spacing-3xl);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-md);
  text-align: center;
  border: 1px solid var(--surface-tertiary);
}

.map-icon {
  font-size: var(--font-size-5xl);
  margin-bottom: var(--spacing-lg);
}

.map-placeholder p {
  color: var(--text-secondary);
  font-size: var(--font-size-lg);
  margin-bottom: var(--spacing-sm);
}

.map-address {
  color: var(--primary-color);
  font-weight: var(--font-weight-semibold);
  font-size: var(--font-size-base);
}

/* Responsive Design */
@media (max-width: 768px) {
  .hero {
    padding: var(--spacing-2xl) var(--spacing-md);
  }

  .hero-content h1 {
    font-size: var(--font-size-3xl);
  }

  .hero-content p {
    font-size: var(--font-size-base);
  }

  .contact-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-2xl);
  }

  .contact-info h2,
  .contact-form-container h2 {
    font-size: var(--font-size-2xl);
  }

  .info-card {
    flex-direction: column;
    text-align: center;
    gap: var(--spacing-md);
  }

  .social-links {
    justify-content: center;
  }

  .contact-form {
    padding: var(--spacing-lg);
  }

  .map-placeholder {
    padding: var(--spacing-2xl);
  }

  .map-section h2 {
    font-size: var(--font-size-2xl);
  }
}

@media (max-width: 480px) {
  .hero-content h1 {
    font-size: var(--font-size-2xl);
  }

  .contact-info h2,
  .contact-form-container h2 {
    font-size: var(--font-size-xl);
  }

  .info-cards {
    gap: var(--spacing-md);
  }

  .social-links {
    flex-direction: column;
    align-items: center;
  }

  .social-link {
    justify-content: center;
  }
}
</style>