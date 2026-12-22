# Gestión de entradas en Solana

El [programa en Rust](programs/fair_tix/src/lib.rs) registra eventos con `create_event`. La compra se procesa en `buy_ticket` y el titular puede ofrecer el boleto en reventa con `resell_ticket`. En el acceso al evento, `validate_ticket` comprueba la entrada.

## Compilación

Instala Rust y las herramientas de Solana junto con Anchor CLI. Ejecuta `anchor build` desde esta carpeta. Comprueba que el identificador de `declare_id!` coincide con el de `Anchor.toml` y el que utiliza la interfaz antes de probar el programa en Devnet.

[Prueba desde la interfaz](../README.md)
