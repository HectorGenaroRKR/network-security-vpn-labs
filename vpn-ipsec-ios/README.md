# VPN IPsec en IOS
## 1- Creación de la topología y asignación de direccionamiento, junto con las rutas requeridas para asegurar la conectividad de toda la red.

<p align="center">
  <img src="./topology.png" alt="Topología VPN IPsec" width="700">
</p>

**Enrutamiento**\
Una VPN IPsec no reemplaza al enrutamiento sino que depende de él, para que dos routers puedan negociar un túnel IPsec, primero deben saber cómo llegar a la IP pública o WAN del extremo remoto (```10.10.30.0 ↔ 10.10.30.1```).

**Activación de políticas**\
En una VPN basada en políticas, el router primero consulta su tabla de enrutamiento para decidir por qué interfaz sale el tráfico hacia la red destino (En ```MX-TOL-RTR01``` se llega a ```10.10.20.0/24 por gigabitEthernet0/0```).
Solo después de confirmar que la ruta existe y apunta a esa interfaz, el crypto map intercepta los paquetes que coinciden con la ACL (``100``) para cifrarlos. Si no existe la ruta estática, el router descartará los paquetes antes de intentar levantar el túnel.


### MX-TOL-RTR01
```bash
configure terminal
hostname MX-TOL-RTR01
interface gigabitEthernet0/0
  ip address 10.10.30.0 255.255.255.254
  no shutdown
  exit
interface gigabitEthernet1/0
  ip address 10.10.10.1 255.255.255.0
  no shutdown
  exit
ip route 10.10.20.0 255.255.255.0 10.10.30.1
end
write
```

### MX-TOL-RTR02
```bash
configure terminal
hostname MX-TOL-RTR02
interface gigabitEthernet0/0
  ip address 10.10.30.1 255.255.255.254
  no shutdown
  exit
interface gigabitEthernet1/0
  ip address 10.10.20.1 255.255.255.0
  no shutdown
  exit
ip route 10.10.10.0 255.255.255.0 10.10.30.0
end
write
```

### PC1
```bash
ip 10.10.10.2 255.255.255.0 10.10.10.1 
save config
```

### PC2
```bash
ip 10.10.10.3 255.255.255.0 10.10.10.1 
save config
```

### PC3
```bash
ip 10.10.10.4 255.255.255.0 10.10.10.1 
save config
```

### PC4
```bash
ip 10.10.20.2 255.255.255.0 10.10.20.1 
save config
```

### PC5
```bash
ip 10.10.20.3 255.255.255.0 10.10.20.1 
save config
```

### PC6
```bash
ip 10.10.20.4 255.255.255.0 10.10.20.1 
save config
``` 

## 2- Realización de pruebas de conectividad entre las VPCs usando como *gateway* a ```MX-TOL-RTR01``` y ```MX-TOL-RTR02```, respectivamente.

**Establecimiento de** ***baseline***\
Antes de levantar el túnel VPN se confirma que las interfaces están enviando y recibiendo paquetes, que el *gateway* en las VPCs es correcto y que las rutas estáticas permiten el enrutamiento bidireccional sin pérdidas.

Además, si después de aplicar la VPN el tráfico entre redes deja de responder, esta prueba garantiza que el problema no está en el direccionamiento ni en el enrutamiento, sino en la negociación IPsec (claves, ACLs, algoritmos o peers).

### PC1
```bash
PC1> ping 10.10.20.2

84 bytes from 10.10.20.2 icmp_seq=1 ttl=62 time=49.976 ms
84 bytes from 10.10.20.2 icmp_seq=2 ttl=62 time=23.501 ms
84 bytes from 10.10.20.2 icmp_seq=3 ttl=62 time=31.621 ms
84 bytes from 10.10.20.2 icmp_seq=4 ttl=62 time=25.443 ms
84 bytes from 10.10.20.2 icmp_seq=5 ttl=62 time=32.409 ms

PC1> ping 10.10.20.3

84 bytes from 10.10.20.3 icmp_seq=1 ttl=62 time=35.940 ms
84 bytes from 10.10.20.3 icmp_seq=2 ttl=62 time=24.926 ms
84 bytes from 10.10.20.3 icmp_seq=3 ttl=62 time=32.568 ms
84 bytes from 10.10.20.3 icmp_seq=4 ttl=62 time=37.999 ms
84 bytes from 10.10.20.3 icmp_seq=5 ttl=62 time=24.439 ms

PC1> ping 10.10.20.4

84 bytes from 10.10.20.4 icmp_seq=1 ttl=62 time=40.882 ms
84 bytes from 10.10.20.4 icmp_seq=2 ttl=62 time=36.525 ms
84 bytes from 10.10.20.4 icmp_seq=3 ttl=62 time=38.748 ms
84 bytes from 10.10.20.4 icmp_seq=4 ttl=62 time=49.277 ms
84 bytes from 10.10.20.4 icmp_seq=5 ttl=62 time=39.503 ms

PC1>
```

### PC4
```bash
PC4> ping 10.10.10.2

84 bytes from 10.10.10.2 icmp_seq=1 ttl=62 time=41.371 ms
84 bytes from 10.10.10.2 icmp_seq=2 ttl=62 time=40.987 ms
84 bytes from 10.10.10.2 icmp_seq=3 ttl=62 time=35.557 ms
84 bytes from 10.10.10.2 icmp_seq=4 ttl=62 time=34.524 ms
84 bytes from 10.10.10.2 icmp_seq=5 ttl=62 time=40.337 ms

PC4> ping 10.10.10.3

84 bytes from 10.10.10.3 icmp_seq=1 ttl=62 time=43.381 ms
84 bytes from 10.10.10.3 icmp_seq=2 ttl=62 time=40.937 ms
84 bytes from 10.10.10.3 icmp_seq=3 ttl=62 time=36.397 ms
84 bytes from 10.10.10.3 icmp_seq=4 ttl=62 time=22.686 ms
84 bytes from 10.10.10.3 icmp_seq=5 ttl=62 time=33.288 ms

PC4> ping 10.10.10.4

84 bytes from 10.10.10.4 icmp_seq=1 ttl=62 time=37.534 ms
84 bytes from 10.10.10.4 icmp_seq=2 ttl=62 time=37.865 ms
84 bytes from 10.10.10.4 icmp_seq=3 ttl=62 time=36.655 ms
84 bytes from 10.10.10.4 icmp_seq=4 ttl=62 time=37.489 ms
84 bytes from 10.10.10.4 icmp_seq=5 ttl=62 time=32.440 ms

PC4>

``` 

## 3- Configuración de VPN L2L basada en políticas cumpliendo con las siguientes características:

- **Fase 1**: 
  Cifrado: 3des 
  Integridad: md5 
  DH Group: 2 
- **Fase 2**: 
  Cifrado: 3des 
  Integridad: md5 
- **Dominios de cifrado**: 
  10.10.10.2 ←→ 10.10.20.2 
  10.10.10.2 ←→ 10.10.20.4 
- **PSK**: ThisIsThePassword285

El túnel se separa en dos fases (IKE + IPsec).\
**Fase 1**\
La Fase 1 construye un canal seguro para autenticar a los routers y negociar claves sin exponerlas.\
**Fase 2**\
La Fase 2 utiliza el canal previo para acordar los parámetros de cifrado de los paquetes de datos.

Se requiere simetría entre los extremos, por lo que ambos routers deben coincidir exactamente en algoritmos (```3DES, MD5, DH2```), clave PSK y dominios de cifrado invertidos (en ```MX-TOL-RTR01``` origen 10.10.10.2 → destino 10.10.20.2; en ```MX-TOL-RTR02``` origen 10.10.20.2 → destino 10.10.10.2).
> [!IMPORTANT]
> Si un solo parámetro difiere, la negociación fallará.

**Tráfico interesante**\
Al ser una VPN basada en políticas, no todo el tráfico entre redes se cifra. Solo los paquetes que coinciden con la ACL (```access-list 100```) activan el túnel.
El tráfico entre otros equipos (por ejemplo, PC2 o PC3) sigue viajando en texto plano utilizando las rutas estáticas o dinámicas aprendidas.

**Ubicación**\
El crypto map se aplica en la interfaz WAN porque es el punto de salida hacia el exterior donde el router evalúa los paquetes ya enrutados antes de enviarlos hacia el peer remoto.


### MX-TOL-RTR01
```bash
configure terminal
! FASE 1
crypto isakmp policy 10
  authentication pre-share
  encryption 3des
  hash md5
  group 2
  exit
crypto isakmp key 0 ThisIsThePassword285 address 10.10.30.1

!FASE 2
crypto ipsec transform-set TRANSFORM-SET esp-3des ah-md5-hmac
  exit

! DEFINICION DE POLITICAS
access-list 100 permit ip 10.10.10.2 0.0.0.0 10.10.20.2 0.0.0.0
access-list 100 permit ip 10.10.10.2 0.0.0.0 10.10.20.4 0.0.0.0

! CREACION DEL CRYPTO MAP
crypto map VPNMAP 10 ipsec-isakmp
  set peer 10.10.30.1
  set transform-set TRANSFORM-SET
  match address 100
  exit
interface gigabitEthernet0/0
  crypto map VPNMAP
end
write
```


### MX-TOL-RTR02

```bash
configure terminal
crypto isakmp policy 10
  authentication pre-share
  encryption 3des
  hash md5
  group 2
  exit
crypto isakmp key 0 ThisIsThePassword285 address 10.10.30.0

crypto ipsec transform-set TRANSFORM-SET esp-3des ah-md5-hmac
  exit

access-list 100 permit ip 10.10.20.2 0.0.0.0 10.10.10.2 0.0.0.0
access-list 100 permit ip 10.10.20.4 0.0.0.0 10.10.10.2 0.0.0.0

crypto map VPNMAP 10 ipsec-isakmp
  set peer 10.10.30.0
  set transform-set TRANSFORM-SET
  match address 100
  exit
  interface gigabitEthernet0/0
  crypto map VPNMAP
end
write
```

## 4- Generación de tráfico en los dominios de cifrado para activación de la VPN.

Las VPN basadas en políticas negocian bajo demanda, a diferencia de una interfaz de túnel permanente (como GRE sobre IPsec o VTI), un crypto map permanece inactivo hasta que el router detecta un paquete que coincide con su ACL (```access-list 100```).
> [!NOTE]
>Si no se genera tráfico interesante [entre ```10.10.10.2``` y ```10.10.20.2``` (o ```10.10.20.4```)], los routers nunca inician la negociación.

Cuando llega el primer paquete **ICMP** de ```PC1``` a ```MX-TOL-RTR01```, el router identifica que debe ir cifrado, pero aún no existen asociaciones de seguridad (**SA**) activas. El router retiene o descarta ese primer paquete mientras ejecuta el intercambio de mensajes de **Fase 1 (IKE)** y **Fase 2 (IPsec)** con ```MX-TOL-RTR02``` (puerto UDP 500).
Una vez creadas las **SA** de **Fase 1** y **Fase 2**, los paquetes siguientes ya encuentran el túnel levantado por lo que son encapsulados y cifrados al instante, ```MX-TOL-RTR02``` los descifra y entrega a ```PC4```, y el tráfico de retorno sigue utilizando el túnel VPN.

> [!NOTE]
> Como en este paso solo se envió tráfico hacia ```10.10.20.2```, únicamente se activó el primer dominio de cifrado; el segundo dominio (```10.10.10.2``` ↔ ```10.10.20.4```) permanece en espera hasta que reciba su propio tráfico.

### PC 1
```bash
PC1> ping 10.10.20.2

10.10.20.2 icmp_seq=1 timeout
84 bytes from 10.10.20.2 icmp_seq=2 ttl=62 time=51.028 ms
84 bytes from 10.10.20.2 icmp_seq=3 ttl=62 time=36.585 ms
84 bytes from 10.10.20.2 icmp_seq=4 ttl=62 time=35.211 ms
84 bytes from 10.10.20.2 icmp_seq=5 ttl=62 time=38.938 ms

PC1>
```

## 5- Revisión de estado de la VPN con los comandos:
***show crypto isakmp sa***\

Verificación  del estado de la Fase 1 (IKE / ISAKMP), es decir, el canal seguro de administración que autentica a ambos routers y negocia las claves iniciales.

**Quick Mode Idle**\
```QM_IDLE``` indica que la negociación de Fase 1 finalizó con éxito y el túnel de control está listo y en espera para negociar o mantener sesiones de Fase 2. (Si apareciera MM_NO_STATE o MM_WAIT_MSG2, habría un fallo de autenticación, PSK o parámetros IKE).

```bash
MX-TOL-RTR01#show crypto isakmp sa
IPv4 Crypto ISAKMP SA
dst             src             state          conn-id status
10.10.30.1      10.10.30.0      QM_IDLE           1001 ACTIVE

IPv6 Crypto ISAKMP SA

MX-TOL-RTR01#
```

***show crypto ipsec sa peer*** ```<peer-IP>``` ***| in ident|caps***

Verificación del estado de la Fase 2 (IPsec) filtrando únicamente los dominios de cifrado (ident) y los contadores de paquetes (caps), para comprobar que los datos reales se están cifrando y descifrando.

```bash
MX-TOL-RTR01#show crypto ipsec sa peer 10.10.30.1 | in ident|caps
   local  ident (addr/mask/prot/port): (10.10.10.2/255.255.255.255/0/0)
   remote ident (addr/mask/prot/port): (10.10.20.2/255.255.255.255/0/0)
    #pkts encaps: 4, #pkts encrypt: 4, #pkts digest: 4
    #pkts decaps: 4, #pkts decrypt: 4, #pkts verify: 4
   local  ident (addr/mask/prot/port): (10.10.10.2/255.255.255.255/0/0)
   remote ident (addr/mask/prot/port): (10.10.20.4/255.255.255.255/0/0)
    #pkts encaps: 0, #pkts encrypt: 0, #pkts digest: 0
    #pkts decaps: 0, #pkts decrypt: 0, #pkts verify: 0
MX-TOL-RTR01#
```
> [!NOTE]
> Todos los contadores del tráfico interesante entre ```10.10.10.2``` ↔ ```10.10.20.4``` están en ```0``` porque aún no se ha enviado tráfico interesante entre ese par de direcciones.
> *El dominio está configurado, pero en espera*.

***show crypto session remote*** ```<peer-IP>```\

Se muestra un resumen unificado de la sesión VPN completa (Fase 1 + Fase 2) hacia el peer ```10.10.30.1``` para validar el estado general.

```bash
MX-TOL-RTR01#show crypto session remote 10.10.30.1
Crypto session current status

Interface: GigabitEthernet0/0
Session status: UP-ACTIVE
Peer: 10.10.30.1 port 500
  IKE SA: local 10.10.30.0/500 remote 10.10.30.1/500 Active
  IPSEC FLOW: permit ip host 10.10.10.2 host 10.10.20.2
        Active SAs: 4, origin: crypto map
  IPSEC FLOW: permit ip host 10.10.10.2 host 10.10.20.4
        Active SAs: 0, origin: crypto map

MX-TOL-RTR01#
```
