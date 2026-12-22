# FairTix

Un organizador registra un evento en Solana y puede comprobar la validez de una entrada en el acceso. El programa también admite la compra y reventa de boletos. La interfaz permite consultar los que pertenecen a una cuenta.

## Simulación de compra

Abre [demo/index.html](demo/index.html) en tu navegador después de descargar el repositorio. Elige un evento y pulsa «Simular compra». El boleto aparece en «Mis boletos» hasta que lo elimines o recargues la página.

![Catálogo de eventos ficticios de FairTix](capturas/demo.png)

La simulación funciona sin cartera y sin conexión a Solana. Para publicarla en Vercel, selecciona `demo` como directorio raíz y `Other` como tipo de proyecto. No requiere variables de entorno.

## Prueba en la red de desarrollo

Con Node.js y npm instalados, inicia la [aplicación web](template_codespaces/).

```bash
cd template_codespaces
npm ci
npm run dev
```

Abre la dirección que indique Vite. Para probar operaciones usa una cartera de prueba en Devnet y comprueba que el identificador de la aplicación coincida con el [programa de Anchor](template_codespaces/anchor/) desplegado en esa red.

Pedro Cauich · Solana Hackathon con WayLearn
