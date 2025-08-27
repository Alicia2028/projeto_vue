<template>
    <h1>Meu nome é: {{  nome }}</h1>
</template>

<script>
export default{
    nome: 'LifeCycle',
    data(){
        return{
            nome:'Ainda não sei'
        }
    },
    created(){
        setTimeout(() =>{
        this.nome= 'Alicia'
        },1000)
    },
    mounted(){
        setTimeout(() =>{
        this.nome = 'Fulano'
        },2000);
    }
}
</script>