now, if you want to your character fly like Plushie, use this script (PUT THE SCRIPT IN A SONG  assets/data/your-song  or mods/data/your-song)


SCRIPT:

function onUpdate(elapsed)

  if curStep >= 0 then

    songPos = getSongPosition()

    local currentBeat = (songPos/1000)*(bpm/80)

    doTweenY(dadTweenY, 'dad', 300-110*math.sin((currentBeat*0.25)*math.pi),0.001)

  end

end


REMEMBER THIS NAME THE SCRIPT LIKE: script.lua

now, put the script on the song.