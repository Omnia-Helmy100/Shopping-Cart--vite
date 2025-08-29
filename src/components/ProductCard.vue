<template>
  <div class="col-md-4">
    <div class="card h-100 shadow-sm">
      <img :src="product.img" class="card-img-top" alt="product image" />
      <div class="card-body text-center">
        <h5 class="card-title">{{ product.name }}</h5>
        <p class="card-text text-success fw-bold">${{ product.price }}</p>
        <button class="btn btn-primary" @click="$emit('add-to-cart', product)">
          Add to Cart
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "ProductCard",
  props: ["product"]
}
</script>
