<template>
  <div class="login">
    <h2>Login</h2>
    <form @submit.prevent="handleLogin">
      <div>
        <label for="username">Username:</label>
        <input type="text" v-model="username" required />
      </div>
      <div>
        <label for="password">Password:</label>
        <input type="password" v-model="password" required />
      </div>
      <button type="submit">Login</button>
      <!-- tampilkan pesan error hanya jika ada -->
      <p v-if="errorMessage" class="error">{{ errorMessage }}</p>
    </form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      username: '',
      password: '',
      errorMessage: ''
    };
  },
  methods: {
    handleLogin() {
      // cek jika user dan password adalah 'admin'
      if (this.username === 'admin' && this.password === 'admin') {
        this.$emit('loginSuccess'); // sukses login
      } else {
        this.errorMessage = 'Invalid user or pass'; // gagal login
      }
    }
  }
};
</script>

<style>
.error {
  color: red;
}
</style>
