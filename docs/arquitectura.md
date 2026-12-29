# OwlPools — Arquitectura de alto nivel

Nota conceptual para visitantes e inversores. Describe la forma del
sistema sin revelar la implementación interna de la agregación de
datos ni de la construcción de transacciones por protocolo: ese
detalle permanece privado a propósito.

## Forma general

```text
                         ┌─────────────────────────────┐
   Usuario ── wallet ───▶│  Navegador (solo frontend)  │
                         │  dashboard · pools ·        │
                         │  posiciones · acciones      │
                         └──────┬───────────────┬──────┘
                        lectura │               │ escritura
                                ▼               ▼
                     RPC de Solana y      componer → simular →
                     fuentes públicas     verificar → firmar en
                     de mercado           la wallet → confirmar
                                │               │
                                ▼               ▼
                     Orca Whirlpools · Raydium CLMM · Meteora DLMM
                                 (Solana mainnet)
```

No hay servidor intermedio: el navegador es a la vez la interfaz, el
lector de datos on-chain y el compositor de transacciones. La wallet
del usuario es el único firmante.

## Flujo de lectura

El navegador consulta los protocolos de liquidez concentrada y las
fuentes públicas de mercado necesarias, y presenta pools y
posiciones reales on-chain. Si un dato no puede obtenerse de forma
fiable, la interfaz muestra un estado no disponible o de error en
lugar de un valor sustituto.

## Flujo de escritura

Las cuatro acciones del ciclo de vida de una posición —añadir
liquidez, retirar liquidez, reclamar comisiones y rebalancear—
comparten el mismo camino:

1. El usuario define la acción sobre una posición o pool real.
2. La transacción se compone en el navegador.
3. La transacción se simula contra la red.
4. Solo si la simulación supera la verificación, la wallet del
   usuario recibe la petición de firma.
5. La transacción firmada se envía y se confirma; el resultado, éxito
   o error, se muestra en la interfaz.

Si el paso 3 falla, el flujo termina ahí: la firma nunca se solicita.

## Fronteras deliberadas

- **Sin backend.** No hay servicio en servidor que pueda custodiar
  claves, mover fondos o alterar una transacción.
- **Sin programa propio.** OwlPools opera sobre los programas
  públicos de los tres protocolos; no despliega un programa de Solana
  propio.
- **Comisiones solo por configuración.** La tesorería y los
  parámetros llegan por variable de entorno; sin tesorería, la
  comisión es un no-op. Ver `../README.md` y `../SECURITY.md`.
- **Implementación privada.** Esta nota es intencionadamente de alto
  nivel. Los mecanismos concretos de descubrimiento de pools, de
  construcción de instrucciones por protocolo y de organización
  interna de la aplicación no se describen aquí.
