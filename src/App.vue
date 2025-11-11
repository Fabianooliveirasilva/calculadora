<template>
  <div id="app">
    <h1>Calculadora</h1>
    <CalculatorPanel />
  </div>
</template>

<script>
import CalculatorPanel from "./main/CalculatorPanel.vue";
export default {
  components: {
    CalculatorPanel,
  },
};
</script>

<style>
* {
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

body {
  margin: 0;
}

#app {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  height: 100vh;
  text-align: center;
  color: #fff;
  font-size: 2rem;
  background: linear-gradient(45deg, #1e3c72, #2a5298);
}
</style>
