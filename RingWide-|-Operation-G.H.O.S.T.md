## Operation G.H.O.S.T
Last JConfig version tested : _**OperationG.H.O.S.T_2020_01_09**_  

### Usage :

1. Unpack the game and Jconfig files, and run the `JconfigOG.exe`

2. Set your Start, Service, and other buttons as needed in Jconfig.  
DemulShooter will handle Axis and gameplay buttons so you can leave them empty.  

3. Go to JConfig `Settings` and make sure `Mouse Active` is unchecked.  
This does not prevent DemulShooter to work but if the mouse is active it will stay captured in the window and it may be disturbing later if some kind of wrapping/full-screen program is created.  
This is my preference but it’s optionnal...

4. Still in JConfig `Settings`, make sure `JVS emulation` is checked.  

5. Open the `gs2.ini` file and change the following lines to :  
`EnableJvs=1`  
`EnableAMLib=0`    
`EnableInputDevices=0`  

6. Run DemulShooter for this system:  
`DemulShooter.exe -target=ringwide -rom=og`  

5. Just play the game, no calibration is needed.

### Controls :
<table>
  <tr>
    <td colspan="4" align="center"><b>RingWide Controls</b>
  </tr>  
  <tr>
    <td align="center"><b>ROM</b></td>
    <td align="center"><b>LEFT CLIK</b></td>
    <td align="center"><b>MIDDLE CLICK</b></td>
    <td align="center"><b>RIGHT CLICK</b></td>
  </tr>     
  <tr>
    <td>og</td>
    <td align="center">Trigger</td>
    <td align="center">Change Weapon</td>
    <td align="center">Action & Reload</td>    
  </tr>  
 <tr>
</table>

### Misc. Notes :

* You can sassign a separate key for the ACTION command in DemulShooter_GUI

* Operation G.H.O.S.T is working without JConfig. Just open the `gs2.ini` file and change the following lines to :  
`EnableJvs=0`  
`EnableAMLib=0`  
`EnableLedBoard=0`  
`EnableInputDevices=1`  

You can then run the game (the original `gs2.exe`) as a standalone, without the need of JConfig. 

* Be aware that without JVS emulation enabled, the game won't activate outputs (Recoil, etc...)*  
     
Operation G.H.O.S.T original keys control are :  

|Keyboard Key(s)|Action     |
|---------------|-----------| 
|CTRL+F1        | Coin      |
|ENTER          | Start P1  |
|NumPad [+]     | Start P2  |
|Y              | Service   |