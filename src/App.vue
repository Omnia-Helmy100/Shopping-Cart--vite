<template>
  <div>
    <NavbarComp :cartCount="cart.length" @toggle-cart="toggleCart" />

    <div class="container my-5">
      <ProductList @add-to-cart="addToCart" />
    </div>

    <CartPage v-if="showCart" :cart="cart" @remove-item="removeItem" />
  </div>
</template>

<script>
import NavbarComp from './components/NavbarComp.vue'
import ProductList from './components/ProductList.vue'
import CartPage from './components/CartPage.vue'

export default {
  components: { NavbarComp, ProductList, CartPage },
  data() {
    return {
      cart: [],
      showCart: false
    }
  },
  methods: {
    addToCart(product) {
      this.cart.push(product)
    },
    toggleCart() {
      this.showCart = !this.showCart
    },
    removeItem(index) {
      this.cart.splice(index, 1)
    }
  }
}
</script>
