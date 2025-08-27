<template>
    <h2>Essa é a descrição da pessoa:{{ nome }}</h2>
    <Info/>
    <Form/>
</template>

<script>
import info from './info.vue';
import Form from './Form.vue';
import Info from './info.vue';

export default{
    name: 'pessoa',
    componentes:{
        info,
        Form
    },
    data(){
        return{
            nome: 'Alicia'
        }

    }
}
</script>