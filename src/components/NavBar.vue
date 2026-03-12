<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const drawer = ref(false)
const menu = ref(false)
const isLoggedIn = ref(false)
const isAdmin = ref(true)

const navItems = [
  { title: 'Home', path: '/homepage', icon: 'mdi-home' },
  { title: 'Bundles', path: '/bundles', icon: 'mdi-package-variant' },
  { title: 'Gym Locations', path: '/gym_locations', icon: 'mdi-map-marker-multiple' }
]

const checkLoginStatus = () => {
  isLoggedIn.value = localStorage.getItem('isLoggedIn') === 'true'
}

onMounted(() => {
  checkLoginStatus()
})

const logout = () => {
  localStorage.removeItem('isLoggedIn')
  localStorage.removeItem('userDetails')
  isLoggedIn.value = false
  menu.value = false
  router.push('/login')
}
</script>

<template>
  <v-app-bar color="#0B4F6C" elevation="4" height="70">
 
    <v-app-bar-nav-icon 
      @click="drawer = !drawer" 
      class="d-md-none white--text me-2"
    ></v-app-bar-nav-icon>

    
   <v-app-bar-title class="white--text d-flex align-center">
  <img src="/gym.png" alt="MacFit Gym" height="40" class="me-2 rounded" />
  <span class="text-h6 font-weight-bold">MacFit Gym</span>
</v-app-bar-title>
   
    <v-toolbar-items class="d-none d-md-flex mx-4">
      <v-btn
        v-for="item in navItems"
        :key="item.title"
        :to="item.path"
        variant="text"
        color="white"
        size="large"
        class="mx-1 text-capitalize"
        rounded="lg"
      >
        <v-icon start size="20">{{ item.icon }}</v-icon>
        {{ item.title }}
      </v-btn>
    </v-toolbar-items>

   
   

    
    <v-btn
      v-if="isAdmin && isLoggedIn"
      to="/admin"
      color="white"
      variant="tonal"
      size="large"
      class="mr-3 text-capitalize"
      rounded="lg"
    >
      <v-icon start>mdi-shield-account</v-icon>
      Admin
    </v-btn>

    <!-- User Menu (Logged In) -->
    <v-menu
      v-if="isLoggedIn"
      v-model="menu"
      :close-on-content-click="false"
      location="bottom"
    >
      <template #activator="{ props }">
        <v-btn
          v-bind="props"
          icon="mdi-account-circle"
          color="white"
          size="large"
          class="mr-2"
          rounded
        ></v-btn>
      </template>
      <v-card min-width="200" rounded="lg">
        <v-list density="compact">
          <v-list-item 
            to="/profile" 
            title="Profile" 
            prepend-avatar="mdi-account"
          ></v-list-item>
          <v-divider></v-divider>
          <v-list-item 
            @click="logout" 
            title="Logout" 
            prepend-avatar="mdi-logout"
            color="error"
          ></v-list-item>
        </v-list>
      </v-card>
    </v-menu>

    <v-btn
      v-else
      to="/login"
      color="white"
      variant="outlined"
      size="large"
      prepend-icon="mdi-login"
      class="text-capitalize rounded-lg"
    >
      Login
    </v-btn>
  </v-app-bar>

  
  <v-navigation-drawer
    v-model="drawer"
    location="left"
    temporary
    color="#0B4F6C">


    <v-list density="compact" nav></v-list>
      <v-list-item 
        prepend-avatar="mdi-weight-lifter"
        title="MacFit Gym"
        class="font-weight-bold white--text mb-4">
      ></v-list-item>
      
      <v-list-item
        v-for="item in navItems"
        :key="item.title"
        :to="item.path"
        :title="item.title"
        :prepend-avatar="item.icon"
        color="white"
        rounded="lg"
        class="mb-2 mx-2"
      ></v-list-item>

      <v-divider class="my-4" color="white"></v-divider>

      <v-list-item
        v-if="isAdmin && isLoggedIn"
        to="/admin"
        title="Admin Panel"
        prepend-avatar="mdi-shield-account"
        color="white"
        rounded="lg"
        class="mx-2 mb-2"
      ></v-list-item>

      <v-list-item
        v-if="isLoggedIn"
        @click="logout"
        title="Logout"
        prepend-avatar="mdi-logout"
        color="error"
        rounded="lg"
        class="mx-2"
      ></v-list-item>

      <v-list-item
        v-else
        to="/login"
        title="Login"
        prepend-avatar="mdi-login"
        color="white"
        rounded="lg"
        class="mx-2"
      ></v-list-item>
    </v-navigation-drawer>
  </template>
