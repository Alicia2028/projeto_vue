<template>
    <p v-if="esta_trabalhando">Estou trabalhando no momento.</p>
    <p v-else>Estou em busca de novas oportunidade".</p>
    <p>Utilizo as seguintes tecnologias</p>
    <ul>
        <li>JavaScript</li>
        <li>PHP</li>
        <li>Python</li>
    </ul>
    <p v-show="mostrar_email">Mande uma mensagem para: {{ email }}</p>
</template>

<script>
export default{
    nome: 'info',
    data(){
        return{
            esta_trabalhando: true,
            mostrar_email: true,
            email: 'alicia@gmail.com'
        }
    }
}
</script>