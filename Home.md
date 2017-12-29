# Bienvenido!

## Que es ProxyListFormat?
Es un script básico cuya funcion es:
* Leer un lista de proxys con el formato [ip]:[puerto]
* Devolver en la salida una lista de proxys con el formato: [tipo] [ip] [puerto]

## Como se usa?
Se ejecuta con 2 argumentos de la siguiente manera:
* python ProxyListFormat.py /ruta/del/archivo.txt tipo

El tipo hace referencia al  tipo de proxy:
* http
* https
* socks4
* socks5
* etc...

La ejecución devuelve la lista de proxys pasadas en el archivo (uno por linea, con el formato indicado*) en el formato aceptado por proxychains en su configuración.

*Es el formato en que los podemos obtener de proxydb.

** Al usar proxydb recordar filtrar por tipo de proxy.





