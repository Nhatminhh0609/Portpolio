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
          company: "Duy Tân University ",
          position: "Software Engineering",
          period: "2021 - Hiện tại",
          description:
            "Là sinh viên đang học tập và trao dồi kiến thức về lập trình Web",
        },
      ],
    };
  },
};
</script>
