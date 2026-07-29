<script setup>
import {ref} from 'vue'
const tamanho_sel={ref}(null)

const selecionarTamanho = (tamanho) => {
  tamanho_sel.value=tamanho_sel.value===tamanho ? null : tamanho
}
</script>