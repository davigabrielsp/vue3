<template>
    <div>
        <h1>primeiro componente</h1>
        <p>Nome: {{nome}}</p>
        <p>Profissão: {{profissao}}</p>
    </div>
</template>

<script>
    export default {
        name: 'PrimeiroComponente',
        data(){
            return {
                nome: "Admin",
                profissao: "Dev"
            }
        }
    }
</script>
