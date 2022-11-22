### **Global**
Simply put, `SS_PointerManager` is an actor that can be dropped in the scene that will globally modify the rules of any PAI HUD that gets activated, you do not need to set this for clarity but if you want to directly alter something specific this is useful without the need of extending a class to alter their `defaultproperties`.

This is first thing checked whenever ANY HUD extending `SS_HUDPAI_Base` gets activated.

```uc
function OnOpenHUD(HUD H, optional String command)
{
    Super.OnOpenHUD(H, command);
    AdjustToGlobal();
    ControlChangeWatchDog(H);
    if(bCustomMouse || bGamepad) SetCustomMouse(H, true);
    PointerPosition = IsGamePad(H) ? vect2d(0.5f, 0.5f) : vect2d(0.0f, 0.0f);
}

function bool AdjustToGlobal()
{
    Global_PointManager = GetGlobalManager();
    if(Global_PointManager == None) return false;

    Greyscaled = Global_PointManager.DesaturateMouse;
    MouseColor = Global_PointManager.MouseColor;
    MouseClickColor = Global_PointManager.MouseClickColor;
    GamePadSpeedMultipier = Global_PointManager.GamePadSpeedMultipier; 
    CustomMousePositionOffset = Global_PointManager.CustomMousePositionOffset;
    return true;
}
```

### **Local**
Using `SS_SeqAct_ModifyInteractHUD`(Kismet name: `Modify Interact HUD`) you can modify the HUD temporarly for the currently run one by referencing the player that has a PAI HUD running in their HUD list, you can directly modify a lot of the content similarly to the Global variation.
