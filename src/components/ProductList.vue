<template>
  <div class="row g-4">
    <ProductCard
      v-for="(product, index) in products"
      :key="index"
      :product="product"
      @add-to-cart="$emit('add-to-cart', product)"
    />
  </div>
</template>

<script>
import ProductCard from './ProductCard.vue'

export default {
  components: { ProductCard },
  data() {
    return {
      products: [
        { name: "4K Monitor", price: 450, img: "https://images.pexels.com/photos/572056/pexels-photo-572056.jpeg?auto=compress&cs=tinysrgb&w=800" },
        { name: "Laptop Pro", price: 1200, img: "https://images.unsplash.com/photo-1517336714731-489689fd1ca8?w=600" },
        { name: "Smart Watch", price: 199, img: "https://images.pexels.com/photos/437037/pexels-photo-437037.jpeg?auto=compress&cs=tinysrgb&w=800" },
        { name: "Noise-Cancel Headphones", price: 299, img: "https://images.unsplash.com/photo-1583394838336-acd977736f90?w=600" },
        { name: "Mechanical Keyboard", price: 150, img: "https://images.pexels.com/photos/2115257/pexels-photo-2115257.jpeg?auto=compress&cs=tinysrgb&w=800" },
        { name: "Gaming Mouse", price: 80, img: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRGIj8BKT78Y9Htwjhkz2v8uNKzwPGHgJXNzg&s" }
      ]
    }
  }
}
</script>
