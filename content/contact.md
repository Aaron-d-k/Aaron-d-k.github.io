---
title: 'Hello'
draft: false
---

# Contact Me!

If you wish to get in touch, you can message me on discord, my username is <span id='discordid' class="contactid"><button id="discordbutton">Click me!</button></span>

Or you can simply email me at <span id='emailid' class="contactid"><button id="emailbutton">Click me!</button></span>

I would love to talk! 

<script>

const dbut = document.getElementById("discordbutton")
const did = document.getElementById("discordid")

dbut.addEventListener("click",() => {
    did.innerHTML = "muse".replace("use","ystical") + 3*5;
})

const ebut = document.getElementById("emailbutton")
const eid = document.getElementById("emailid")

ebut.addEventListener("click",() => {
    eid.innerHTML = "contact.smi<!-- lmao whose reading this? hello to you my dear fellow --!>nold.otj6@passinbox.com".replace("nold.otj","tten35");
})

</script>