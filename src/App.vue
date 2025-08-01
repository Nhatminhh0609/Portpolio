<template>
  <div id="app">
    <!-- Navigation -->
    <Navigation />

    <!-- Hero Section -->
    <HeroSection />

    <!-- Skills Section -->
    <SkillSection />

    <!-- Experience Section -->
    <ExperienceSection />

    <!-- Projects Section -->
    <ProjectSection />

    <!-- Contact Section -->
    <ContactSection />

    <!-- Footer -->
    <FooterSection />
  </div>
</template>

<script>
import ContactSection from "./components/ContactSection/ContactSection.vue";
import ExperienceSection from "./components/ExperienceSection/ExperienceSection.vue";
import FooterSection from "./components/Footer/FooterSection.vue";

import HeroSection from "./components/HeroSection/HeroSection.vue";
import Navigation from "./components/Navigation/Navigation.vue";
import ProjectSection from "./components/ProjectSection/ProjectSection.vue";
import SkillSection from "./components/SkillSection/SkillSection.vue";

export default {
  name: "App",
  components: {
    Navigation,
    HeroSection,
    SkillSection,
    ExperienceSection,
    ProjectSection,
    ContactSection,
    FooterSection,
  },
  data() {
    return {
      name: "Nguyễn Đình Nhật Minh",
    };
  },
};
</script>
