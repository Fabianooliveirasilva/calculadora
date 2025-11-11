<template>
  <div class="CalculatorDisplay">{{ value }}</div>
</template>
<script>
export default {
  name: "CalculatorDisplay",
  props: {
    value: {
      type: String,
      default: "0",
    },
  },
};
</script>

<style>
.CalculatorDisplay {
  grid-column: span 4;
  background-color: #8888;
  display: flex;
  justify-content: flex-end;
  align-items: center;
  padding: 20px;
  font-size: 1.4em;
  overflow: hidden;
}
</style>
