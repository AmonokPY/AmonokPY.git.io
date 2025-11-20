<template>
  <div class="inicio-container">
    <!-- Fondo -->
    <img 
      :src="require('@/assets/inicio/Fondo.png')" 
      class="fondo-inicio"
      alt="Fondo Inicio"
    />

    <!-- Modo edición activado -->
    <div v-if="modoEdicion" class="controles-edicion">
      <button @click="guardarDiseno" class="btn-guardar">💾 Guardar Diseño</button>
      <button @click="modoEdicion = false" class="btn-salir">❌ Salir Edición</button>
      <label class="toggle-edicion">
        <input type="checkbox" v-model="mostrarGuias"> Mostrar Guías
      </label>
    </div>
    <button v-else @click="activarModoEdicion" class="btn-editar">✏️ Editar Diseño</button>

    <!-- Todos los elementos editables -->
    <div
      v-for="(elemento, index) in elementos"
      :key="index"
      class="elemento-editable"
      :class="{ 'seleccionado': elementoSeleccionado === index, 'con-guias': mostrarGuias }"
      :style="{
        left: elemento.x + 'px',
        top: elemento.y + 'px',
        width: elemento.ancho + 'px',
        transform: `scale(${elemento.escala})`
      }"
      @mousedown="seleccionarElemento($event, index)"
    >
      <img 
        :src="require(`@/assets/inicio/${elemento.imagen}`)"
        class="imagen-elemento"
        :alt="elemento.nombre"
        @click="!modoEdicion && ejecutarAccion(elemento.accion)"
      />

      <!-- Controles de edición (solo en modo edición) -->
      <div v-if="modoEdicion && elementoSeleccionado === index" class="controles-elemento">
        <!-- Control de escala -->
        <div class="control-escala">
          <button @click="cambiarEscala(-0.1, index)" class="btn-control">─</button>
          <span class="texto-escala">{{ Math.round(elemento.escala * 100) }}%</span>
          <button @click="cambiarEscala(0.1, index)" class="btn-control">＋</button>
        </div>

        <!-- Control de tamaño -->
        <div class="control-tamaño">
          <div class="control-ancho">
            <span>Ancho:</span>
            <input 
              type="number" 
              v-model.number="elemento.ancho" 
              min="50" 
              max="800"
              @change="ajustarEscalaAutomatica(index)"
            >
          </div>
        </div>

        <!-- Controladores de redimensionamiento -->
        <div class="controlador controlador-n" @mousedown.stop="iniciarRedimension('n', $event, index)"></div>
        <div class="controlador controlador-s" @mousedown.stop="iniciarRedimension('s', $event, index)"></div>
        <div class="controlador controlador-e" @mousedown.stop="iniciarRedimension('e', $event, index)"></div>
        <div class="controlador controlador-w" @mousedown.stop="iniciarRedimension('w', $event, index)"></div>
        <div class="controlador controlador-ne" @mousedown.stop="iniciarRedimension('ne', $event, index)"></div>
        <div class="controlador controlador-nw" @mousedown.stop="iniciarRedimension('nw', $event, index)"></div>
        <div class="controlador controlador-se" @mousedown.stop="iniciarRedimension('se', $event, index)"></div>
        <div class="controlador controlador-sw" @mousedown.stop="iniciarRedimension('sw', $event, index)"></div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'PantallaInicio',
  data() {
    return {
      modoEdicion: false,
      mostrarGuias: true,
      elementoSeleccionado: null,
      elementos: [
        { nombre: 'Jugar', imagen: 'boton_jugar.png', accion: 'jugar', x: 1071, y: 690, ancho: 352, escala: 1 },
        { nombre: 'Álbum', imagen: 'boton_album.png', accion: 'abrirAlbum', x: 1106, y: 155, ancho: 306, escala: 1 },
        { nombre: 'Misiones', imagen: 'boton_misiones.png', accion: 'abrirMisiones', x: 1103, y: 288, ancho: 313, escala: 1 },
        { nombre: 'Mercado', imagen: 'boton_mercado.png', accion: 'abrirMercado', x: 1093, y: 441, ancho: 313, escala: 1 },
        { nombre: 'Eventos', imagen: 'boton_eventos.png', accion: 'abrirEventos', x: 425, y: 730, ancho: 458, escala: 1 },
        { nombre: 'Facebook', imagen: 'icono_facebook.png', accion: 'abrirFacebook', x: 133, y: 734, ancho: 62, escala: 1 },
        { nombre: 'Instagram', imagen: 'icono_instagram.png', accion: 'abrirInstagram', x: 36, y: 733, ancho: 62, escala: 1 },
        { nombre: 'Sonido', imagen: 'sonido.png', accion: 'toggleSonido', x: window.innerWidth - 100, y: 50, ancho: 60, escala: 1 }
      ],
      // Variables para arrastre
      arrastrando: false,
      offsetX: 0,
      offsetY: 0,
      // Variables para redimensionamiento
      redimensionando: false,
      direccionRedimension: '',
      anchoInicial: 0,
      altoInicial: 0,
      xInicial: 0,
      yInicial: 0,
      // Estado del sonido
      sonidoActivo: true
    }
  },
  mounted() {
    this.cargarDisenoGuardado();
    // Cargar estado del sonido
    const sonidoGuardado = localStorage.getItem('sonidoActivo');
    if (sonidoGuardado !== null) {
      this.sonidoActivo = JSON.parse(sonidoGuardado);
    }
    this.actualizarIconoSonido();
  },
  methods: {
    activarModoEdicion() {
      this.modoEdicion = true;
      this.elementoSeleccionado = null;
    },

    seleccionarElemento(event, index) {
      if (!this.modoEdicion) {
        this.ejecutarAccion(this.elementos[index].accion);
        return;
      }
      
      this.elementoSeleccionado = index;
      this.iniciarArrastre(event, index);
    },

    ejecutarAccion(accion) {
      const acciones = {
        jugar: () => this.$emit('cambiar-pantalla', 'mapa'),
        abrirAlbum: () => alert('Álbum - Próximamente'),
        abrirMisiones: () => alert('Misiones - Próximamente'),
        abrirMercado: () => alert('Mercado - Próximamente'),
        abrirEventos: () => alert('Eventos - Próximamente'),
        abrirFacebook: () => alert('Facebook - Próximamente'),
        abrirInstagram() {
          // Redirigir a la cuenta de Instagram
          window.open('https://instagram.com/susurrosancestrales.lumbral', '_blank')
        },
        toggleSonido: () => this.toggleSonido()
      };
      
      if (acciones[accion]) acciones[accion]();
    },

    toggleSonido() {
      this.sonidoActivo = !this.sonidoActivo;
      localStorage.setItem('sonidoActivo', this.sonidoActivo);
      this.actualizarIconoSonido();
      
      if (this.sonidoActivo) {
        alert('🔊 Sonido activado');
        // Aquí puedes agregar lógica para reproducir sonido de fondo
      } else {
        alert('🔇 Sonido desactivado');
        // Aquí puedes agregar lógica para pausar sonido de fondo
      }
    },

    actualizarIconoSonido() {
      // Cambiar la imagen del icono de sonido según el estado
      const indiceSonido = this.elementos.findIndex(e => e.nombre === 'Sonido');
      if (indiceSonido !== -1) {
        this.elementos[indiceSonido].imagen = this.sonidoActivo ? 'sonido.png' : 'sonido_mute.png';
      }
    },

    // Sistema de arrastre
    iniciarArrastre(event, index) {
      this.arrastrando = true;
      this.offsetX = event.clientX - this.elementos[index].x;
      this.offsetY = event.clientY - this.elementos[index].y;
      
      document.addEventListener('mousemove', this.moverElemento);
      document.addEventListener('mouseup', this.detenerArrastre);
    },

    moverElemento(event) {
      if (!this.arrastrando || this.elementoSeleccionado === null) return;
      
      const elemento = this.elementos[this.elementoSeleccionado];
      elemento.x = event.clientX - this.offsetX;
      elemento.y = event.clientY - this.offsetY;
    },

    detenerArrastre() {
      this.arrastrando = false;
      document.removeEventListener('mousemove', this.moverElemento);
      document.removeEventListener('mouseup', this.detenerArrastre);
    },

    // Sistema de escala
    cambiarEscala(cantidad, index) {
      const elemento = this.elementos[index];
      const nuevaEscala = elemento.escala + cantidad;
      if (nuevaEscala >= 0.3 && nuevaEscala <= 3) {
        elemento.escala = Math.round(nuevaEscala * 10) / 10;
      }
    },

    ajustarEscalaAutomatica(index) {
      // Ajusta la escala automáticamente cuando cambia el ancho
      const elemento = this.elementos[index];
      const anchoOriginal = this.obtenerAnchoOriginal(elemento.nombre);
      elemento.escala = elemento.ancho / anchoOriginal;
    },

    obtenerAnchoOriginal(nombre) {
      const anchosOriginales = {
        'Jugar': 280, 'Álbum': 280, 'Misiones': 280, 'Mercado': 280, 'Eventos': 350,
        'Facebook': 50, 'Instagram': 50, 'Sonido': 60
      };
      return anchosOriginales[nombre] || 280;
    },

    // Sistema de redimensionamiento
    iniciarRedimension(direccion, event, index) {
      this.redimensionando = true;
      this.direccionRedimension = direccion;
      this.elementoSeleccionado = index;
      
      const elemento = this.elementos[index];
      this.anchoInicial = elemento.ancho;
      this.xInicial = elemento.x;
      this.yInicial = elemento.y;
      this.mouseXInicial = event.clientX;
      this.mouseYInicial = event.clientY;
      
      document.addEventListener('mousemove', this.redimensionarElemento);
      document.addEventListener('mouseup', this.detenerRedimension);
    },

    redimensionarElemento(event) {
      if (!this.redimensionando || this.elementoSeleccionado === null) return;
      
      const elemento = this.elementos[this.elementoSeleccionado];
      const deltaX = event.clientX - this.mouseXInicial;
      const deltaY = event.clientY - this.mouseYInicial;
      
      switch (this.direccionRedimension) {
        case 'e':
          elemento.ancho = Math.max(50, this.anchoInicial + deltaX);
          break;
        case 'w':
          elemento.ancho = Math.max(50, this.anchoInicial - deltaX);
          elemento.x = this.xInicial + deltaX;
          break;
        case 's':
          // Para mantener proporción en botones
          elemento.ancho = Math.max(50, this.anchoInicial + deltaX);
          break;
        case 'n':
          elemento.ancho = Math.max(50, this.anchoInicial - deltaX);
          elemento.y = this.yInicial + deltaY;
          break;
        case 'se':
          elemento.ancho = Math.max(50, this.anchoInicial + deltaX);
          break;
        case 'sw':
          elemento.ancho = Math.max(50, this.anchoInicial - deltaX);
          elemento.x = this.xInicial + deltaX;
          break;
        case 'ne':
          elemento.ancho = Math.max(50, this.anchoInicial + deltaX);
          elemento.y = this.yInicial + deltaY;
          break;
        case 'nw':
          elemento.ancho = Math.max(50, this.anchoInicial - deltaX);
          elemento.x = this.xInicial + deltaX;
          elemento.y = this.yInicial + deltaY;
          break;
      }
      
      this.ajustarEscalaAutomatica(this.elementoSeleccionado);
    },

    detenerRedimension() {
      this.redimensionando = false;
      document.removeEventListener('mousemove', this.redimensionarElemento);
      document.removeEventListener('mouseup', this.detenerRedimension);
    },

    // Guardar y cargar diseño
    guardarDiseno() {
      localStorage.setItem('disenoInicio', JSON.stringify(this.elementos));
      alert('✅ Diseño guardado correctamente');
    },

    cargarDisenoGuardado() {
      const disenoGuardado = localStorage.getItem('disenoInicio');
      if (disenoGuardado) {
        const elementosCargados = JSON.parse(disenoGuardado);
        
        // Verificar si ya existe el icono de sonido en el diseño guardado
        const tieneSonido = elementosCargados.some(e => e.nombre === 'Sonido');
        
        if (!tieneSonido) {
          // Agregar el icono de sonido si no existe
          elementosCargados.push({ 
            nombre: 'Sonido', 
            imagen: 'sonido.png', 
            accion: 'toggleSonido', 
            x: window.innerWidth - 100, 
            y: 50, 
            ancho: 60, 
            escala: 1 
          });
        }
        
        this.elementos = elementosCargados;
      }
    }
  }
}
</script>

<style scoped>
.inicio-container {
  position: relative;
  width: 100%;
  height: 100vh;
  overflow: hidden;
  user-select: none;
}

.fondo-inicio {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  z-index: 1;
}

/* Controles de edición */
.controles-edicion {
  position: absolute;
  top: 20px;
  left: 20px;
  background: rgba(0, 0, 0, 0.8);
  padding: 15px;
  border-radius: 10px;
  z-index: 1000;
  display: flex;
  gap: 10px;
  align-items: center;
}

.btn-editar {
  position: absolute;
  top: 20px;
  left: 20px;
  background: #4CAF50;
  color: white;
  border: none;
  padding: 10px 15px;
  border-radius: 5px;
  cursor: pointer;
  z-index: 1000;
  font-weight: bold;
}

.btn-guardar {
  background: #2196F3;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 5px;
  cursor: pointer;
}

.btn-salir {
  background: #f44336;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 5px;
  cursor: pointer;
}

.toggle-edicion {
  color: white;
  font-size: 12px;
}

/* Elementos editables */
.elemento-editable {
  position: absolute;
  cursor: move;
  z-index: 2;
  transition: transform 0.1s ease;
}

.elemento-editable.seleccionado {
  z-index: 3;
  outline: 2px dashed #4CAF50;
}

.elemento-editable.con-guias.seleccionado {
  outline: 2px dashed #FF9800;
}

.imagen-elemento {
  width: 100%;
  height: auto;
  display: block;
  pointer-events: none;
}

/* Controles de elemento */
.controles-elemento {
  position: absolute;
  top: -40px;
  left: 0;
  background: rgba(0, 0, 0, 0.9);
  padding: 8px;
  border-radius: 5px;
  display: flex;
  gap: 10px;
  align-items: center;
  font-size: 12px;
  color: white;
}

.control-escala {
  display: flex;
  align-items: center;
  gap: 5px;
}

.btn-control {
  background: #666;
  color: white;
  border: none;
  width: 20px;
  height: 20px;
  border-radius: 3px;
  cursor: pointer;
  font-size: 10px;
}

.texto-escala {
  font-size: 11px;
  min-width: 40px;
  text-align: center;
}

.control-tamaño {
  display: flex;
  gap: 8px;
}

.control-ancho {
  display: flex;
  align-items: center;
  gap: 4px;
}

.control-ancho input {
  width: 50px;
  padding: 2px;
  border: 1px solid #666;
  border-radius: 3px;
  background: #333;
  color: white;
}

/* Controladores de redimensionamiento */
.controlador {
  position: absolute;
  width: 8px;
  height: 8px;
  background: #4CAF50;
  border: 1px solid white;
  border-radius: 50%;
  z-index: 4;
}

.controlador-n { top: -4px; left: 50%; transform: translateX(-50%); cursor: n-resize; }
.controlador-s { bottom: -4px; left: 50%; transform: translateX(-50%); cursor: s-resize; }
.controlador-e { right: -4px; top: 50%; transform: translateY(-50%); cursor: e-resize; }
.controlador-w { left: -4px; top: 50%; transform: translateY(-50%); cursor: w-resize; }
.controlador-ne { top: -4px; right: -4px; cursor: ne-resize; }
.controlador-nw { top: -4px; left: -4px; cursor: nw-resize; }
.controlador-se { bottom: -4px; right: -4px; cursor: se-resize; }
.controlador-sw { bottom: -4px; left: -4px; cursor: sw-resize; }

/* Efectos hover cuando no está en edición */
.elemento-editable:not(.seleccionado):hover {
  transform: scale(1.05);
  filter: drop-shadow(0 6px 12px rgba(0, 0, 0, 0.8));
}
</style>