**Input support for Teknoparrot is now deprecated, as they added their own internal RawInput handling for multiples devices.**

**DemulShooter can still be used to get game outputs without messing with Teknoparrot inputs by using the `-noinput` option :**  
`DemulShooter.exe -target=lindbergh -rom=hotd4 -noinput` 
<br>  
 

## For Linux Loader:  
Download the loader from [Github](https://github.com/lindbergh-loader/linuxloader) and install your games.  
For controls, setup generic control keys (Service, Coin, Start, etc..) within the mulator config file, DemulShooter will handle the gun inputs (axis, buttons).  
`LinuxLoader.exe` is now the default target DemulShooter will look after to hook to.  
<br>
Add the `-noinput` option in DemulShooter command to keep the loader input system untouched, and only fetch outputs with DemulShooter. 

## For TeknoParrot:  
Same as above, except that the following option has to be added in DemulShooter command : `-pname=BudgieLoader.exe`
