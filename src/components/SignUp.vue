<script setup>
import { ref } from 'vue'


  const rules = {
    required: value => !!value || 'Required.',
    min: v => v.length >= 8 || 'Min 8 characters',
    emailMatch: () => (`The email and password you entered don't match`),
    passwordMatch: () => password === confirmPassword || 'Password must match'
  }

  
  const show1 = ref(false)
  const show2 = ref(true)
  const password = ref(null)
  
   //models 
  const firstName = ref(null)
  const lastName = ref(null)
  const email = ref(null)
  const phone = ref(null)
  const gender = ref(null)
  const dob = ref(null)
  const gymLocation = ref(null)

  function signUp(){

    //create user object 

    const userDetails={
      name: firstName.value + lastName.value,
      email: email.value,
      phone: phone.value,
      dob: dob.value,
      gender: gender.value,
      gymLocation: gymLocation.value,
      password: password.value,
    }

    //store this data
    try{
        localStorage.setItem("userDetails", JSON.stringify(userDetails))
    }catch (err){
      console.error('Sign up process failed',err)

    }

  }
</script>

<template>
  <v-container fluid class="pa-4 pa-md-8" style="max-width: 600px;">
    <v-row justify="center">
      <v-col cols="12" class="text-center">
        <div class="text-h4 font-weight-bold mt-4">Sign up for Macfit gym</div>
      </v-col>
    </v-row>

    <v-form>
     
      <v-row>
        <v-col cols="12" md="4" class="text-md-right text-subtitle-1 font-weight-medium mb-2 align-self-center">
          First name
        </v-col>
        <v-col cols="12" md="8">
          <v-text-field
            v-model="firstName"
            :rules="[rules.required]"
            variant="outlined"
            density="comfortable"
          ></v-text-field>
        </v-col>
      </v-row>

     
      <v-row>
        <v-col cols="12" md="4" class="text-md-right text-subtitle-1 font-weight-medium mb-2 align-self-center">
          Last name
        </v-col>
        <v-col cols="12" md="8">
          <v-text-field
            v-model="lastName"
            :rules="[rules.required]"
            variant="outlined"
            density="comfortable"
          ></v-text-field>
        </v-col>
      </v-row>

     
      <v-row>
        <v-col cols="12" md="4" class="text-md-right text-subtitle-1 font-weight-medium mb-2 align-self-center">
          Email
        </v-col>
        <v-col cols="12" md="8">
          <v-text-field
            v-model="email"
            :rules="[rules.required, rules.email]"
            type="email"
            variant="outlined"
            density="comfortable"
          ></v-text-field>
        </v-col>
      </v-row>

     
      <v-row>
        <v-col cols="12" md="4" class="text-md-right text-subtitle-1 font-weight-medium mb-2 align-self-center">
          Phone number
        </v-col>
        <v-col cols="12" md="8">
          <v-text-field
            v-model="phone"
            :rules="[rules.required, rules.phone]"
            type="tel"
            variant="outlined"
            density="comfortable"
          ></v-text-field>
        </v-col>
      </v-row>

     
      <v-row>
        <v-col cols="12" md="4" class="text-md-right text-subtitle-1 font-weight-medium mb-2 align-self-center">
          Gender
        </v-col>
        <v-col cols="12" md="8">
          <v-radio-group v-model="gender" inline :rules="[rules.required]">
            <v-radio label="Female" value="Female"></v-radio>
            <v-radio label="Male" value="Male"></v-radio>
          </v-radio-group>
        </v-col>
      </v-row>

      <v-row>
           <v-col cols="12" md="4" class="text-md-right text-subtitle-1 font-weight-medium mb-2 align-self-center">
          Date of Birth
        </v-col>
            <v-col md="6" >
               <v-date-input v-model="dob" variant="outlined" label="Date input"></v-date-input>
            </v-col>
        </v-row>

     
      <v-row>
        <v-col cols="12" md="4" class="text-md-right text-subtitle-1 font-weight-medium mb-2 align-self-center">
          Gym location
        </v-col>
        <v-col cols="12" md="8">
          <v-select
            v-model="gymLocation"
            :items="['CBD', 'Madaraka', 'Westlands', 'Buruburu']"
            :rules="[rules.required]"
            variant="outlined"
            density="comfortable"
          ></v-select>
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
            variant="outlined"
            density="comfortable"
            @click:append="showPassword = !showPassword"
          ></v-text-field>
        </v-col>
      </v-row>

     
      <v-row>
        <v-col cols="12" md="4" class="text-md-right text-subtitle-1 font-weight-medium mb-2 align-self-center">
          Confirm Password
        </v-col>
        <v-col cols="12" md="8">
          <v-text-field
            v-model="confirmPassword"
            :rules="[rules.required, rules.min8, rules.passwordMatch,]"
            :append-icon="showConfirm ? 'mdi-eye' : 'mdi-eye-off'"
            :type="showConfirm ? 'text' : 'password'"
            variant="outlined"
            density="comfortable"
            @click:append="showConfirm = !showConfirm"
          ></v-text-field>
        </v-col>
      </v-row>

      
      <v-row justify="center" class="mt-6">
        <v-col cols="12" sm="8" md="6">
          <v-btn
            block
            size="large"
            color="#CDE896"
            variant="elevated"
            class="text-h6 font-weight-bold py-6"
            type="submit"
            @click="signUp"
          >
            Sign Up
          </v-btn>
        </v-col>
      </v-row>

     
      <v-row justify="center" class="mt-4">
        <v-col cols="12" class="text-center">
          <div class="text-body-2 grey--text text--darken-2">
            Already have an account?
            <router-link to="/login" class="primary--text font-weight-medium text-decoration-none">
              Log in
            </router-link>
          </div>
        </v-col>
      </v-row>
    </v-form>
  </v-container>
</template>
