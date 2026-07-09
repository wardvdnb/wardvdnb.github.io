---
layout: game
title: Game 1
head-extra:
  - unity-head.html
unity_json: "Game 1 - Unity.json"
---

<div class="container-md">
    <h3>Instructions:</h3>
    <ul class="text-left d-inline-block mb-4">
      <li>Move the left car with the arrow buttons on your keyboard</li>
      <li>Move the right car with the z-q-s-d keys (azerty keyboard)</li>
      <li>Use Spacebar to switch perspective</li>
    </ul>
    <div class="unity-wrapper">
      <div id="gameContainer" style="width: 960px; height: 600px"></div>
      <div class="footer mt-3">
        <div class="webgl-logo"></div>
        <div class="fullscreen" onclick="gameInstance.SetFullscreen(1)"></div>
      </div>
    </div>
</div>
