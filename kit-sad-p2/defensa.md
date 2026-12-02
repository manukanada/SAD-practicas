# Defensa · Variante 1
## Paso 1 · La avería
- Pruebas que se pusieron en rojo:
A5, A5b y A6, A6b
- Qué miré para encontrarla (orden y lo que vi):
Mire en el cortafuegos, busqué la regla y ví lo que faltaba, después modifique la regla.
- Qué estaba mal y por qué rompía esas pruebas:
Le faltaba el iifname y el oifname por lo que la regla no se permitia
a donde iba y de donde venía la solicitud.
- Cómo lo arreglé:
Añadí el iifname $DMZ que es de donde provenía y la $LAN que es a donde se dirige.
## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala):
iifname $VPN oifname $DMZ ip saddr $ENOLOGA ip daddr $TIENDA tcp dport 80 accept comment "Defensa"
- En qué tabla y cadena, y por qué ahí:
En la tabla de la bodega, en la cadena forward porque el mensaje viene por vpn 
y ya ha pasado el proceso de autorización del firewall que es en input.
- Lo que sale en la comprobación:
asir@INF1-01:~/SAD/SAD-practicas/kit-sad-p2$ ./lab.sh enologa
root@enologa:/# curl -s --max-time 3 http://172.16.20.10:80
Tienda online de Bodegas Atlantico · producto 
root@enologa:/# 
- Pruebas del comprobador que cambian, y por qué:
He añadido una regla para que la Enologa a través de la VPN pueda entrar a la tienda
unicamente mediante el puerto 80.