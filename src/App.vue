<template>
    <div>
      <PrimeiroComponenteVue/>
      Teste App.vue: {{teste}}
    </div>
</template>
<script>
import PrimeiroComponenteVue from "./components/PrimeiroComponente.vue"

export default {
  name: 'App',
  components:{
    PrimeiroComponenteVue
  },
  data(){
    return {
      teste: "123",
    }
  }
}
</script>

