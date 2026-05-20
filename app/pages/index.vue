<script setup lang="ts">
useHead({ title: 'Fitness Tracker' })
</script>

<template>
  <div class="space-y-6 py-8">
    <div class="space-y-2">
      <h1 class="text-3xl font-bold">Fitness Tracker</h1>
      <p class="text-muted">
        MVP в разработке. Это заглушка главной страницы — отсюда будет вход в личный кабинет.
      </p>
    </div>
    <div class="flex gap-3">
      <UButton to="/login" color="primary">
        Войти
      </UButton>
      <UButton to="/register" variant="outline">
        Регистрация
      </UButton>
    </div>
  </div>
</template>
