<script setup>
import { useRoute } from 'vue-router';
    let route = useRoute()
    console.log(route);
    const clickReStart = ()=>{
        location.replace("/game")
    }
</script>

<template>
    <div class="container">
        <main>
            <h1 :style="{color: route.query.isWin ? 'green' : 'red'}">{{ route.query.isWin ? "Win" : "Loss" }}</h1>
            <ul>
                <li>playerName: {{ route.query.playerName }}</li>
                <li>levelTitle: {{ route.query.levelTitle }}</li>
                <li>score: {{ route.query.score[0] }}</li>
                <li>moves: {{ route.query.moves }}</li>
                <li>timeSpent: {{ route.query.timeSpent }}</li>
            </ul>
            <button @click="clickReStart">restart</button>
        </main>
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

main {
    padding: 50px;
    background-color: rgba(128, 128, 128, 0.25);
    border-radius: 10px;
    border: 0.1px solid gray;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    gap: 20px;
}

button {
    width: 50%;
    height: 35px;
    color: white;
    background-color: black;
    border-radius: 10px;
    border: 0.1px solid gray;
    cursor: pointer;
}

ul{
    display: flex;
    flex-direction: column;
    gap: 10px;
    color: white;
}
li{
    list-style-type: none;
}
</style>