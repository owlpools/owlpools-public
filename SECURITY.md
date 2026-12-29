# OwlPools — Modelo de seguridad

Este documento describe el modelo de seguridad del producto en vivo
en [owlpools.com](https://owlpools.com). Es una descripción del
modelo: este repositorio escaparate no contiene código con el que
verificarlo. La comprobación práctica es el comportamiento de la
aplicación desplegada.

## Arquitectura

OwlPools es una aplicación **solo frontend**. No hay servidor backend,
ni servicio de custodia de wallets, ni almacenamiento en servidor de
datos o claves de usuarios.

- **La firma ocurre en la wallet del usuario.** Las claves privadas y
  las frases semilla nunca salen del navegador o de la extensión de
  wallet del usuario. La aplicación nunca las recibe, transmite ni
  almacena, y no existe componente en servidor que pudiera hacerlo.
- **Simular → verificar → firmar.** Cada transacción se compone en el
  navegador, se simula contra la red y se verifica antes de pedir la
  firma. Si la simulación falla, la firma es inalcanzable: el flujo
  se detiene y muestra el error al usuario.
- **Los errores se muestran, no se ocultan.** Un fallo de ejecución se
  traduce y se presenta en la interfaz; una simulación fallida nunca
  continúa en silencio hacia el envío.

## Secretos y configuración

- **Secretos solo por entorno.** Los endpoints RPC (incluidas sus
  claves), la dirección de tesorería y los parámetros de comisión se
  suministran exclusivamente mediante variables de entorno en el
  momento del despliegue. Ninguna clave RPC, dirección de tesorería
  ni clave privada aparece en este repositorio.
- **Las variables públicas del bundle son públicas por diseño.** En
  una aplicación solo frontend, las variables expuestas al navegador
  quedan incrustadas en el bundle y son, por tanto, visibles. Solo
  pueden contener valores seguros de exponer —claves de API con
  límite de uso y restricción por dominio en el proveedor—, nunca
  claves privadas, frases semilla ni credenciales con capacidad de
  custodia. En este grupo se encuentra la variable pública de
  tesorería (`NEXT_PUBLIC_TREASURY_PUBKEY`): cuando el despliegue la
  configura, su valor es público on-chain a través del bundle, sin
  que ello otorgue ninguna capacidad de firma. Este escaparate no
  reproduce su valor.
- **Los ficheros de entorno nunca se publican.** Ver `.gitignore`.
  Los ficheros reales de entorno existen solo en la máquina del
  mantenedor y en el almacén de secretos de la plataforma de
  despliegue.

## Comisiones

Las instrucciones de comisión se componen en una única capa de la
aplicación y son un **no-op cuando no hay tesorería configurada** por
variable de entorno. Ninguna comisión puede activarse en silencio
desde la interfaz, y ningún valor de comisión se fabrica: sin dato
fiable se muestra un estado honesto de no disponible.

El modelo vigente es el de la tabla de comisiones de
[`README.md`](README.md): 0,02 % en SOL en el rebalanceo y 1 % en
los tokens reclamados en el reclamo de comisiones. Nunca se ha
firmado una transacción real con cargo verificado en mainnet, por lo
que ningún cobro debe darse por realizado a día de hoy.

## Divulgación de vulnerabilidades

Informa de cualquier sospecha de vulnerabilidad **en privado** a
través del sistema de informes privados de vulnerabilidades de
GitHub para este repositorio:

**Repositorio → Security → Advisories → «Report a vulnerability»**

No abras una issue pública con los detalles: la divulgación privada
mantiene la información del posible fallo confidencial mientras se
prepara la corrección.

Al informar:

- No incluyas claves privadas reales, frases semilla ni credenciales
  activas.
- Describe el problema, el flujo afectado —pantalla, acción o ruta de
  transacción— y los pasos para reproducirlo.
- Cuando la reproducción requiera fondos, usa una wallet de prueba o
  una red de desarrollo.

No existe una dirección de correo de seguridad publicada para
OwlPools; el canal soportado es exclusivamente el de informes
privados de vulnerabilidades de GitHub indicado arriba.
