Any of the HUD classes such as `SS_HUDPAI_FP_Interact` and `SS_HUDPAI_WorldInteraction` should called through "OpenHUD" found in Kismet and the system should work as intended from this point, the mouse will appear on the player's screen and they can "click".

It is worth noting that "Set Camera Target" node in Kismet has great synergy with the system as you can essentially create point and click interaction for all your needs.

## `SS_HUDPAI_Base`
The main essential class that is running everything in the background, please note that this should never be directly opened through the "OpenHUD" in Kismet as this class is designed to be [abstract](https://en.wikipedia.org/wiki/Abstract_type) and should be instead extended from and use that extended class instead.

## `SS_HUDPAI_WorldInteraction`
A basic class meant to interact with the world through the camera, recommended to use "Set Camera Target" after opening the HUD, as it will keep the player in the middle screen which doesn't look good on paper.

## `SS_HUDPAI_FP_Interact`
A first person only HUD that runs ONLY when the player is in first person in two different conditions:
1) The player is zoomed to the max and went into first person mode, then the HUD will activate, going out will only "disable" it but it is still running in the background.
2) The player has `SS_CamMode_FirstPerson` which was added through a "Camera Mode" Kismet node, this camera mode makes the player permanently first person until removed through "Camera Mode".

```uc
function bool IsFirstPerson(HUD H)
{
    local Hat_PlayerCamera pc;
    local Hat_CamMode cm;

    if(Hat_PawnHiding(H.PlayerOwner.Pawn).IsFirstPerson()) return true;
    
    pc = Hat_PlayerCamera(Hat_PlayerController(H.PlayerOwner).PlayerCamera);
    foreach pc.CameraModes(cm) if(cm.IsA('SS_CamMode_FirstPerson')) return true;

    return false;
}
```
This HUD also automatically set `UseCrosshairMat` to true, which instead of using a mouse, will use a built in crosshair material that can be set with a new MaterialInterface, see the Crosshair section for more info, at the bottom.
