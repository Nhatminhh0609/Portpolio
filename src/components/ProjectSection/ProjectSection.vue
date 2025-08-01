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
          class="col-lg-6 col-md-6 mb-4"
          v-for="project in projects"
          :key="project.id"
        >
          <div class="card h-100 border-0 shadow-sm project-card">
            <!-- <img
              :src="project.image"
              class="card-img-top"
              :alt="project.title"
            /> -->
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
                <!-- <a
                  :href="project.demo"
                  class="btn btn-primary btn-sm me-2"
                  target="_blank"
                >
                  <i class="bi bi-eye me-1"></i>Demo
                </a> -->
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
          title: "Web Site Quản lý dịch vụ ăn uống",
          description:
            "Website Quản lý dịch vụ ăn uống là hệ thống hỗ trợ các nhà hàng, quán ăn, hoặc đơn vị cung cấp suất ăn trong việc quản lý thực đơn, đơn hàng, khách hàng và nhân viên. Nền tảng giúp tự động hóa quy trình đặt món, thanh toán và theo dõi doanh thu, đồng thời tối ưu hiệu suất phục vụ và trải nghiệm khách hàng. Hệ thống được xây dựng theo mô hình MVC, sử dụng Laravel cho backend và Vue.js cho frontend, mang lại giao diện thân thiện và hiệu năng ổn định.",
          image:
            "https://via.placeholder.com/400x250/28a745/ffffff?text=E-commerce+Platform",
          technologies: ["Vue.js", "Laravel", "MySQL", "Boostrap"],

          github: "https://github.com/Nhatminhh0609",
        },
        {
          id: 2,
          title: "Shoppe Clone",
          description:
            "Shopee Clone là website thương mại điện tử mô phỏng theo nền tảng Shopee, cung cấp các tính năng mua sắm trực tuyến hiện đại như đăng ký người dùng, đăng sản phẩm, tìm kiếm, lọc sản phẩm, giỏ hàng, đặt hàng và thanh toán. ",
          image:
            "https://via.placeholder.com/400x250/17a2b8/ffffff?text=CRM+System",
          technologies: ["React", "RestAPI", "Typescript", "TailwindCSS"],
          demo: "#",
          github: "#",
        },
      ],
    };
  },
};
</script>
