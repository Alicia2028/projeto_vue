<template>
    <h2>Meu Formulário</h2>
    <form action="">
        <InputText/>
        <br>
        <Submit/>
    </form>
</template>

<script>
import InputText from './form/InputText.vue';
import Submit from './form/Submit.vue';

    export default{
        name: 'Form',
        components: {
            InputText,
            Submit
        }
    }
</script>