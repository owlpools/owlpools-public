# OwlPools

> **Panel de liquidez concentrada en Solana, no custodial y solo frontend.**
> En producción en [owlpools.com](https://owlpools.com).

OwlPools permite explorar pools y gestionar posiciones de liquidez
concentrada de **Orca Whirlpools, Raydium CLMM y Meteora DLMM** desde
una sola interfaz. No hay backend, no hay custodia y no hay programa
propio de Solana: todo ocurre en el navegador del usuario.

Este repositorio es un **escaparate público**. Su único objetivo es
explicar qué es el producto, cómo trata la seguridad y qué puede
verificar cualquier visitante en la aplicación en vivo. **El código
completo de OwlPools es privado y no está incluido aquí**: no hay
código fuente clonable, ni instrucciones para construir o desplegar
una copia del producto.

---

## Verlo en vivo

| Destino | Qué muestra |
| --- | --- |
| [owlpools.com](https://owlpools.com) — `/` | Dashboard con pools y posiciones reales on-chain |
| [owlpools.com/pools](https://owlpools.com/pools) | Listado de pools por protocolo |
| [owlpools.com/positions](https://owlpools.com/positions) | Posiciones del usuario conectado |

La comprobación del producto es la aplicación en vivo, no este
repositorio. Sin conectar una wallet se puede explorar el listado; las
acciones sobre posiciones requieren la wallet del propio usuario.

## Qué es

- **Agregador de liquidez concentrada.** Reúne pools y posiciones
  reales on-chain de los tres protocolos anteriores en una vista
  unificada, con soporte para Token-2022.
- **Ciclo de vida completo de la posición.** Las acciones disponibles
  son añadir liquidez, retirar liquidez, reclamar comisiones
  acumuladas y rebalancear la posición.
- **Datos honestos.** Lo que no puede obtenerse o calcularse de forma
  fiable se muestra como no disponible o como error explícito, nunca
  como un valor inventado. Este escaparate sigue la misma regla: no
  publica métricas de uso, volumen ni usuarios.
- **Interfaz en español por defecto** con selector multilingüe.

## Cómo funciona, sin detalle de implementación

En términos generales, sin revelar la implementación interna:

```text
Navegador del usuario
  ├─ Lectura: consulta de pools y posiciones reales on-chain
  │    a través de RPC de Solana y fuentes públicas de mercado
  ├─ Presentación: dashboard, listado de pools y posiciones
  └─ Escritura (solo con wallet conectada):
       componer transacción → simular → verificar → firmar en la
       wallet → enviar y confirmar
```

La lectura es de solo consulta. La escritura nunca pasa por un
servidor de OwlPools: la transacción se compone en el navegador, se
simula antes de cualquier firma y solo la firma la wallet del
usuario.

## Invariantes de seguridad

Son las propiedades que definen el producto y que cualquier visitante
puede contrastar con el comportamiento de la aplicación en vivo:

1. **Simulación obligatoria antes de firmar.** Ninguna transacción
   llega a la firma si la simulación previa falla. En ese caso el
   flujo se detiene y se muestra el error; la firma queda
   inalcanzable.
2. **Sin custodia.** La aplicación es solo frontend: no existe
   servidor que reciba, almacene o transmita claves privadas o frases
   semilla. La firma ocurre exclusivamente en la wallet del usuario.
3. **Secretos solo por entorno.** Los endpoints RPC con clave, la
   dirección de tesorería y los parámetros de comisión se suministran
   solo mediante variables de entorno en el despliegue. Ningún valor
   de ese tipo aparece en este escaparate.
4. **Comisiones transparentes y desactivables por configuración.**
   Sin tesorería configurada, la comisión es un no-op: no se cobra
   nada. Ver la tabla siguiente.
5. **Estados vacíos honestos.** Sin dato fiable hay un estado vacío o
   de error visible, no una cifra sustituta.

El modelo completo y el canal de divulgación están en
[`SECURITY.md`](SECURITY.md).

## Comisiones

Las comisiones de la aplicación son públicas por diseño y dependen
únicamente de la configuración del despliegue:

| Acción | Comisión | Cobro |
| --- | --- | --- |
| Rebalanceo | 0,02 % | En SOL |
| Reclamo de comisiones | 1 % | En los propios tokens reclamados |
| Añadir liquidez | Sin comisión de aplicación | — |
| Retirar liquidez | Sin comisión de aplicación | — |

Sin una tesorería válida configurada por variable de entorno, ninguna
de las dos comisiones se aplica. La dirección de tesorería, cuando el
despliegue la configura, es pública on-chain a través del bundle del
navegador; no se reproduce en este repositorio.

## Estado y hoja de ruta honesta

| Estado | Qué significa |
| --- | --- |
| **En producción** | El producto está en vivo en [owlpools.com](https://owlpools.com) con datos reales on-chain de los tres protocolos. |
| **Verificado sin firma real** | El flujo de simulación que protege la firma está verificado, pero **nunca se ha firmado ni enviado una transacción real** con una wallet financiada. Es la comprobación pendiente más importante. |
| **Comisiones por configuración** | El modelo de comisiones anterior es el configurado; mientras no exista verificación con una firma real, no debe darse por cobrado ningún importe. |
| **Sin promesas de métricas** | No se publican cifras de usuarios, volumen o rendimiento que no puedan contrastarse en la aplicación en vivo. |

La hoja de ruta prioriza cerrar la verificación con firma real en
condiciones controladas antes que ampliar el alcance. Cualquier hito
futuro se anunciará cuando esté desplegado y sea comprobable, no
antes.

## Qué contiene y qué no contiene este repositorio

| Contiene | No contiene |
| --- | --- |
| Esta descripción del producto | Código fuente de la aplicación |
| Modelo de seguridad y canal de divulgación | Interfaz, estilos ni activos de marca reutilizables |
| Avisos de propiedad y marca | Configuración de despliegue ni valores de entorno |
| Una nota de arquitectura de alto nivel en `docs/` | Secretos, claves o direcciones de tesorería |

El repositorio de transparencia parcial con piezas de código
verificables, cuando el propietario lo publique, es un repositorio
distinto de este escaparate. Este no lo sustituye ni lo enlaza como
fuente de código.

## Propiedad

OwlPools, su nombre y su logo son propiedad de su titular. Este
repositorio no concede ninguna licencia de código —no incluye
código— ni ningún derecho de uso sobre la marca. Ver
[`NOTICE`](NOTICE) y [`TRADEMARK.md`](TRADEMARK.md).

---

## English summary

OwlPools is a live, non-custodial, frontend-only dashboard for
concentrated liquidity on Solana — Orca Whirlpools, Raydium CLMM and
Meteora DLMM — in production at
[owlpools.com](https://owlpools.com). Transactions are composed in the
browser, always simulated before signing, and signed only in the
user's own wallet; there is no backend custody. Application fees are
configuration-only and a no-op without a treasury. This repository is
a public showcase: it explains the product and its security model,
contains no runnable or cloneable code, and grants no rights in the
code or in the OwlPools brand. No usage metrics are published here.
