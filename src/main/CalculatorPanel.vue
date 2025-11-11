<template>
  <div class="CalculatorPanel">
    <CalculatorDisplay :value="displayValue" />
    <CalculatorButton label="AC" triple @onCalcButtonClick="clearMemory" />
    <CalculatorButton label="/" operation @onCalcButtonClick="setOperation" />
    <CalculatorButton label="7" @onCalcButtonClick="addDigit" />
    <CalculatorButton label="8" @onCalcButtonClick="addDigit" />
    <CalculatorButton label="9" @onCalcButtonClick="addDigit" />
    <CalculatorButton label="*" operation @onCalcButtonClick="setOperation" />
    <CalculatorButton label="4" @onCalcButtonClick="addDigit" />
    <CalculatorButton label="5" @onCalcButtonClick="addDigit" />
    <CalculatorButton label="6" @onCalcButtonClick="addDigit" />
    <CalculatorButton label="-" operation @onCalcButtonClick="setOperation" />
    <CalculatorButton label="1" @onCalcButtonClick="addDigit" />
    <CalculatorButton label="2" @onCalcButtonClick="addDigit" />
    <CalculatorButton label="3" @onCalcButtonClick="addDigit" />
    <CalculatorButton label="+" operation @onCalcButtonClick="setOperation" />
    <CalculatorButton label="0" double="" @onCalcButtonClick="addDigit" />
    <CalculatorButton label="." @onCalcButtonClick="addDigit" />
    <CalculatorButton label="=" operation @onCalcButtonClick="setOperation" />
  </div>
</template>

<script>
import CalculatorDisplay from "../components/CalculatorDisplay.vue";
import CalculatorButton from "../components/CalculatorButton.vue";

export default {
  data: function () {
    return {
      displayValue: "0",
      clearDisplay: false,
      operation: null,
      values: [0, 0],
      current: 0,
    };
  },
  name: "CalculatorPanel",
  components: {
    CalculatorDisplay,
    CalculatorButton,
  },
  methods: {
    clearMemory() {
      Object.assign(this.$data, this.$options.data());
    },
    setOperation(operation) {
      if (this.current === 0) {
        this.operation = operation;
        this.current = 1;
        this.clearDisplay = true;
      } else {
        const equals = operation === "=";
        const currentOperation = this.operation;

        const values = [...this.values];
        try {
          values[0] = eval(`${values[0]} ${currentOperation} ${values[1]}`);
          if (isNaN(this.values[0]) || !isFinite(this.values[0])) {
            this.clearMemory();
            return;
          }
        } catch (e) {
          this.$emit("onError", e);
        }
        this.values[1] = 0;
        this.displayValue = values[0];
        this.operation = equals ? null : operation;
        this.current = equals ? 0 : 1;
        this.clearDisplay = !equals;
      }
    },
    addDigit(digit) {
      if (digit === "." && this.displayValue.includes(".")) {
        return;
      }

      const clearDisplay = this.displayValue === "0" || this.clearDisplay;

      const currentValue = clearDisplay ? "" : this.displayValue;
      const displayValue = currentValue + digit;
      this.displayValue = displayValue;
      this.clearDisplay = false;

      if (digit !== ".") {
        const i = this.current;
        const newValue = parseFloat(displayValue);
        this.values[i] = newValue;
      }
    },
  },
};
</script>

<style>
.CalculatorPanel {
  height: 320px;
  width: 260px;
  border-radius: 5px;
  overflow: hidden;
  display: grid;
  grid-template-columns: repeat(4, 25%);
  grid-template-rows: 1fr 48px 48px 48px 48px 48px;
}
</style>
