<template>
  <div class="container mt-5">
    <h3>Your Shopping Cart</h3>
    <ul class="list-group">
      <li 
        v-for="(item, index) in cart" 
        :key="index" 
        class="list-group-item d-flex justify-content-between align-items-center"
      >
        {{ item.name }} - ${{ item.price }}
        <button class="btn btn-sm btn-danger" @click="$emit('remove-item', index)">❌</button>
      </li>
    </ul>
    <div v-if="cart.length === 0" class="mt-3 text-muted">Your cart is empty.</div>
  </div>
</template>

<script>
export default {
  name: "CartPage",
  props: ["cart"]
}
</script>
