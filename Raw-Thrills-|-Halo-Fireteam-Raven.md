Input support is part of DemulShooter and will allow control of gun buttons (Trigger, Grenade, Reload) for people having devices not working with the genuine loader config file.  
For people having lighguns and beeing able to fully control the game with the Halo-Loader64 input system, I4d highly recommend to stick to the original input system and deactivate inputs hack with DemulShooter by adding the `-noinput` option in the command line.

## Usage with Linux-Loader (default target forDemulShooter) : 
1. In the loader `controls.ini` file, set Service, Test, ExitGame, Coin ans Start buttons
  
2. Run the game with linuxloader

3. Run DemulShooter like this:  
`DemulShooterX64.exe -target=rawthrill -rom=halo` 


***


## Usage with TeknoParrot: (UNTESTED !)
1. Set Service, Test, ExitGame, Coin ans Start buttons in TeknoParrot GUI

2. Run the game with Teknoparrot  

3. Run DemulShooter like this:  
`DemulShooterX64.exe -target=rawthrill -rom=halo -pname=BudgieLoader_x64.exe`

## Misc. Notes :
* To remove reticle and laser sight, use the `-nocrosshair` option in DemulShooter command line.