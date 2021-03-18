# Refresh/Load PATH on windows without restarting
On cmd prompt, type
> set PATH=C

Restart cmd window, type below to verify  
> echo %PATH%  

# XWindow issue on wsl2
- Get Ip address from 
cat /etc/resolv.conf
- export it to bash
export DISPLAY=$(grep nameserver /etc/resolv.conf | awk '{print $2}'):0.0
- Install vcxsrv (Done)
to complete please ref : https://medium.com/javarevisited/using-wsl-2-with-x-server-linux-on-windows-a372263533c3
https://www.shogan.co.uk/how-tos/wsl2-gui-x-server-using-vcxsrv/
https://medium.com/@japheth.yates/the-complete-wsl2-gui-setup-2582828f4577

