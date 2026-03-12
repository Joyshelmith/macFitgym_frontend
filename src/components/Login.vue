<script setup>
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const rules = {
  required: (value) => !!value || 'Required.',
  email: (value) => /.+@.+\..+/.test(value) || 'Valid email required.',
  min8: (v) => (v && v.length >= 8) || 'Min 8 characters'
}

const username = ref('')
const password = ref('')
const showPassword = ref(false)
const errorMessage = ref('')

const isFormValid = computed(() => !errorMessage.value && username.value && password.value)

function login() {
  const userDetails = JSON.parse(localStorage.getItem('userDetails') || '{}')
  
  if (username.value === userDetails.email && password.value === userDetails.password) {
    localStorage.setItem('isLoggedIn', 'true')
    router.push('/homepage')
  } else {
    errorMessage.value = 'Invalid credentials. Try again.'
    setTimeout(() => { errorMessage.value = '' }, 5000)
  }
}
</script>

<template>
  <v-container fluid class="d-flex align-center justify-center min-h-screen pa-4 pa-md-8" style="max-width: 500px;">
    <v-row justify="center">
      <v-col cols="12" md="10" lg="8">
       
        <div class="text-center mb-8">
          <v-icon size="80" color="#3A4B68" icon="mdi-weight-lifter"></v-icon>
          <div class="text-h4 font-weight-bold mt-4">Welcome to MacFit gym</div>
        </div>

       
        <v-form @submit.prevent="login">
         
          <v-row>
            <v-col cols="12" md="4" class="text-md-right text-subtitle-1 font-weight-medium mb-2 align-self-center">
              Email
            </v-col>
            <v-col cols="12" md="8">
              <v-text-field
                v-model="username"
                :rules="[rules.required, rules.email]"
                label="Enter your email"
                variant="outlined"
                density="comfortable"
                autocomplete="email"
              ></v-text-field>
            </v-col>
          </v-row>

         
          <v-row>
            <v-col cols="12" md="4" class="text-md-right text-subtitle-1 font-weight-medium mb-2 align-self-center">
              Password
            </v-col>
            <v-col cols="12" md="8">
              <v-text-field
                v-model="password"
                :rules="[rules.required, rules.min8]"
                :append-icon="showPassword ? 'mdi-eye' : 'mdi-eye-off'"
                :type="showPassword ? 'text' : 'password'"
                label="Enter your password"
                variant="outlined"
                density="comfortable"
                autocomplete="current-password"
                @click:append="showPassword = !showPassword"
              ></v-text-field>
            </v-col>
          </v-row>

         
          <v-row v-if="errorMessage" justify="center">
            <v-col cols="12">
              <v-alert type="error" density="comfortable" class="mb-4">
                {{ errorMessage }}
              </v-alert>
            </v-col>
          </v-row>

          
          <v-row justify="center" class="mt-6">
            <v-col cols="12" md="8">
              <v-btn
                block
                size="large"
                color="#EA6C36"
                :disabled="!isFormValid"
                variant="elevated"
                class="text-h6 font-weight-bold py-6"
                type="submit"
              >
                Log In
              </v-btn>
            </v-col>
          </v-row>
        </v-form>

        
        <v-row justify="center" class="mt-6">
          <v-col cols="12" class="text-center">
            <div class="text-body-2 grey--text text--darken-2">
              Don't have an account?
              <router-link to="/signup" class="#CDE896--text font-weight-medium text-decoration-none">
                Sign up
              </router-link>
            </div>
          </v-col>
        </v-row>
      </v-col>
    </v-row>
  </v-container>
</template>

  