<template>
  <section id="home" class="hero-section position-relative">
    <div class="hero-bg-animated"></div>
    <div class="container">
      <div
        class="row align-items-center justify-content-center flex-column-reverse flex-lg-row"
      >
        <div class="col-lg-6 text-center text-lg-start mb-5 mb-lg-0">
          <div class="hero-content">
            <h1 class="display-4 fw-bold mb-3 hero-title-animated">
              <span class="wave">👋</span> Xin chào! Tôi là
              <span class="text-gradient">{{ name }}</span>
            </h1>
            <div class="hero-social mb-3">
              <a
                v-for="social in socialLinks"
                :key="social.name"
                :href="social.url"
                class="btn btn-social mx-1"
                target="_blank"
              >
                <i :class="social.icon"></i>
              </a>
            </div>
            <p class="lead mb-4 hero-title-shadow">{{ title }}</p>
            <p class="mb-4">{{ description }}</p>
            <div class="hero-buttons">
              <a href="#contact" class="btn btn-primary btn-lg me-3">
                <i class="bi bi-envelope me-2"></i>Liên hệ
              </a>
              <a href="#projects" class="btn btn-primary btn-lg">
                <i class="bi bi-folder me-2"></i>Xem dự án
              </a>
            </div>
          </div>
        </div>
        <div class="col-lg-6 text-center mb-4 mb-lg-0">
          <div class="mx-auto">
            <img
              src="/src/assets/anhthe.jpg"
              alt="Profile"
              class="img-fluid rounded-circle shadow-lg hero-avatar"
            />
          </div>
        </div>
      </div>
    </div>
  </section>
  <section id="about" class="py-5 bg-light">
    <div class="container">
      <div class="row">
        <div class="col-lg-12 text-center mb-5">
          <h2 class="section-title">Về tôi</h2>
          <p class="lead">{{ aboutDescription }}</p>
        </div>
      </div>
    </div>
  </section>
</template>
<script>
import "../HeroSection/index.css";
export default {
  data() {
    return {
      name: "Nguyễn Đình Nhật Minh",
      title: "Là sinh viên ngành Công Nghệ Phần Mềm tại Đại học Duy Tân",
      description:
        "Tôi yêu thích lập trình web, và luôn nỗ lực học hỏi để hoàn thiện kỹ năng mỗi ngày. Mục tiêu của tôi là trở thành một lập trình viên có tư duy tốt và tạo ra những sản phẩm có giá trị cho người dùng",

      aboutDescription:
        "Tôi luôn tìm kiếm cơ hội để học hỏi công nghệ mới và áp dụng vào thực tế, nhằm tạo ra các sản phẩm có giá trị và đáp ứng nhu cầu thực tiễn.",
    };
  },
};
</script>
