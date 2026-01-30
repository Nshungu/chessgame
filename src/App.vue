<template>
  <div class="app">

    <!-- Sidebar -->
    <aside class="sidebar">
      <h2>GLORY ACADEMY</h2>

      <button class="active">Active Game</button>
      <button>Post-Match</button>
      <button>Puzzles</button>
      <button>Friends</button>

      <div class="bottom">
        <button class="danger">Resign</button>
      </div>
    </aside>

    <!-- Main Area -->
    <main class="game">
      <h3>L3 SOD MULTIPLAYER GAME</h3>
      <p>Player 1 vs Player 2</p>

      <!-- Chess Board -->
      <div class="board">
        <div v-for="n in 64" :key="n"
             :class="['square', (Math.floor((n-1)/8) + n) % 2 === 0 ? 'light' : 'dark']">
        </div>
      </div>

      <div class="status">
        <span>Turn: White</span>
        <span class="timer">05:42</span>
      </div>
    </main>

  </div>
</template>

<script>
export default {}
</script>
