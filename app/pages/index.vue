<template>
  <div>
     <input type="text" v-model="category" placeholder="Gerar Task..." />
    <button @click="handleClick">Gerar</button>
    <div v-show="result">
      <h2>Resultado:</h2>
      <p>{{ result }}</p>
      </div>
    </div>

</template>

<script setup>
const category = ref('');
const result = ref('');
   async function handleClick() {
        const text = await fetch('http://localhost:8080/api/tasks/generate', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({ category: category.value })
        });
        const data = await text.text();
        result.value = data;
        console.log(result.value);
    }
</script>