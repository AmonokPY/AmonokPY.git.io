<template>
  <div id="app">
    <PantallaInicio 
      v-if="pantallaActual === 'inicio'" 
      @cambiar-pantalla="cambiarPantalla"
    />
    <MapaJuego
      v-else-if="pantallaActual === 'mapa'"
      @cambiar-pantalla="cambiarPantalla"
    />
    <HistoriaSantoCristo 
      v-else-if="pantallaActual === 'historia_santo_cristo'" 
      @cambiar-pantalla="cambiarPantalla"
    />
    <!-- Eliminar PuzzleSantoCristo directo ya que está dentro de HistoriaSantoCristo -->
  </div>
</template>

<script>
import PantallaInicio from './components/inicio.vue'
import MapaJuego from './components/mapa.vue'
import HistoriaSantoCristo from './components/historia_santo_cristo.vue'

export default {
  name: 'App',
  components: {
    PantallaInicio,
    MapaJuego,
    HistoriaSantoCristo
  },
  data() {
    return {
      pantallaActual: 'inicio'
    }
  },
  methods: {
    cambiarPantalla(pantalla) {
      this.pantallaActual = pantalla
    }
  }
}
</script>