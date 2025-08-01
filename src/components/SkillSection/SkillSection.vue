<template>
  <section id="skills" class="py-5">
    <div class="container">
      <div class="row">
        <div class="col-lg-12 text-center mb-5">
          <h2 class="section-title">Skills & Technologies</h2>
        </div>
      </div>
      <div class="row">
        <div
          class="col-lg-4 col-md-6 mb-4"
          v-for="category in skills"
          :key="category.name"
        >
          <div class="skill-category h-100">
            <div class="card h-100 border-0 shadow-sm">
              <div class="card-body text-center">
                <i :class="category.icon" class="skill-icon mb-3"></i>
                <h5 class="card-title">{{ category.name }}</h5>
                <div class="skill-tags">
                  <span
                    v-for="skill in category.technologies"
                    :key="skill"
                    class="badge bg-primary me-1 mb-1"
                    >{{ skill }}</span
                  >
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
import "../SkillSection/index.css";
export default {
  data() {
    return {
      skills: [
        {
          name: "Frontend",
          icon: "bi bi-code-slash text-primary",
          technologies: [
            "Vue.js",
            "React",
            "JavaScript",

            "HTML5",
            "CSS3",
            "Bootstrap",
          ],
        },
        {
          name: "Backend",
          icon: "bi bi-server text-success",
          technologies: ["PHP", "Laravel", "MySQL"],
        },

        {
          name: "Tools",
          icon: "bi bi-tools text-warning",
          technologies: ["VS Code", "Figma", "Postman"],
        },
      ],
    };
  },
};
</script>
