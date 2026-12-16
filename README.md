## Hola, soy Luis Cucho

Desarrollo APIs con **Java** (Spring Boot) y **Python** (Django). En la web trabajo con **React** y **Angular**. Para Android uso **Kotlin** y Jetpack Compose.

### Decisiones técnicas

**Entradazo** · Para evitar la sobreventa, compruebo y descuento los cupos en una [operación atómica][reserva] de PostgreSQL. En la [prueba de concurrencia][prueba], solo una de 50 solicitudes consigue la última entrada.

**Titular** · Las noticias se actualizan en tiempo real. Cuando la app pasa a segundo plano, [pauso la sincronización][titular] para evitar lecturas innecesarias en Firestore.

**Muebles Aliso** · Guardo la vista y la posición del sofá en la [URL del producto][aliso]. Así puedes compartir un enlace que abre el modelo 3D con el sofá ya desplegado.

[Repositorios](https://github.com/lu11zcb?tab=repositories) · [Contacto público](https://github.com/lu11zcb/lu11zcb/issues/new)

[reserva]: https://github.com/lu11zcb/ticketera-qr/blob/03504f1b7b3b191acbeda9269381a4c183d1b1c0/servicio-eventos/src/main/java/pe/entradazo/eventos/evento/ZonaRepositorio.java#L14-L22
[prueba]: https://github.com/lu11zcb/ticketera-qr/blob/03504f1b7b3b191acbeda9269381a4c183d1b1c0/servicio-eventos/src/test/java/pe/entradazo/eventos/interno/ReservasInternasTest.java#L46-L76
[titular]: https://github.com/lu11zcb/titular-noticias-android/blob/77d9a033c4099eef8e19a770c2ee3769aa3885bd/android/app/src/main/java/com/cucho/titular/datos/RepositorioFirestore.kt#L63-L89
[aliso]: https://github.com/lu11zcb/muebles-aliso-tienda-3d/blob/25fab1e6abda302ec106bf43d7133beb748cc86c/src/Galeria.jsx#L163-L198
