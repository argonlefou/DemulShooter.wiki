Troubleshooter2 is supporting 1.0 version of the emulator.   
I decided to support on my side the latest build available, which is 1.1a.  
There are 2 .exe available for it: one for single cpu and the other for multi cpu computers. Both are supported as long as you set the correct option in DemulShooter command line parameter.  
You don't have to change anything about your controls in Model2 settings.  

### Usage :

1. Download and unzip latest version ([http://nebula.emulatronia.com/downloadgw.php?get=m2emulator.zip](http://nebula.emulatronia.com/downloadgw.php?get=m2emulator.zip))

2. Edit the file `EMULATOR.INI` to change :  
`UseRawInput=0`  
to:  
`UseRawInput=1`  

3. If you want to display genuine emulator crosshair, change :  
`DrawCross=0`  
to:  
`DrawCross=1`  

4. If you don’t want any crosshair OR if you want to use custom crosshairs installed with LUA scripts (see [Configuration wiki page](./Configuration)) just set `DrawCross=0`

5. Run DemulShooter for your model2 exe and the wanted rom. For example :  
`DemulShooter.exe -target=model2m -rom=bel`

6. Run corresponding Model2 and start a game (or use command line to run Model2 with the game directly)

7. The first time you run a game, go to SERVICE/TEST menu and perform guns calibration.

### Controls :

<table>
  <tr>
    <td colspan="4" align="center"><b>Model2 Controls</b>
  </tr>  
  <tr>
    <td align="center"><b>ROM</b></td>
    <td align="center"><b>LEFT CLIK</b></td>
    <td align="center"><b>MIDDLE CLICK</b></td>
    <td align="center"><b>RIGHT CLICK</b></td>
  </tr>  
  <tr>
    <td>bel</td>
    <td align="center">Trigger</td>
    <td align="center">Grenade</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>gunblade</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>
  <tr>
    <td>hotd</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>rchase2</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>vcop</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>vcop2</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
</table>

### Misc. Notes :

* Everygame is based on LeftCLick = Fire, RightClick = Reload. Except for Behind Enemy Lines for which secondary click is a grenade : I made it launch by a MiddleClick, so that it can be used aiming at a target on-screen (as right-click usually is firing out of screen borders)
* If guns are not recognized and/or stay in a corner of the screen without moving, try to edit model2's `EMULATOR.INI` file to change `RawDevP1` and `RawDevP1` parameters to some random numbers not beeing 0 or 1 (8 and 9 usually do the trick)  
* DemulShooter 7.6 may be the best version to use for Model2. More recent build had changes that may work better for some model2 users but not a all for others