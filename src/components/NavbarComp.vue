<template>
  <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#">ShopEase</a>
      <button class="btn btn-outline-light position-relative" @click="$emit('toggle-cart')">
        🛒 Cart
        <span class="badge bg-danger position-absolute top-0 start-100 translate-middle">
          {{ cartCount }}
        </span>
      </button>
    </div>
  </nav>
</template>

<script>
export default {
  name: "NavbarComp",
  props: ["cartCount"]
}
</script>
