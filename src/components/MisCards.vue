<template>
  <div class="contenedor">
    
    <header>
      <h2>Lista de Países ({{ paises.length }}/10)</h2>
    </header>

    <section class="acciones">
      <button @click="agregarPais" :disabled="paises.length >= 10">
        Agregar País
      </button>
    </section>

  
    <main>
      <ul>
        <li v-for="(pais, index) in paises" :key="index">
          <img
            v-if="pais.imagen"
            :src="pais.imagen"
            :alt="pais.nombre"
            width="80"
          />
          {{ pais.nombre }} - {{ pais.habitantes.toLocaleString("es-ES") }} habitantes
        </li>
      </ul>
    </main>

    
    <footer>
      <p v-if="paises.length === 0">No hay países en la lista.</p>
      <p v-if="paises.length >= 10" style="color: red;">
        Solo puedes agregar hasta 10 países.
      </p>
    </footer>
  </div>
</template>

<script>
export default {
  name: "MisCards",
  data() {
    return {
      paises: [
        { nombre: "México", habitantes: 126000000, imagen: require("../assets/paisaje-1.png") },
        { nombre: "Argentina", habitantes: 45000000, imagen: require("../assets/paisaje-2.jpg") },
        { nombre: "Noruega", habitantes: 5400000, imagen: require("../assets/auroras.jpg") },
        { nombre: "Estados Unidos", habitantes: 331000000, imagen: require("../assets/estadosunidos.jpg") },
        { nombre: "Perú", habitantes: 33000000, imagen: require("../assets/machupichu.jpg") },
        { nombre: "China", habitantes: 1400000000, imagen: require("../assets/muralla.jpg") },
        { nombre: "Suiza", habitantes: 8700000, imagen: require("../assets/Suiza.jpg") },
        { nombre: "Italia", habitantes: 60000000, imagen: require("../assets/roma.jpg") },
        { nombre: "Colombia", habitantes: 51000000, imagen: require("../assets/paisaje-3.jpg") },
        { nombre: "Rusia", habitantes: 146000000, imagen: require("../assets/rusia.jpg") },
      ],
      imagenesNuevas: [
        require("../assets/machupichu.jpg"),
        require("../assets/rusia.jpg"),
        require("../assets/muralla.jpg"),
        require("../assets/roma.jpg"),
        require("../assets/auroras.jpg"),
        require("../assets/estadosunidos.jpg"),
        require("../assets/torre.jpg"),
        require("../assets/Suiza.jpg"),
      ],
      imagenIndex: 0,
    };
  },
  methods: {
    agregarPais() {
      if (this.paises.length < 10) {
        const imagen =
          this.imagenesNuevas[this.imagenIndex % this.imagenesNuevas.length];
        this.paises.push({
          nombre: "Nuevo País " + (this.paises.length + 1),
          habitantes: Math.floor(Math.random() * 100000000) + 1000000,
          imagen: imagen,
        });
        this.imagenIndex++;
      }
    },
  },
};
</script>

<style scoped>
.contenedor {
  max-width: 600px;
  margin: auto;
  padding: 1rem;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  margin-bottom: 1rem;
  background: #f0f0f0;
  padding: 0.5rem;
  border-radius: 8px;
  display: flex;
  align-items: center;
  gap: 1rem;
}

button {
  margin-bottom: 1rem;
  background: #1976d2;
  color: white;
  border: none;
  border-radius: 4px;
  padding: 0.3rem 0.8rem;
  cursor: pointer;
}

button:disabled {
  background: #bdbdbd;
  cursor: not-allowed;
}

button:hover:enabled {
  background: #1565c0;
}
</style>
