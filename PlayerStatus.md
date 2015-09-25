meta.xml
`
<meta>
   <script src="server.lua" type="server" />
   <script src="client.lua" type="client" />
</meta>
`

client side
`
function outputClick(mouseButton,buttonState,player)
		local screenW, screenH = guiGetScreenSize()
        local money = getPlayerMoney(localPlayer)
	    local plrName = getPlayerName(localPlayer)
	    local weaponType = getPedWeapon(localPlayer)
	    local playerHealth = getElementHealth(localPlayer)
		dxDrawLine(559 - 1, 254 - 1, 559 - 1, 515, tocolor(99, 99, 99, 255), 1, false)
        dxDrawLine(801, 254 - 1, 559 - 1, 254 - 1, tocolor(99, 99, 99, 255), 1, false)
        dxDrawLine(559 - 1, 515, 801, 515, tocolor(99, 99, 99, 255), 1, false)
        dxDrawLine(801, 515, 801, 254 - 1, tocolor(99, 99, 99, 255), 1, false)
        dxDrawRectangle((screenW - 242) / 2, (screenH - 261) / 2, 242, 261, tocolor(190, 190, 190, 255), false)
        dxDrawLine(559 - 1, 253 - 1, 559 - 1, 312, tocolor(62, 62, 62, 255), 1, false)
        dxDrawLine(801, 253 - 1, 559 - 1, 253 - 1, tocolor(62, 62, 62, 255), 1, false)
        dxDrawLine(559 - 1, 312, 801, 312, tocolor(62, 62, 62, 255), 1, false)
        dxDrawLine(801, 312, 801, 253 - 1, tocolor(62, 62, 62, 255), 1, false)
        dxDrawRectangle(559, 253, 242, 59, tocolor(255, 255, 255, 255), false)
        dxDrawText(plrName, 641, 264, 883, 317, tocolor(69, 69, 69, 255), 2.00, "default", "left", "top", false, false, false, false, false)
        dxDrawText("Money: "..money, 573, 336, 815, 389, tocolor(69, 69, 69, 255), 1.30, "default", "left", "top", false, false, false, false, false)
        dxDrawText("Health: "..playerHealth, 573, 379, 815, 432, tocolor(69, 69, 69, 255), 1.30, "default", "left", "top", false, false, false, false, false)
        dxDrawText("Weapon: "..weaponType, 573, 432, 815, 485, tocolor(69, 69, 69, 255), 1.30, "default", "left", "top", false, false, false, false, false)
        dxDrawText("Press 'H' to Hide/Release !", 588, 463, 708, 502, tocolor(69, 69, 69, 255), 1.30, "default", "left", "top", false, false, false, false, false)
end
addEvent( "onClick", true )
addEventHandler( "onClick",resourceRoot, outputClick )

function frozen()
    setPedFrozen(localPlayer, false)
    removeEventHandler( "onClientRender",root, outputClick)
end
bindKey( "H", "down", frozen )

function frozen1()
    setPedFrozen(localPlayer, true)
    addEventHandler( "onClientRender",root, outputClick )
end	
addEventHandler( "onClick",resourceRoot, frozen1)
`
server side
`
function outputCommand(mouseButton,buttonState,source,player)
   triggerClientEvent ( "onClick", resourceRoot )
end
addEventHandler("onPlayerClick",getRootElement(),outputCommand)
`