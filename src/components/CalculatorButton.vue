<template>
  <button
    class="CalculatorButton"
    @click="$emit('onCalcButtonClick', label)"
    :class="{ double, triple, operation }"
  >
    {{ label }}
  </button>
</template>
<script>
export default {
  props: {
    label: {},
    operation: { type: Boolean, default: false },
    double: { type: Boolean, default: false },
    triple: { type: Boolean, default: false },
  },
  name: "CalculatorButton",
};
</script>
<style>
:root {
  --button-bg: #f0f0f0;
  --border-button: solid 1px #999;
}
.CalculatorButton {
  background-color: var(--button-bg);
  border: none;
  font-size: 1.4em;
  border-right: var(--border-button);
  border-bottom: var(--border-button);
  outline: none;
}
.CalculatorButton:active {
  background-color: #fa8231;
  color: #fff;
}
.CalculatorButton.double {
  grid-column: span 2;
}
.CalculatorButton.triple {
  grid-column: span 3;
}
.CalculatorButton.operation {
  background-color: #49df0e;
  color: #fff;
}
.CalculatorButton.operation:active {
  background-color: #0abde3cc;
}
</style>
