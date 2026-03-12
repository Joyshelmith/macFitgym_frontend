<script setup>
</script>

<template>
    <v-container width="50%" background-color="#CFD0D6" class="mt-12"> 
        <v-row>
            <v-card>
                <v-img src="landscape1.jpg" class="h-50" cover></v-img>
                <v-card-title>{{ userDetails.name }}</v-card-title>
                <v-card-text> {{ userDetails.email }}</v-card-text>
                 <v-card-text> {{ userDetails.phoneNumber }}</v-card-text>
                  <v-card-text> {{ userDetails.gymLocation }}</v-card-text>
                   <div v-if="userDetails.subscription">
                   <v-card-text> Your current subscription is:{{ userDetails.subscription.name }} at {{ userDetails.subscription.price }}</v-card-text>
            </div>
            <div v-else>
                <v-btn color="primary" variant="outlined" to="/bundles">Select a bundle</v-btn>
            </div>
            </v-card>
            </v-row>
    </v-container>
    
</template>