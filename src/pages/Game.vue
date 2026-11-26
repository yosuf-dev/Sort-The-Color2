<script setup>
import { reactive, ref } from 'vue'
import levelsJson from '../jsons/levels.json'

let username = localStorage.getItem("userName")
let randomLevel = levelsJson.levels[Math.floor(Math.random() * levelsJson.levels.length)]
let endGame = ref(false)
let score = ref(1000)
let Pipes = ref([])
let colors = ref([])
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
let pipeClick = reactive({
    id: null,
    click: false
})
let timer = ref(randomLevel.timeLimit)

for (let color of randomLevel.colors) {
    let counstColors = ref(0)
    while (counstColors.value < 4) {
        colors.value.push(color)
        counstColors.value++
    }
}

for (let i = colors.value.length - 1; i > 0; i--) {
    let j = Math.floor(Math.random() * (i + 1));
    [colors.value[i], colors.value[j]] = [colors.value[j], colors.value[i]];
}

const intervalTimer = setInterval(() => {
    if (timer.value == 0) {
        clearInterval(intervalTimer)
        request.isWin = false
        endGame.value = true
    } else {
        timer.value -= 1
    }
}, 1000);

const handleRestart = () => {
    location.reload()
}

let counstIndexColor = ref(0)
for (let i = randomLevel.colors.length + randomLevel.emptyTubes; i > 0; i--) {
    if (0 < i - randomLevel.emptyTubes) {
        Pipes.value.unshift({ id: i, scopes: [colors.value.slice(counstIndexColor.value, counstIndexColor.value + 4)] })
        counstIndexColor.value += 4
    } else {
        Pipes.value.unshift({ id: i, scopes: [[null, null, null, null]] })
    }
}
console.log(randomLevel);
console.log(Pipes.value);

const clickPipes = (id) => {
    if(pipeClick.click){
        pipeClick.click = false
        console.log(Pipes.value[id-1].scopes);
        
    }else{
        pipeClick.id = id
        pipeClick.click = true
    }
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
        <main>
            <div class="pipe" v-for="value in Pipes" @click="clickPipes(value.id)" :style="{transform: pipeClick.id == value.id && pipeClick.click ? 'scale(1.1)' : 'scale(1)'}">
                <span class="ball" :style="{ backgroundColor: value.scopes[0][0] }"></span>
                <span class="ball" :style="{ backgroundColor: value.scopes[0][1] }"></span>
                <span class="ball" :style="{ backgroundColor: value.scopes[0][2] }"></span>
                <span class="ball" :style="{ backgroundColor: value.scopes[0][3] }"></span>
            </div>
        </main>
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

main {
    max-width: 1000px;
    height: 100%;
    padding: 50px;
    display: flex;
    justify-content: center;
    gap: 50px;
    flex-wrap: wrap;
    margin: 70px auto;
}

.pipe {
    width: 75px;
    height: 300px;
    background-color: #000;
    border-radius: 0 0 1000px 1000px;
    border-top: 3px solid gray;
    border-left: 0.1px solid gray;
    border-right: 0.1px solid gray;
    border-bottom: 0.1px solid gray;
    display: flex;
    flex-direction: column;
    gap: 10px;
    justify-content: center;
    align-items: center;
}

.ball {
    width: 60px;
    height: 60px;
    border-radius: 100%;
}
</style>