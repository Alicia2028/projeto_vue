<template>
  <div>
  <h1>Olá Vue</h1>
  <p>Meu Nome é: {{ nome }}, e trabalho como {{ trabalho }}</p>
  </div>
</template>

<script>

export default {
  name: 'PrimeiroComponente',
  data(){
    return{
      nome:"Alícia",
      trabalho:"desenvolvedor de sistemas"
    }
  }
}

</script>