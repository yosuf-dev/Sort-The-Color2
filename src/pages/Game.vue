<script setup>
import { reactive, ref } from 'vue'
import levelsJson from '../jsons/levels.json'

let username = localStorage.getItem("userName")
let randomLevel = levelsJson.levels[Math.floor(Math.random() * levelsJson.levels.length)]
let endGame = ref(false)
let score = ref(1000)
let request = reactive({
 "playerName": username,
 "levelId": randomLevel.id,
 "levelTitle": randomLevel.title,
 "score": score.value,
 "moves": null,
 "timeSpent": null,
 "isWin": false,
 "createdAt": "2026-07-25T10:30:00.000Z"
})
let timer = ref(randomLevel.timeLimit)
console.log(randomLevel)

const intervalTimer = setInterval(() => {
    if (timer.value == 0) {
        clearInterval(intervalTimer)
        request.isWin = false
        endGame.value = true
    } else {
        timer.value -= 1
    }
}, 1000);

const handleRestart = ()=>{
    location.reload()
}
</script>

<template>
    <div class="container">
        <header>
            <button @click="handleRestart">restart</button>
            <span class="score">score: {{ score }}</span>
            <h2>{{ randomLevel.title }}</h2>
            <span class="time">time: {{ timer }}s</span>
            <span class="name">name: {{ username }}</span>
        </header>

    </div>
</template>

<style scoped>
.container {
    width: 100%;
    height: 100vh;
    overflow: auto;
    background-color: #202020;
}

header {
    width: 100%;
    padding: 20px;
    color: white;
    background-color: black;
    border-bottom: 0.1px solid gray;
    position: fixed;
    top: 0;
    display: flex;
    justify-content: space-around;
    align-items: center;
    gap: 30px;
    flex-wrap: wrap;
}
</style>