<template>
  <h1>Bonjour {{ firstname.toUpperCase() }}</h1>
  <p>Comment allez vous ! </p>
  <!-- <p :style ="{color : 'red'}">compteur : {{ count }} </p> -->
   <p :style="{color : count > 5 ? 'red' : 'green'}">compteur => {{ count }}</p>
 <!-- mais je peux aussi écrire :style="{color: count > 5 ? 'red' : 'green'}" -->
  <button v-on:click="increment">Incrémenter</button>
  <button v-on:click="decrement">decrémenter</button>
  <button @click="sortMovies">réorganiser</button>

  <form action="" @submit="addmovie">
    <input type="text" placeholder="nouveau film" v-model="movieName">
    {{ movieName }}
    <button type="submit">ajouter</button>
  </form>  
 <!-- grace a un attribut v-show je met une expression qui m'affiche un message a la cinquieme incrémentation -->
  <!-- //<div v-show="count >= 5  ">Bravo vous avez cliqué plus de 5 fois</div> -->
   <!-- Mais nous pouvons aussi faire des conditions avec v-if v-else -->
  <div v-if="count>=5">bravo</div>
  <div v-else="">nul</div>
<!-- faire une boucle pour afficher les films de la constante movies -->
 <ul>    <!--   attribut :key -->
  <li v-for="movie in movies" :key="movie">{{ movie }}<button @click="deleteMovie(movie)" style="margin-left:30px;">Supprimer</button></li>
  </ul>

  <ul>
    <li v-for="person in personnage">{{ person }}</li>
  </ul>
  <button @click.prevent="randomAge">Changer age</button>
  <button @click.prevent="randomName">changer de nom</button>
  <form action="" @submit.prevent="addName">
    <input type="text" placeholder="entrer un nom" v-model="name">{{ name }}
    
  </form><button type="submit">ajouter nom</button>
</template>

<script setup>
import { ref } from 'vue';
const personnage = ref({
  firstname : 'ayden',
  lastname : 'wat',
  age : 9
})
const name = ref('')
const movieName = ref('')
const firstname = 'ayden';
const firstname2 = 'marco';
const movies = ref([
  'matrix',
  'lilo & stich',
  'titanic' ,
])
const count = ref(0);
// setInterval(() =>{
//   count.value++
// } , 1000)
const increment = (event)=>{
  console.log(event);
  
  count.value++
}

const decrement = () =>{
  count.value--
}
 const deleteMovie = (movie)=>{
      movies.value = movies.value.filter( m => m != movie)
 }
      
 const sortMovies = () =>{
  movies.value.sort((a,b) => a > b ? 1 : -1)
 }

 const addmovie = (event) =>{
 event.preventDefault();
  movies.value.push(movieName.value);
  movieName.value = '';
 }
 const addName = (event) =>{
  event.preventDefault();
    personnage.value.push(name.value);
    name.value = '';
   
 }

 //  Les trois petits points sont appelés l'opérateur de décomposition (ou spread operator en anglais).
//  // Que fait ...personnage.value ?
// Il copie toutes les propriétés de l'objet personnage.value dans un nouvel objet.
 const randomAge = () =>{
  personnage.value = {
    ...personnage.value,
     age : Math.round(Math.random() * 100)
  }
 }
 const randomName = () =>{
  personnage.value.firstname = firstname2.valueOf();
  
 }


</script>

