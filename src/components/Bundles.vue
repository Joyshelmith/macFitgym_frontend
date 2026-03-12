<script setup>
import {ref} from 'vue'
import {useRouter} from "vue-router"

const router = useRouter();

const showBundleDialog = ref(false)
const isLoggedIn = localStorage.getItem("isLoggedIn")
const selectedBundle = ref(null)
const selectedPrice = ref(null)

function showBundle(name, price){
  if(isLoggedIn){
    selectedBundle.value = name
    selectedPrice.value = price
    showBundleDialog.value = true //open pop up
  }else{
    router.push('/login')
  }
}
function subscribe(){
   const userDetails = JSON.parse(localStorage.getItem('userDetails') || '{}')
   userDetails.subscription = {
    name: selectedBundle.value,
    price: selectedPrice.value
   }
   localStorage.setItem('userDetails', JSON.stringify(userDetails))
   showBundleDialog.value = false 
  }

</script>

<template>
    <v-container style="background-color:#CFD0D6" max-width="100%" class="mt-12">
        <v-row>
            <div class="text-title-large font-weight-light text-medium-emphasis mb-8 ">Bundles and Pricing</div>
        </v-row>
        <v-row>
            <v-col md="3">
                <v-card class="d-flex flex-column align-center justify-center text-center" @click="showBundle" >
                    <v-icon color="#3A4B68" icon="mdi-view-day" size="large" class="mb-4" ></v-icon>
                    <v-card-title color="#3A4B68">Daily Pass</v-card-title>
                    <v-card-text>500 KShs.</v-card-text>
                </v-card>
            </v-col>
            <v-col md="3">
                <v-card class="d-flex flex-column align-center justify-center text-center"
>
                    <v-icon color="#3A4B68" icon="mdi-numeric-1-circle" size="large" class="mb-4"></v-icon>
                    <v-card-title color="#3A4B68">One Month</v-card-title>
                    <v-card-text>15,000 KShs.</v-card-text>
                </v-card>
            </v-col>
            <v-col md="3">
                <v-card class="d-flex flex-column align-center justify-center text-center" @click="showBundle">
                    <v-icon color="#3A4B68" icon="mdi-numeric-2-circle" size="large" class="mb-4"></v-icon>
                    <v-card-title color="#3A4B68">Two Months</v-card-title>
                    <v-card-text>28,000 KShs.</v-card-text>
                </v-card>
            </v-col>
            <v-col md="3">
                <v-card class="d-flex flex-column align-center justify-center text-center">
                    <v-icon color="#3A4B68" icon="mdi-numeric-3-circle" size="large" class="mb-4"></v-icon>
                    <v-card-title color="#3A4B68">Three Months</v-card-title>
                    <v-card-text>40,000 KShs.</v-card-text>
                </v-card>
            </v-col>
        </v-row>

        <v-row>
            <v-col md="12">
                <v-card class="d-flex flex-column align-center justify-center text-center">
                    <v-icon color="#3A4B68" icon="mdi-clock-time-ten-outline" size="large" class="mb-4"></v-icon>
                    <v-card-title color="#3A4B68">12 Months</v-card-title>
                    <v-card-text>120,000 KShs.</v-card-text>
                </v-card>
            </v-col>
        </v-row>
    </v-container>

    <!--What's included -->
    
  <v-container cols="12" sm="6" md="4">
  >
    <v-row justify="center" class="mb-12">
      <v-col cols="12" md="8" class="text-center">
        <h1 class="text-h4 font-weight-bold mb-4">Our Membership Bundles</h1>
        <p class="text-body-1">Choose the perfect plan for your fitness journey</p>
      </v-col>
    </v-row>

    <!-- What's Included -->
    <v-row>
      <v-col cols="12" sm="6" md="4">
        <v-card
          elevation="4"
          class="mx-auto pa-6 rounded-lg"
          max-width="400"
        >
          <v-icon
            color="#3A4B68"
            icon="mdi-clock-time-ten-outline"
            size="large"
            class="mt-8 mb-4"
          ></v-icon>

          <v-card-title class="text-h5 font-weight-bold" style="color: #3A4B68;">
            Basic Bundle
          </v-card-title>

          <v-card-subtitle>Perfect for starters</v-card-subtitle>

          <v-card-text>
            <ul>
              <li>Unlimited gym access</li>
              <li>Group classes (limited)</li>
              <li>1 trainer session/month</li>
              <li>Locker & towel service</li>
            </ul>
          </v-card-text>

          <v-card-actions>
            <v-btn color="#3A4B68" block variant="flat">Choose Plan</v-btn>
          </v-card-actions>
        </v-card>
      </v-col>

      <v-col cols="12" sm="6" md="4">
        <v-card
          elevation="8"
          class="mx-auto pa-6 rounded-lg"
          max-width="400"
          color="grey-lighten-4"
        >
          <v-icon
            color="#3A4B68"
            icon="mdi-dumbbell"
            size="large"
            class="mt-8 mb-4"
          ></v-icon>

          <v-card-title class="text-h5 font-weight-bold" style="color: #3A4B68;">
            Standard Bundle
          </v-card-title>

          <v-card-subtitle>Most popular choice</v-card-subtitle>

          <v-card-text>
            <ul>
              <li>Unlimited gym + classes</li>
              <li>Personal trainer (4 sessions/mo)</li>
              <li>Nutrition guidance</li>
              <li>Priority booking</li>
              <li>Guest passes (2/mo)</li>
            </ul>
          </v-card-text>

          <v-card-actions>
            <v-btn color="#3A4B68" block variant="tonal">Choose Plan</v-btn>
          </v-card-actions>
        </v-card>
      </v-col>

     
      <v-col cols="12" sm="6" md="4">
        <v-card
          elevation="4"
          class="mx-auto pa-6 rounded-lg"
          max-width="400"
        >
          <v-icon
            color="#3A4B68"
            icon="mdi-crown-outline"
            size="large"
            class="mt-8 mb-4"
          ></v-icon>

          <v-card-title class="text-h5 font-weight-bold" style="color: #3A4B68;">
            Premium Bundle
          </v-card-title>

          <v-card-subtitle>All-access elite</v-card-subtitle>

          <v-card-text>
            <ul>
              <li>Everything in Standard</li>
              <li>Unlimited trainer sessions</li>
              <li>Custom meal & workout plans</li>
              <li>Sauna, steam & recovery zone</li>
              <li>Free merchandise quarterly</li>
            </ul>
          </v-card-text>

          <v-card-actions>
            <v-btn color="#3A4B68" block variant="flat">Choose Plan</v-btn>
          </v-card-actions>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
  <v-list-item>
  <template #prepend>
    <v-icon>mdi-fitness-center</v-icon>
  </template>
  <v-list-item-title>Workouts</v-list-item-title>
  <template #append>
    <v-btn icon="mdi-chevron-right"></v-btn>
  </template>
</v-list-item>
 <v-dialog v-model="showBundleDialog" max-width="600" >

      <v-card prepend-icon="mdi-account" title="Subscribe to Bundle" >
        <v-card-text>
          You are about to subscribe to {{ selectedBundle }} at {{ selectedPrice }}. Click on the button below to complete payment
        </v-card-text>

        <v-divider></v-divider>

        <v-card-actions>
         <v-spacer></v-spacer>
          <v-btn text="Close" variant="plain" @click="showBundleDialog = false" ></v-btn>
          <v-btn color="primary" variant="tonal" @click="subscribe()" >Subscribe</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

</template>