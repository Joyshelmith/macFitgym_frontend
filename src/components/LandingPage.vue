<script setup>

</script>

<template>
    <v-container max width ="100%">
        <v-row>
            <v-carousel>
                <v-carousel-item src="landscape1.jpg"></v-carousel-item>
                <v-carousel-item src=""></v-carousel-item>
                <v-carousel-item src=""></v-carousel-item>
            </v-carousel>
        </v-row>
    </v-container>

    <!-- About Us -->
     <v-container style="background-color:#CFD0D6" max-width="100%">
        <v-row >
             <v-col md="8" class="text-center">
                <div class="text-display-medium mb-12">Welcome to MacFit Gym, a world class gym in Nairobi</div>
                <div class="text-title-large font-weight-light text-medium-emphasis mb-8 ">At MacFit, fitness is more than just a workout, it's a lifestyle. Our gym is designed to help individuals of all fitness levels achieve their health and wellness goals in a supportive and motivating environment. Whether you are starting your fitness journey or pushing toward new performance milestones, MacFit provides the space, equipment, and energy you need to succeed.</div>
                <div class="text-title-large font-weight-light text-medium-emphasis mb-8">Our facility is equipped with modern strength and cardio equipment, functional training areas, and expert guidance to help you train effectively and safely. From weight training and high-intensity workouts to endurance and flexibility training, MacFit offers a dynamic environment where every member can find the right routine for their goals.</div>
                <div class="text-title-large font-weight-light text-medium-emphasis mb-8">At MacFit, community is at the heart of everything we do. Our trainers and members create an encouraging atmosphere where motivation and progress go hand in hand. Join MacFit and become part of a fitness community that inspires you to stay active, build strength, and live healthier every day.</div>
                <v-btn color="#3A4B68">LEARN MORE</v-btn>
            </v-col>
            <v-col md="6">
                <v-img src=""></v-img>
            </v-col>
        </v-row>
     </v-container>
     <v-container>
        <v-row>
            <v-col md="4">
                <v-card>
                    <v-img src="" cover></v-img>
                    <v-card-title>Some Title</v-card-title>
                    <v-card-text>Some Paragraph</v-card-text>
                    <v-btn color="#CD8F51">READ MORE</v-btn>
                </v-card>
            </v-col>
            <v-col md="4">
                <v-card>
                    <v-img src="" cover></v-img>
                    <v-card-title>Some Title</v-card-title>
                    <v-card-text>Some Paragraph</v-card-text>
                    <v-btn color="#CD8F51">READ MORE</v-btn>
                </v-card>
            </v-col>
            <v-col md="4">
                <v-card>
                    <v-img src="" cover></v-img>
                    <v-card-title>Some Title</v-card-title>
                    <v-card-text>Some Paragraph</v-card-text>
                    <v-btn color="#CD8F51">READ MORE</v-btn>
                </v-card>
            </v-col>
        </v-row>
    </v-container>
    <!--Reviews-->
    <v-container>
        <v-row>
            <v-col md="3">
                <v-card color="#0011">
                    <v-card-text> Best gymnasium in town, affordable and non-refundable</v-card-text>
                    <v-rating :length="5" :size="32" :model-value="2" active-color="primary"></v-rating>
                </v-card>
            </v-col>
             <v-col md="3">
                <v-card color="#CFD0D6">
                    <v-card-text> Top rated gym in Nariobi</v-card-text>
                    <v-rating :length="5" :size="32" :model-value="3" active-color="primary"></v-rating>
                </v-card>
            </v-col>
             <v-col md="3">
                <v-card color="#CFD0D6">
                    <v-card-text> Best and durable equipments </v-card-text>
                    <v-rating :length="5" :size="32" :model-value="4" active-color="primary"></v-rating>
                </v-card>
            </v-col>
             <v-col md="3">
                <v-card color="#CFD0D6">
                    <v-card-text> Worldclass assinstance from trainers </v-card-text>
                    <v-rating :length="5" :size="32" :model-value="5" active-color="primary"></v-rating>
                </v-card>
            </v-col>

        </v-row>
    </v-container>
    <v-container style="background-color:#CFD0D6" max-width="100%">
        <v-row class="text-center">
            <div class="text-title-large font-weight-light text-medium-emphasis mb-8 ">Get in Touch</div>
            <div class="text-title-large font-weight-light text-medium-emphasis mb-8 ">0712345678 | macFit@gmail.com</div>
            <div class="text-title-large font-weight-light text-medium-emphasis mb-8 ">Opening Hours</div>
            <div class="text-title-large font-weight-light text-medium-emphasis mb-8 ">Mon-Fri: 5.00am-8.30pm | weekend:5.00am-10.30pm</div>
            <div class="text-title-large font-weight-light text-medium-emphasis mb-8 ">MacFit gym, 3rd floor, <Math></Math>ountain Mall</div>
            <div class="text-title-large font-weight-light text-medium-emphasis mb-8 ">Designed by Shelmith</div>
        </v-row>
    </v-container>
</template>