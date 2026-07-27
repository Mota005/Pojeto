<script setup>
import {ref} from 'vue'

const carrinhoAberto= ref(false)

const alternarCarrinho=()=>{
carrinhoAberto.value = !carrinhoAberto.value
}

const fecharCarrinho=()=>{
    carrinhoAberto.value=false
}

</script>´

<template>
    <button
        class="btn-carrinho"
        @click="alternarCarrinho"
        :class="{'is-active':carrinhoAberto}"
   >
    Ver Carrinho 🍣
   </button>
   <div class="painel-carrinho" :class="{'painel-visivel':carrinhoAberto}" >
    <p>O teu carrinho está vazio...</p>
    <button class="btn-fechar" @click="fecharCarrinho">
        Fechar X
    </button>
   </div>
</template>    