<script setup>
import { ref } from 'vue';
import { ssrRenderAttr } from 'vue/server-renderer';
    const book = "The Great Adventure";
    const author = "Alex Cruz";
    const category = "Fiction";
    const num1 = 350;
    const num2 = 50;
    const count = ref(0);
    const a = "Available";
    const b = "Borrowed";
    const before = ref(false);

    const img = "https://i.ytimg.com/vi/IvmTOkJrJd8/sddefault.jpg";

 
    function increase(){
        count.value++;
    }
    function getBookDetails() {
        return
        `${book} by ${author} - Category: ${category}`;

        console.log(getBookDetails());
    }

    function toggleAvailability() {
        before.value = !before.value;
    }



    console.log(getBookDetails());

    
</script>

<template>
  <div>
    <h1>Book Details</h1>
     <p>{{book }}</p>
     <p>{{ author }}</p>
     <p>{{ category }}</p>
     <br></br>
    <p>{{ getBookDetails() }}</p>
    <p>Price 350</p>
    <p>discount 50</p>
    <p>Final Price:{{ num1 - num2 }}</p>
    <br></br>
    <p>Borrowed Books: {{ count }}</p>
    <button @click="increase">click</button>


    <p>Available Books: {{ before ? a : b }}</p>
    <button @click="toggleAvailability">click</button>
    <br></br>
    <img :src="img" />
        
  </div>
</template>