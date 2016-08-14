Node JS

To get proxy for node package manger npm 

`npm config list`

To set proxy
```
npm config set proxy http://proxy.company.com:8080
npm config set https-proxy http://proxy.company.com:8080
```
Pasted from <https://jjasonclark.com/how-to-setup-node-behind-web-proxy> 

To un-set proxy
```
npm config delete https-proxy 
npm config delete proxy
```
Pasted from <http://digitaldrummerj.me/proxy-configurations/> 

npm config set proxy null
npm config set https-proxy null

Pasted from <http://stackoverflow.com/questions/21228995/how-to-clear-https-proxy-setting-of-npm> 

