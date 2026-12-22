# Interfaz de FairTix

El organizador registra los datos del evento en [CreateEventForm.tsx](src/CreateEventForm.tsx). El comprador consulta la ficha del evento en [EventCard.tsx](src/EventCard.tsx) y sus entradas en [TicketVault.tsx](src/TicketVault.tsx).

## Flujo de prueba

[Inicia la aplicación](../README.md) y conecta una cartera de desarrollo. Crea un evento de prueba y compra una entrada con otra cuenta. Al volver a abrir la aplicación con la cuenta compradora, comprueba que el boleto figure en su colección.
