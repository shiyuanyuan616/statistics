<template>
    <div class="average-container">
        <h2>Average Calculator</h2>
        <input
            v-model.number="numbers"
            type="text"
            placeholder="Enter numbers separated by commas"
        />
        <button @click="calculateAverage">Calculate</button>
        <p v-if="result !== null">Average: {{ result }}</p>
    </div>
</template>

<script>
export default {
    name: 'AverageDemo',
    data() {
        return {
            numbers: '',
            result: null
        }
    },
    methods: {
        calculateAverage() {
            
            const arr = this.numbers
                .split(',')
                .map(n => parseFloat(n.trim()))
                .filter(n => !isNaN(n))
            
            if (arr.length === 0) {
                this.result = null
                return
            }
            
            this.result = (arr.reduce((a, b) => a + b, 0) / arr.length).toFixed(2)
        }
    }
}
</script>

<style scoped>
.average-container {
    padding: 20px;
}

input {
    padding: 8px;
    margin-right: 10px;
}

button {
    padding: 8px 16px;
    cursor: pointer;
}
</style>