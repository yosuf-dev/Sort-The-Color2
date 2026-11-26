<script setup>
const handleSubmit = (e) =>{
    localStorage.setItem("userName", e.target["name"].value)
    location.replace('/game')
}
</script>

<template>
    <div class="container">
        <form action="#" @submit.prevent="handleSubmit">
            <h1>Sort The Color</h1>
            <input type="text" name="name" placeholder="Enter your name..." required>
            <button type="submit">Start</button>
        </form>
    </div>
</template>

<style scoped>
.container {
    width: 100%;
    height: 100vh;
    background-color: black;
    display: flex;
    justify-content: center;
    align-items: center;
}

form {
    width: 400px;
    height: 200px;
    background-color: rgba(128, 128, 128, 0.25);
    border-radius: 10px;
    border: 0.1px solid gray;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    gap: 20px;
}

h1 {
    color: white;
}

input {
    width: 70%;
    height: 30px;
    font-size: 16px;
}

button {
    width: 50%;
    height: 35px;
    color: white;
    background-color: black;
    border-radius: 10px;
    border: 0.1px solid gray;

}
</style>