create a script.txt file, rename it to script.lua

in the script put this

function opponentNoteHit()
       health = getProperty('health')
    if getProperty('health') > 0.1 then
       setProperty('health', health- 0.02);
	end
end

and now put the script on a song