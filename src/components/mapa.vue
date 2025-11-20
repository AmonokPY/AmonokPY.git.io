<template>
  <div class="mapa-container">
    <!-- Botón Volver -->
    <button class="boton-volver" @click="volver">
      ← VOLVER
    </button>

    <!-- Fondo del mapa -->
    <div class="mapa-background">
      <!-- Pasto como fondo base -->
      <img 
        :src="require('@/assets/mapa/fondo_pasto.png')" 
        class="fondo-pasto"
        alt="Pasto"
      />

      <!-- Nubes animadas en los bordes -->
      <div class="nubes-container">
        <img
          v-for="(nube, index) in nubes"
          :key="index"
          :src="nube.src"
          class="nube"
          :style="{
            top: nube.top + 'px',
            left: nube.left + 'px',
            animationDuration: nube.duration + 's',
            animationDelay: nube.delay + 's'
          }"
          alt="Nube"
        />
      </div>

      <!-- Elementos decorativos del mapa -->
      <div class="elementos-mapa">
        <!-- IGLESIA SUPER GRANDE -->
        <img 
          :src="require('@/assets/mapa/iglesia.png')" 
          class="iglesia elemento-colision"
          :style="{
            left: configIglesia.x + 'px', 
            top: configIglesia.y + 'px',
            width: configIglesia.ancho + 'px',
            height: configIglesia.alto + 'px'
          }"
          alt="Iglesia"
        />

        <!-- Árboles y plantas -->
        <img 
          :src="require('@/assets/mapa/arbol 1.png')" 
          class="arbol1 elemento-colision"
          :style="{ left: '100px', top: '150px' }"
          alt="Árbol 1"
        />
        <img 
          :src="require('@/assets/mapa/pino.png')" 
          class="pino elemento-colision"
          :style="{ left: '1200px', top: '200px' }"
          alt="Pino"
        />
        <img 
          :src="require('@/assets/mapa/manzano.png')" 
          class="manzano elemento-colision"
          :style="{ left: '300px', top: '500px' }"
          alt="Manzano"
        />

        <!-- MANZANO 1 ELIMINADO -->

        <!-- Flores -->
        <img 
          :src="require('@/assets/mapa/margaritas.png')" 
          class="margaritas elemento-colision"
          :style="{ left: '200px', top: '300px' }"
          alt="Margaritas"
        />
        <img 
          :src="require('@/assets/mapa/margaritas 2.png')" 
          class="margaritas2 elemento-colision"
          :style="{ left: '1100px', top: '350px' }"
          alt="Margaritas 2"
        />
        <img 
          :src="require('@/assets/mapa/tulipanes.png')" 
          class="tulipanes elemento-colision"
          :style="{ left: '400px', top: '200px' }"
          alt="Tulipanes"
        />
        <img 
          :src="require('@/assets/mapa/tulipanes1.png')" 
          class="tulipanes1 elemento-colision"
          :style="{ left: '800px', top: '250px' }"
          alt="Tulipanes 1"
        />
      </div>

      <!-- Personaje -->
      <div 
        class="personaje"
        :style="{
          left: personajePos.x + 'px',
          top: personajePos.y + 'px',
          transform: `scaleX(${personajeDireccion})`
        }"
      >
        <div class="cuerpo"></div>
        <div class="ojos"></div>
      </div>

      <!-- Letrero de espacio cuando está cerca de la iglesia -->
      <div 
        v-if="mostrarLetrero" 
        class="letrero-espacio"
        :style="{ 
          left: (configIglesia.x + configIglesia.ancho / 2 - 40) + 'px', 
          top: (configIglesia.y - 50) + 'px' 
        }"
      >
        <div class="letrero-texto">ESPACIO</div>
        <div class="instruccion">Presiona ENTER</div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'MapaJuego',
  data() {
    return {
      personajePos: { x: 100, y: 100 },
      personajeDireccion: 1, // 1 para derecha, -1 para izquierda
      velocidad: 5,
      mostrarLetrero: false,
      teclas: {
        w: false,
        a: false,
        s: false,
        d: false
      },
      nubes: [],
      elementosColision: [],
      
      // CONFIGURACIÓN IGLESIA SUPER GRANDE
      configIglesia: {
        x: 450,     // Posición X (centrada horizontalmente)
        y: 150,     // Posición Y (más arriba)
        ancho: 600, // ANCHO SUPER GRANDE
        alto: 500   // ALTO SUPER GRANDE
      }
    }
  },
  mounted() {
    this.inicializarNubes()
    this.inicializarElementosColision()
    this.inicializarControles()
    this.iniciarGameLoop()
  },
  beforeUnmount() {
    document.removeEventListener('keydown', this.manejarTeclaDown)
    document.removeEventListener('keyup', this.manejarTeclaUp)
    document.removeEventListener('keypress', this.manejarEnter)
  },
  methods: {
    volver() {
      this.$emit('cambiar-pantalla', 'inicio')
    },
    
    inicializarNubes() {
      const tiposNubes = [
        require('@/assets/mapa/nube.png'),
        require('@/assets/mapa/nube2.png'),
        require('@/assets/mapa/nube3.png')
      ]
      
      // Crear muchas nubes alrededor de los bordes
      for (let i = 0; i < 30; i++) {
        this.nubes.push({
          src: tiposNubes[Math.floor(Math.random() * tiposNubes.length)],
          top: Math.random() * 100, // Solo en la parte superior
          left: Math.random() * 1400,
          duration: 20 + Math.random() * 30,
          delay: Math.random() * 10
        })
      }
    },
    
    inicializarElementosColision() {
      // Definir áreas de colisión para cada elemento
      this.elementosColision = [
        // Iglesia - COLISIÓN SOLO EN LA PARTE SUPERIOR (permite pasar por abajo)
        { 
          x: this.configIglesia.x, 
          y: this.configIglesia.y, 
          width: this.configIglesia.ancho, 
          height: this.configIglesia.alto - 150 // Reduce la altura de colisión (permite pasar por abajo)
        },
        // Árbol 1
        { x: 100, y: 150, width: 120, height: 150 },
        // Pino
        { x: 1200, y: 200, width: 100, height: 180 },
        // Manzano
        { x: 300, y: 500, width: 80, height: 100 },
        // MANZANO 1 ELIMINADO DE LAS COLISIONES
        // Margaritas
        { x: 200, y: 300, width: 60, height: 40 },
        // Margaritas 2
        { x: 1100, y: 350, width: 60, height: 40 },
        // Tulipanes
        { x: 400, y: 200, width: 50, height: 30 },
        // Tulipanes 1
        { x: 800, y: 250, width: 50, height: 30 },
      ]
    },
    
    inicializarControles() {
      document.addEventListener('keydown', this.manejarTeclaDown)
      document.addEventListener('keyup', this.manejarTeclaUp)
      document.addEventListener('keypress', this.manejarEnter)
    },
    
    manejarTeclaDown(event) {
      const tecla = event.key.toLowerCase()
      if (Object.prototype.hasOwnProperty.call(this.teclas, tecla)) {
        this.teclas[tecla] = true
      }
    },
    
    manejarTeclaUp(event) {
      const tecla = event.key.toLowerCase()
      if (Object.prototype.hasOwnProperty.call(this.teclas, tecla)) {
        this.teclas[tecla] = false
      }
    },
    
    manejarEnter(event) {
      if (event.key === 'Enter' && this.mostrarLetrero) {
        this.entrarIglesia()
      }
    },
    
    entrarIglesia() {
      this.$emit('cambiar-pantalla', 'historia_santo_cristo')
    },
    
    iniciarGameLoop() {
      const gameLoop = () => {
        this.actualizarPersonaje()
        this.verificarProximidadIglesia()
        requestAnimationFrame(gameLoop)
      }
      gameLoop()
    },
    
    actualizarPersonaje() {
      const nuevaPos = { ...this.personajePos }
      
      if (this.teclas.w) nuevaPos.y -= this.velocidad
      if (this.teclas.s) nuevaPos.y += this.velocidad
      if (this.teclas.a) {
        nuevaPos.x -= this.velocidad
        this.personajeDireccion = -1
      }
      if (this.teclas.d) {
        nuevaPos.x += this.velocidad
        this.personajeDireccion = 1
      }
      
      // Limitar movimiento dentro del mapa
      nuevaPos.x = Math.max(0, Math.min(1400, nuevaPos.x))
      nuevaPos.y = Math.max(0, Math.min(700, nuevaPos.y))
      
      // Verificar colisiones
      if (!this.hayColision(nuevaPos)) {
        this.personajePos = nuevaPos
      }
    },
    
    hayColision(nuevaPos) {
      const radioPersonaje = 15
      
      for (const elemento of this.elementosColision) {
        const distanciaX = Math.abs(nuevaPos.x - (elemento.x + elemento.width / 2))
        const distanciaY = Math.abs(nuevaPos.y - (elemento.y + elemento.height / 2))
        
        if (distanciaX > (elemento.width / 2 + radioPersonaje)) continue
        if (distanciaY > (elemento.height / 2 + radioPersonaje)) continue
        
        if (distanciaX <= (elemento.width / 2)) return true
        if (distanciaY <= (elemento.height / 2)) return true
        
        const dx = distanciaX - elemento.width / 2
        const dy = distanciaY - elemento.height / 2
        if (dx * dx + dy * dy <= (radioPersonaje * radioPersonaje)) return true
      }
      
      return false
    },
    
    verificarProximidadIglesia() {
      const centroIglesiaX = this.configIglesia.x + this.configIglesia.ancho / 2
      const centroIglesiaY = this.configIglesia.y + this.configIglesia.alto / 2
      
      const distancia = Math.sqrt(
        Math.pow(this.personajePos.x - centroIglesiaX, 2) +
        Math.pow(this.personajePos.y - centroIglesiaY, 2)
      )
      
      this.mostrarLetrero = distancia < 150 // Aumenté la distancia para la iglesia grande
    }
  }
}
</script>

<style scoped>
.mapa-container {
  position: relative;
  width: 100%;
  height: 100vh;
  overflow: hidden;
  background: linear-gradient(to bottom, #87CEEB, #E0F7FA);
}

.boton-volver {
  position: absolute;
  top: 20px;
  left: 20px;
  background: rgba(0, 0, 0, 0.7);
  color: white;
  border: 2px solid #fff;
  border-radius: 8px;
  padding: 10px 20px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  z-index: 100;
  transition: all 0.3s ease;
}

.boton-volver:hover {
  background: rgba(255, 255, 255, 0.9);
  color: black;
}

.mapa-background {
  position: relative;
  width: 100%;
  height: 100%;
}

.fondo-pasto {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.nubes-container {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 30%;
  pointer-events: none;
}

.nube {
  position: absolute;
  width: 120px;
  height: auto;
  opacity: 0.8;
  animation: moverNube linear infinite;
}

@keyframes moverNube {
  0% { transform: translateX(-10px); }
  50% { transform: translateX(10px); }
  100% { transform: translateX(-10px); }
}

.elementos-mapa {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}

.iglesia {
  position: absolute;
  z-index: 2;
}

.arbol1, .pino {
  position: absolute;
  width: 120px;
  height: auto;
  z-index: 2;
}

.manzano {
  position: absolute;
  width: 80px;
  height: auto;
  z-index: 2;
}

.margaritas, .margaritas2, .tulipanes, .tulipanes1 {
  position: absolute;
  width: 60px;
  height: auto;
  z-index: 1;
}

/* Personaje */
.personaje {
  position: absolute;
  width: 30px;
  height: 30px;
  z-index: 3;
  transition: transform 0.2s ease;
}

.cuerpo {
  width: 30px;
  height: 30px;
  background: #FF6B6B;
  border-radius: 50%;
  position: relative;
  box-shadow: 0 2px 5px rgba(0,0,0,0.3);
}

.ojos {
  position: absolute;
  top: 8px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 8px;
}

.ojos::before,
.ojos::after {
  content: '';
  width: 6px;
  height: 6px;
  background: white;
  border-radius: 50%;
  display: block;
}

/* Letrero */
.letrero-espacio {
  position: absolute;
  background: rgba(0, 0, 0, 0.8);
  color: white;
  padding: 10px 15px;
  border-radius: 10px;
  font-family: 'Arial', sans-serif;
  z-index: 10;
  text-align: center;
  border: 2px solid gold;
  animation: pulsar 1.5s infinite;
}

.letrero-texto {
  font-weight: bold;
  font-size: 14px;
  margin-bottom: 2px;
}

.instruccion {
  font-size: 10px;
  opacity: 0.8;
}

@keyframes pulsar {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

/* Responsive */
@media (max-width: 768px) {
  .personaje {
    width: 25px;
    height: 25px;
  }
  
  .cuerpo {
    width: 25px;
    height: 25px;
  }
}
</style>