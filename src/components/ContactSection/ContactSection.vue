<template>
  <section id="contact" class="py-5">
    <div class="container">
      <div class="row">
        <div class="col-lg-12 text-center mb-5">
          <h2 class="section-title">Let's work together</h2>
          <p class="lead">Sẵn sàng học hỏi và phát triển</p>
        </div>
      </div>
      <div class="row">
        <div class="col-lg-8 mx-auto">
          <div class="row">
            <div class="col-md-6 mb-4">
              <div class="contact-info text-center">
                <i class="bi bi-envelope-fill contact-icon"></i>
                <h5>Email</h5>
                <p>{{ contact.email }}</p>
              </div>
            </div>
            <div class="col-md-6 mb-4">
              <div class="contact-info text-center">
                <i class="bi bi-phone-fill contact-icon"></i>
                <h5>Phone</h5>
                <p>{{ contact.phone }}</p>
              </div>
            </div>
          </div>
          <div class="text-center">
            <div class="social-links">
              <a
                v-for="social in socialLinks"
                :key="social.name"
                :href="social.url"
                class="btn btn-outline-primary btn-lg me-2 mb-2"
                target="_blank"
              >
                <i :class="social.icon"></i> {{ social.name }}
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
<script>
export default {
  data() {
    return {
      contact: {
        email: "minhdz06092003@gmail.com",
        phone: "+84 942 845 275",
      },

      socialLinks: [
        {
          name: "GitHub",
          url: "https://github.com/yourusername",
          icon: "bi bi-github",
        },
        {
          name: "LinkedIn",
          url: "https://linkedin.com/in/yourusername",
          icon: "bi bi-linkedin",
        },
      ],
    };
  },
};
</script>
