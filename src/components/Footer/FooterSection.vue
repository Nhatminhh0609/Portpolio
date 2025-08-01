<template>
  <footer class="bg-dark text-light py-4">
    <div class="container text-center">
      <p>&copy; 2025 {{ name }}. All rights reserved.</p>
    </div>
  </footer>
</template>
<script>
import "../Footer/index.css";
export default {
  data() {
    return {
      name: "Nguyễn Đình Nhật Minh",
    };
  },
};
</script>
