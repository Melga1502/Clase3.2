<script setup>
import DeveloperRegistration from "./greetings/presentation/componets/developer-registration.vue";
import {ref} from "vue";

const firstName = ref("");
const lastName = ref("");
const developerCount = ref(0);
const hasRegistered = ref(false);

function updateRegisteredDeveloperInfo(developer){
  firstName.value = developer.firstName;
  lastName.value = developer.lastName;
  hasRegistered.value = true;
  console.log(`Developer registered: `, developer);
  updateRegisteredDeveloperInfo(developer);
}

function resetRegisteredDeveloperInfo(developer){
  firstName.value = '';
  lastName.value = '';
  hasRegistered.value = false;
  console.log('Registration deferred');
}

function updateDeveloperCount(developer){
  const dev = new Developer(developer.firstName, developer.lastName);
  if (dev.fullName !== 'Unknown')
    developerCount.value++
}


</script>

<template>
  <h1>Hello vue Developer Application</h1>
  <developer-registration
    @developer-registered="updateRegisteredDeveloperInfo"
    @registration-deferred="resetRegisteredDeveloperInfo"/>
</template>
