<script setup>
  import { ref, onMounted } from "vue";
  import { createClient } from "@supabase/supabase-js";

  const supabaseUrl = "https://xrmwckkkblsgiuuqiurh.supabase.co";
  const supabaseKey = "sb_publishable_5f3N_U9zQYkxUzE8KU9T1Q_RfJxnLYP";

  const supabase = createClient(supabaseUrl, supabaseKey);

  const pedidos = ref([]);

  const Sanwich = ref("");
  const Pan = ref("");
  const Queso = ref("");
  const Jamon = ref("");
  const Vegetales = ref("");
  const Carne = ref("");
  const Comentarios = ref("");

  const show = ref(false);
  const buttonTitle = ref("Mostrar");

  async function cargarPedidos() {
    const { data } = await supabase.from("Sanwich").select();
    pedidos.value = data;
  }

  onMounted(cargarPedidos);

  function mostrarDatos() {
    show.value = !show.value;

    if (show.value) {
      buttonTitle.value = "Ocultar";
    } else {
      buttonTitle.value = "Mostrar";
    }
  }

  async function IngresarPedido() {
    await supabase.from("Sanwich").insert({
      Sanwich: Sanwich.value,
      Pan: Pan.value,
      Queso: Queso.value,
      Jamon: Jamon.value,
      Vegetales: Vegetales.value,
      Carne: Carne.value,
      Comentarios: Comentarios.value,
    });

    Sanwich.value = "";
    Pan.value = "";
    Queso.value = "";
    Jamon.value = "";
    Vegetales.value = "";
    Carne.value = "";
    Comentarios.value = "";

    cargarPedidos();
  }
</script>

<template>
  <h1>Pedidos de Sándwiches</h1>

  <form @submit.prevent="IngresarPedido">
    <input type="text" placeholder="Sándwich" v-model="Sanwich" />
    <input type="text" placeholder="Pan" v-model="Pan" />
    <input type="text" placeholder="Queso" v-model="Queso" />
    <input type="text" placeholder="Jamón" v-model="Jamon" />
    <input type="text" placeholder="Vegetales" v-model="Vegetales" />
    <input type="text" placeholder="Carne" v-model="Carne" />
    <input type="text" placeholder="Comentarios" v-model="Comentarios" />
    <button type="submit">Ingresar</button>
  </form>
  <hr />

  <button @click="mostrarDatos">{{ buttonTitle }}</button>

  <table v-if="show">
    <thead>
      <tr>
        <th>Sándwich</th>
        <th>Pan</th>
        <th>Queso</th>
        <th>Jamón</th>
        <th>Vegetales</th>
        <th>Carne</th>
        <th>Comentarios</th>
      </tr>
    </thead>

    <tbody>
      <tr v-for="(pedido, index) in pedidos">
        <td>{{ pedido.Sanwich }}</td>
        <td>{{ pedido.Pan }}</td>
        <td>{{ pedido.Queso }}</td>
        <td>{{ pedido.Jamon }}</td>
        <td>{{ pedido.Vegetales }}</td>
        <td>{{ pedido.Carne }}</td>
        <td>{{ pedido.Comentarios }}</td>
      </tr>
    </tbody>
  </table>
</template>

<style scoped>
  h1 {
    text-align: center;
  }

  form {
    display: flex;
    flex-direction: column;
    align-items: center;
    margin-bottom: 20px;
  }

  input {
    margin-bottom: 10px;
    padding: 5px;
    width: 200px;
  }

  button {
    padding: 5px 10px;
    cursor: pointer;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 20px;
  }

  th,
  td {
    border: 1px solid #ddd;
    padding: 8px;
    text-align: left;
  }

  th {
    background-color: #f2f2f2;
  }
</style>