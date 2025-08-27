<template>
<h1>Olá Mundo!</h1>
<PrimeiroComponente/>
<LifeCycle/>
<Pessoa/>
</template>

<script>
import PrimeiroComponente from './components/PrimeiroComponente.vue'
import LifeCycle from './components/LifeCycle.vue';
import Pessoa from './components/pessoa.vue';
export default {
  name: 'App',
  components: {
    PrimeiroComponente,
    LifeCycle,
    Pessoa
  }
}
</script>