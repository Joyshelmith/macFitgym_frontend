<script setup>
import { ref } from 'vue'

  const rules = {
    required: value => !!value || 'Required.',
    min: v => v.length >= 8 || 'Min 8 characters',
    emailMatch: () => (`The email and password you entered don't match`),
  }

  const show1 = ref(false)
  const show2 = ref(true)
  const password = ref(null)

</script>

<template>
    <v-container width="50%" class="text-center" mt="12">
        <v-row>
            <v-col md="12">
                <v-form width="=50%">
                   <v-row>
                    <v-col md="12">
                        <v-icon color=#3A4B68 icon="mdi-weight-lifter"></v-icon>
                    </v-col>
                   </v-row>
                   </v-form>
                <v-col>
                    <div class="text-display-small font-weight-medium">Welcome to MacFit gym</div>
                </v-col>
            </v-col>
        </v-row>
        <v-row>
            <v-col md="6">
            <div class="text-title-large font-weight-medium text-right">Username</div>
            </v-col>
            <v-col md="6" >
                <v-text-field variant="outlined"></v-text-field>
            </v-col>
        </v-row>
         <v-row>
            <v-col md="6">
            <div class="text-title-large font-weight-medium text-right">Password</div>
            </v-col>
            <v-col md="6">
                <v-text-field v-model="password"
                            :append-icon="show1 ? 'mdi-eye' : 'mdi-eye-off'"
                            :rules="[rules.required, rules.min]"
                            :type="show1 ? 'text' : 'password'"
                            variant="outlined"
                            @click:append="show1 = !show1">
        </v-text-field>
        </v-col>
         <v-row>
            <v-col md="12">
                <v-btn color="#93B865" variant="elevated" width="30%">Login</v-btn>
            </v-col>
        </v-row>
        <v-row>
            <v-col md="12">
            <div>New to MacFit gym? Create an account</div>
            </v-col>
        </v-row>
      </v-row>
    </v-container>
       
</template>
