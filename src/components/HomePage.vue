<script setup>
import { ref } from 'vue'

const gyms = [
  { name: 'CBD', address: 'City Center, Nairobi' },
  { name: 'Westlands', address: 'Westlands Rd, Nairobi'},
  { name: 'Madaraka', address: 'Madaraka Estate' },
  { name: 'Buruburu', address: 'Buruburu Phase 3' }
]

const bundles = [
  { name: 'Starter', price: 'KSh 2,500/mo', features: ['Unlimited Access', 'Group Classes'] },
  { name: 'Premium', price: 'KSh 4,000/mo', features: ['All Access', 'Personal Trainer', 'Sauna'] },
  { name: 'Elite', price: 'KSh 6,500/mo', features: ['VIP Lounge', 'Nutrition Plan', 'Recovery Zone'] }
]

const testimonials = [
  { name: 'Sarah K.', text: 'Best gym in Nairobi! Transformed my fitness journey.', rating: 5 },
  { name: 'John M.', text: 'Clean facilities and amazing trainers. Highly recommend!', rating: 5 },
  { name: 'Aisha N.', text: 'Love the CBD location and group classes!', rating: 4.8 }
]
</script>

<template>
  <v-container fluid class="pa-0">
   
    <v-sheet height="70vh" color="#0B4F6C" class="d-flex align-center justify-center text-white" gradient="to bottom, #0B4F6C, #1a5f7a">
      <v-container class="text-center pa-8">
       
        <div class="text-h2 font-weight-bold mb-4 mt-4">Welcome to MacFit Gym</div>
        <div class="text-h5 mb-8 opacity-90">Transform your body, elevate your life</div>
        <v-row justify="center" class="gap-4">
          <v-btn 
            to="/bundles" 
            size="x-large" 
            color="#CDE896" 
            variant="elevated"
            class="text-h6 font-weight-bold px-12 py-8 rounded-xl mr-4"
          >
            View Bundles
          </v-btn>
          <v-btn 
            to="/gym_locations" 
            size="x-large" 
            color="white" 
            variant="outlined"
            class="text-h6 font-weight-bold px-12 py-8 rounded-xl"
          >
            Find Gym
          </v-btn>
        </v-row>
      </v-container>
    </v-sheet>

   
    <v-container class="py-12">
      <v-row justify="center" class="text-center mb-12">
        <v-col cols="12" md="10">
          <div class="text-h4 font-weight-bold text-center mb-2">#1 Gym in Nairobi</div>
          <div class="text-subtitle-1 opacity-75">Join 5,000+ members getting results</div>
        </v-col>
      </v-row>

      <v-row justify="space-around">
        <v-col cols="12" sm="4" class="text-center">
          <div class="text-h3 font-weight-bold text-primary">#4</div>
          <div class="text-subtitle-1">Locations</div>
        </v-col>
        <v-col cols="12" sm="4" class="text-center">
          <div class="text-h3 font-weight-bold text-primary">24/7</div>
          <div class="text-subtitle-1">Access</div>
        </v-col>
        <v-col cols="12" sm="4" class="text-center">
          <div class="text-h3 font-weight-bold text-primary">50+</div>
          <div class="text-subtitle-1">Classes Weekly</div>
        </v-col>
      </v-row>
    </v-container>

  
    <v-container class="py-16" style="background: linear-gradient(135deg, #000000 100%)">
      <v-row justify="center">
        <v-col cols="12" md="10">
          <div class="text-center mb-12">
            <div class="text-h4 font-weight-bold mb-4">Our Gym Locations</div>
            <div class="text-subtitle-1 opacity-75 mb-8 max-w-800 mx-auto">
              State-of-the-art facilities across Nairobi CBD, Westlands, Madaraka & Buruburu
            </div>

          </div>
        </v-col>
      </v-row>

      <v-row>
        <v-col
          v-for="gym in gyms"
          :key="gym.name"
          cols="12" sm="6" md="3"
        >
          <v-card 
            class="pa-6 text-center h-100 hover-lift" 
            elevation="4"
            rounded="lg"
            hover
          >
            <v-avatar size="80" class="mb-4 mx-auto" color="#CDE896">
              <v-icon size="40" color="#0B4F6C">{{ gym.name === 'CBD' ? 'mdi-city' : 'mdi-map-marker' }}</v-icon>
            </v-avatar>
            <div class="text-h6 font-weight-bold mb-2">{{ gym.name }}</div>
            <div class="text-subtitle-2 opacity-75 mb-6">{{ gym.address }}</div>
            <v-btn 
              to="/gym_locations" 
              color="#EA6C36" 
              variant="outlined" 
              size="small"
              rounded="pill"
            >
              View Details
            </v-btn>
          </v-card>
        </v-col>
        </v-row>
        <v-row>
        <v-col cols="12" md-6>
          <v-btn
          to="/gym_locations" 
          color="#EA6C36" 
            position-absolute="center"
              variant="elevated" 
              size="large"
              class=" mt-6 text-capitalize rounded-l">
            View Locations
          </v-btn>
          
          
        </v-col>
      </v-row>
    </v-container>

   
    <v-container class="py-16">
      <div class="text-center mb-12">
        <div class="text-h4 font-weight-bold mb-4">Choose Your Bundle</div>
        <div class="text-subtitle-1 opacity-75 mb-8">Flexible plans for every fitness goal</div>
      </div>

      <v-row>
        <v-col
          v-for="bundle in bundles"
          :key="bundle.name"
          cols="12" md="4"
        >
          <v-card class="pa-8 text-center h-100" color="#f8f9fa" rounded="xl" elevation="8">
            <div class="text-h5 font-weight-bold mb-2">{{ bundle.name }}</div>
            <div class="text-h3 font-weight-bold text-primary mb-6">{{ bundle.price }}</div>
            <v-list density="compact" class="text-left pa-0">
              <v-list-item v-for="(feature, i) in bundle.features" :key="i" class="pa-1">
                <v-icon start color="#CDE896" size="20">mdi-check-circle</v-icon>
                <span>{{ feature }}</span>
              </v-list-item>
            </v-list>
            <v-btn 
              to="/bundles" 
              block 
              color="#EA6C36" 
              variant="elevated" 
              size="large"
              class="mt-6 text-capitalize rounded-xl"
            >
              Get Started
            </v-btn>
          </v-card>
        </v-col>
      </v-row>
    </v-container>

   
    <v-container class="py-16" style="background: #0B4F6C">
      <div class="text-center text-white mb-12">
        <div class="text-h4 font-weight-bold mb-4">What Our Members Say</div>
      </div>
      
      <v-row>
        <v-col
          v-for="testimonial in testimonials"
          :key="testimonial.name"
          cols="12" md="4"
        >
          <v-card class="pa-6 mx-auto" max-width="400" color="rgba(255,255,255,0.1)" rounded="lg">
            <div class="text-h6 font-italic mb-4">"{{ testimonial.text }}"</div>
            <div class="d-flex align-center">
              <v-avatar size="40" class="mr-4">
                <v-icon>mdi-account-circle</v-icon>
              </v-avatar>
              <div>
                <div class="font-weight-bold">{{ testimonial.name }}</div>
                <v-rating
                  :model-value="testimonial.rating"
                  color="#CDE896"
                  size="small"
                  readonly
                ></v-rating>
              </div>
            </div>
          </v-card>
        </v-col>
      </v-row>
    </v-container>

    <!-- CTA Section -->
    <v-sheet height="300" color="#EA6C36" class="d-flex align-center justify-center text-white">
      <v-container class="text-center">
        <div class="text-h3 font-weight-bold mb-4">Ready to Start?</div>
        <div class="text-h6 mb-8 opacity-90">Join MacFit today and transform your fitness</div>
        <v-row justify="center">
          <v-col cols="12" md="6">
            <v-btn 
              to="/signup" 
              block 
              size="x-large" 
              color="white" 
              variant="elevated"
              class="text-h6 font-weight-bold py-8 rounded-xl"
            >
              Sign Up Now
            </v-btn>
          </v-col>
        </v-row>
      </v-container>
    </v-sheet>
  </v-container>
</template>

<style scoped>
.hover-lift {
  transition: all 0.3s ease;
}
.hover-lift:hover {
  transform: translateY(-8px);
}
.max-w-800 {
  max-width: 800px;
}
</style>