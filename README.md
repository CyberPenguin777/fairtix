# FairTix

FairTix permite comprar y revender boletos en Solana. Al ingresar al evento, el organizador puede comprobar la validez de cada entrada.

[Probar la demostración](https://fairtix-demo-omega.vercel.app/)

[![Catálogo de eventos ficticios de FairTix](capturas/demo.png)](https://fairtix-demo-omega.vercel.app/)

Elige un evento y pulsa «Simular compra». El boleto aparecerá en «Mis boletos» hasta que recargues la página. La [demostración](demo/) funciona en el navegador sin conectar una cartera ni enviar transacciones a Solana.

## Aplicación del hackatón

Durante el hackatón de Solana con WayLearn desarrollé la [aplicación web](template_codespaces/) para operar en Devnet, la red de pruebas de Solana. El [programa de Anchor](template_codespaces/anchor/) registra los eventos y procesa las operaciones con boletos. Cada transacción requiere la firma de una cartera.

## Ejecución local

Instala Node.js y npm. Desde la raíz del repositorio, ejecuta los siguientes comandos.

```bash
cd template_codespaces
npm ci
npm run dev
```

Abre la dirección que indique Vite. Antes de firmar, confirma que la cartera esté en Devnet y que el identificador del programa coincida con el desplegado en esa red. Usa una cartera de prueba sin fondos reales. Nunca introduzcas tu frase de recuperación en la aplicación.

Pedro Cauich
