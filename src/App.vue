<script>
import Sidebar from './components/SidebarComponent.vue';

export default {
  name: "App",
  components: {
    Sidebar
  }
}
</script>

<template>
  <div id="app" class="flex">
    <Sidebar />

    <main class="flex-1">
      <router-view />
    </main>
  </div>
</template>