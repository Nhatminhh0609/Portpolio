<template>
  <section id="experience" class="py-5 bg-light">
    <div class="container">
      <div class="row">
        <div class="col-lg-12 text-center mb-5">
          <h2 class="section-title">Professional Journey</h2>
        </div>
      </div>
      <div class="row">
        <div class="col-lg-8 mx-auto">
          <div class="timeline">
            <div v-for="job in experience" :key="job.id" class="timeline-item">
              <div class="timeline-marker"></div>
              <div class="timeline-content">
                <div class="card border-0 shadow-sm">
                  <div class="card-body">
                    <h5 class="card-title text-primary">{{ job.company }}</h5>
                    <p class="text-muted mb-2">
                      {{ job.position }} • {{ job.period }}
                    </p>
                    <p class="card-text">{{ job.description }}</p>
                    <div class="technologies">
                      <span
                        v-for="tech in job.technologies"
                        :key="tech"
                        class="badge me-1"
                        >{{ tech }}</span
                      >
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
<script>
import "../ExperienceSection/index.css";
export default {
  data() {
    return {
      experience: [
        {
          id: 1,
          company: "Tech Company",
          position: "Senior Web Developer",
          period: "2022 - Hiện tại",
          description:
            "Phát triển và maintain các ứng dụng web quy mô lớn, tối ưu hiệu suất và trải nghiệm người dùng.",
          technologies: ["Vue.js", "Laravel", "AWS", "MySQL"],
        },
        {
          id: 2,
          company: "Startup ABC",
          position: "Full-stack Developer",
          period: "2020 - 2022",
          description:
            "Xây dựng hệ thống thương mại điện tử từ đầu, từ thiết kế database đến triển khai production.",
          technologies: ["React", "Node.js", "MongoDB", "Docker"],
        },
        {
          id: 3,
          company: "Digital Agency",
          position: "Web Developer",
          period: "2019 - 2020",
          description:
            "Phát triển website cho các khách hàng doanh nghiệp, tối ưu SEO và performance.",
          technologies: ["PHP", "WordPress", "JavaScript", "MySQL"],
        },
      ],
    };
  },
};
</script>
