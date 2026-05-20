<template>
  <div class="min-h-screen">
    <header class="border-b border-default px-4 py-3">
      <div class="container mx-auto flex items-center justify-between">
        <NuxtLink to="/" class="text-lg font-bold">
          Fitness Tracker
        </NuxtLink>
      </div>
    </header>
    <main class="container mx-auto p-4">
      <slot />
    </main>
  </div>
</template>
