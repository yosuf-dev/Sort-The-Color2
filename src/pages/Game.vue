<script setup>
import { reactive, ref, onUnmounted } from 'vue'
import levelsJson from '../jsons/levels.json'
import { useRouter } from 'vue-router'

let username = localStorage.getItem("userName")
let randomLevel = levelsJson.levels[Math.floor(Math.random() * levelsJson.levels.length)]
let endGame = ref(false)
let score = ref([1000, false])
let Pipes = ref([])
let colors = ref([])
let date = new Date()
let moves = ref(0)
let endGameScopes = ref([])
const loadingRef = ref(false)
const isSubmitted = ref(false)

let pipeClick = reactive({
    id: null,
    click: false
})

let timer = ref(randomLevel.timeLimit)
let router = useRouter()

let request = reactive({
    playerName: username,
    levelId: randomLevel.id,
    levelTitle: randomLevel.title,
    score: score.value,
    moves: moves.value,
    timeSpent: timer.value,
    isWin: false,
    createdAt: date.toISOString()
})

// ساخت رنگ‌ها
for (let color of randomLevel.colors) {
    let counstColors = 0

    while (counstColors < 4) {
        colors.value.push(color)
        counstColors++
    }
}

// مخلوط کردن رنگ‌ها
for (let i = colors.value.length - 1; i > 0; i--) {
    let j = Math.floor(Math.random() * (i + 1))
        ;[colors.value[i], colors.value[j]] = [colors.value[j], colors.value[i]]
}

// تایمر
const intervalTimer = setInterval(() => {
    if (timer.value == 0) {
        clearInterval(intervalTimer)
        request.isWin = false
        endGame.value = true
    } else if (endGame.value == true) {
        clearInterval(intervalTimer)
    } else {
        timer.value -= 1
    }
}, 1000)

onUnmounted(() => {
    clearInterval(intervalTimer)
})

// شروع مجدد
const handleRestart = () => {
    location.reload()
}

// ساخت لوله‌ها
let counstIndexColor = 0

for (let i = randomLevel.colors.length + randomLevel.emptyTubes; i > 0; i--) {
    if (0 < i - randomLevel.emptyTubes) {
        Pipes.value.unshift({
            id: i,
            scopes: [
                colors.value.slice(
                    counstIndexColor,
                    counstIndexColor + 4
                )
            ]
        })

        counstIndexColor += 4
    } else {
        Pipes.value.unshift({
            id: i,
            scopes: [[null, null, null, null]]
        })
    }
}

const sendingInformation = async () => {
    loadingRef.value = true

    try {
        request.score = [...score.value]
        request.moves = moves.value
        request.timeSpent = randomLevel.timeLimit - timer.value

        const response = await fetch(
            "https://jsonplaceholder.typicode.com/posts",
            {
                method: "POST",
                headers: {
                    "Content-Type": "application/json"
                },
                body: JSON.stringify(request)
            }
        )

        if (!response.ok) {
            throw new Error(`HTTP Error: ${response.status}`)
        }

        const data = await response.json()

        return data

    } catch (error) {
        console.error(error)
        throw error

    } finally {
        loadingRef.value = false
    }
}

const clickPipes = async (id) => {

    if (endGame.value || isSubmitted.value) return

    if (pipeClick.click) {

        if (
            Pipes.value[id - 1].scopes[0][0] == null &&
            Pipes.value[pipeClick.id - 1].scopes[0][3] != null &&
            pipeClick.id != id
        ) {

            for (let key in Pipes.value[pipeClick.id - 1].scopes[0]) {

                if (Pipes.value[pipeClick.id - 1].scopes[0][key] != null) {

                    if (Pipes.value[id - 1].scopes[0][3] == null) {

                        Pipes.value[id - 1].scopes[0][3] =
                            Pipes.value[pipeClick.id - 1].scopes[0][key]

                        Pipes.value[pipeClick.id - 1].scopes[0][key] = null

                        score.value[0] -= 5
                        score.value[1] = true

                    } else {

                        for (const j in Pipes.value[id - 1].scopes[0]) {

                            if (
                                Pipes.value[id - 1].scopes[0][j] != null &&
                                Pipes.value[id - 1].scopes[0][j] ==
                                Pipes.value[pipeClick.id - 1].scopes[0][key]
                            ) {

                                Pipes.value[id - 1].scopes[0][j - 1] =
                                    Pipes.value[pipeClick.id - 1].scopes[0][key]

                                Pipes.value[pipeClick.id - 1].scopes[0][key] = null

                                score.value[0] -= 5
                                score.value[1] = true
                                moves.value += 1

                                break
                            }
                        }
                    }

                    break
                }
            }

            if (score.value[1] == true) {
                score.value[1] = false
            } else {
                score.value[0] -= 10
                moves.value += 1
            }
        }

        pipeClick.click = false

        for (const key in Pipes.value) {

            let colorPipeFinish = Pipes.value[key].scopes[0][0]

            if (
                colorPipeFinish == Pipes.value[key].scopes[0][1] &&
                colorPipeFinish == Pipes.value[key].scopes[0][2] &&
                colorPipeFinish == Pipes.value[key].scopes[0][3]
            ) {
                endGameScopes.value.push(true)
            } else {
                endGameScopes.value.push(false)
            }
        }

        if (endGameScopes.value.every(value => value === true)) {
            endGame.value = true
            request.isWin = true
        } else {
            endGameScopes.value = []
        }

    } else {
        pipeClick.id = id
        pipeClick.click = true
    }

    if (score.value[0] < 0) {
        endGame.value = true
        request.isWin = false
    }

    if (endGame.value && !isSubmitted.value) {

        isSubmitted.value = true

        try {
            await sendingInformation()
            router.push({
                path: '/result',
                query: {
                    ...request
                }
            })
        } catch (error) {

            isSubmitted.value = false
            window.alert("ارسال اطلاعات ناموفق بود!")
            router.push({
                path: '/result',
                query: {
                    ...request
                }
            })
        }

    }
}
</script>

<template>
    <div class="container">
        <header>
            <button @click="handleRestart">restart</button>
            <span class="score">score: {{ score[0] }}</span>
            <h2>{{ randomLevel.title }}</h2>
            <span class="time">time: {{ timer }}s</span>
            <span class="name">name: {{ username }}</span>
        </header>

        <main>
            <div class="pipe" v-for="value in Pipes" :key="value.id" @click="clickPipes(value.id)" :style="{
                transform:
                    pipeClick.id == value.id && pipeClick.click
                        ? 'scale(var(--pipe-scale-selected))'
                        : 'scale(var(--pipe-scale))'
            }">
                <span class="ball" :style="{ backgroundColor: value.scopes[0][0] }"></span>

                <span class="ball" :style="{ backgroundColor: value.scopes[0][1] }"></span>

                <span class="ball" :style="{ backgroundColor: value.scopes[0][2] }"></span>

                <span class="ball" :style="{ backgroundColor: value.scopes[0][3] }"></span>
            </div>
        </main>
    </div>

    <div class="loading" v-show="loadingRef">
        <h1>loading...</h1>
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
    z-index: 999;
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
    --pipe-scale-selected: 1.1;
    --pipe-scale: 1;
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

.loading {
    display: flex;
    justify-content: center;
    align-items: center;
    position: absolute;
    inset: 0;
    z-index: 1999;
    background-color: #fff;
}

@media screen and (max-width: 600px) {
    .pipe {
        width: 55px;
        height: 220px;
        gap: 7px;
    }

    .ball {
        width: 44px;
        height: 44px;
    }
}
</style>
