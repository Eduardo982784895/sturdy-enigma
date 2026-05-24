# sturdy-enigma
c=0 onmousedown=e=>{ if(e.button==2&amp;&amp;event.shiftKey&amp;&amp;!c){ c=1 p=pick(["diamond","apple","iron_ingot"]) ModAPI.player.sendChatMessage("/give @p "+p) setTimeout(()=>c=0,3e4) }}
