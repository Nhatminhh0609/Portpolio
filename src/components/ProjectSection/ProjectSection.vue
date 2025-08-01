<template>
  <section id="projects" class="py-5">
    <div class="container">
      <div class="row">
        <div class="col-lg-12 text-center mb-5">
          <h2 class="section-title">Featured Projects</h2>
        </div>
      </div>
      <div class="row">
        <div
          class="col-lg-4 col-md-6 mb-4"
          v-for="project in projects"
          :key="project.id"
        >
          <div class="card h-100 border-0 shadow-sm project-card">
            <img
              :src="project.image"
              class="card-img-top"
              :alt="project.title"
            />
            <div class="card-body d-flex flex-column">
              <h5 class="card-title">{{ project.title }}</h5>
              <p class="card-text flex-grow-1">{{ project.description }}</p>
              <div class="technologies mb-3">
                <span
                  v-for="tech in project.technologies"
                  :key="tech"
                  class="badge bg-outline-primary me-1"
                  >{{ tech }}</span
                >
              </div>
              <div class="project-links">
                <a
                  :href="project.demo"
                  class="btn btn-primary btn-sm me-2"
                  target="_blank"
                >
                  <i class="bi bi-eye me-1"></i>Demo
                </a>
                <a
                  :href="project.github"
                  class="btn btn-outline-secondary btn-sm"
                  target="_blank"
                >
                  <i class="bi bi-github me-1"></i>GitHub
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
<script>
import "../ProjectSection/index.css";
export default {
  data() {
    return {
      projects: [
        {
          id: 1,
          title: "Nền tảng thương mại điện tử B2B",
          description:
            "Platform quản lý bán hàng đa kênh với 50k+ sản phẩm, tích hợp Shopee, TikTok, Facebook.",
          image:
            "https://via.placeholder.com/400x250/28a745/ffffff?text=E-commerce+Platform",
          technologies: ["Vue.js", "Laravel", "MySQL", "Redis"],
          demo: "#",
          github: "#",
        },
        {
          id: 2,
          title: "Hệ thống quản lý bán hàng",
          description:
            "CRM system giúp doanh nghiệp quản lý khách hàng và đơn hàng hiệu quả.",
          image:
            "https://via.placeholder.com/400x250/17a2b8/ffffff?text=CRM+System",
          technologies: ["React", "Node.js", "PostgreSQL"],
          demo: "#",
          github: "#",
        },
        {
          id: 3,
          title: "Chatbot thông minh",
          description:
            "AI chatbot sử dụng OpenAI GPT-4 để hỗ trợ khách hàng 24/7.",
          image:
            "https://via.placeholder.com/400x250/6f42c1/ffffff?text=AI+Chatbot",
          technologies: ["Python", "FastAPI", "OpenAI", "Docker"],
          demo: "#",
          github: "#",
        },
      ],
    };
  },
};
</script>
