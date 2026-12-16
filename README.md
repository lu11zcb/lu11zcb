<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="perfil/noche-fija.svg">
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: light)" srcset="perfil/hielo-fija.svg">
  <source media="(prefers-color-scheme: dark)" srcset="perfil/noche.svg">
  <img src="perfil/hielo.svg" width="1200" alt="Luis Cucho · Diseño y desarrollo de software. Nieve sobre una cordillera y un lago.">
</picture>

## Sobre mí

Hola, soy **Luis Cucho**. Mi formación es en **Diseño y Desarrollo de Software** y el área que más me gusta es el **backend**.

Cuando desarrollé [Entradazo](https://github.com/lu11zcb/ticketera-qr), quise comprobar qué pasaría si 50 personas intentaran comprar la última entrada a la vez. Implementé la reserva con una [operación atómica en PostgreSQL][reserva] y escribí una [prueba de concurrencia][prueba] para verificar que solo una pudiera comprarla.

También desarrollo interfaces web y aplicaciones para Android. En [Kusi](https://github.com/lu11zcb/Kusi), por ejemplo, los docentes preparan actividades en la web y los alumnos resuelven los juegos en el celular.

## Lenguajes y herramientas

<img align="right" src="perfil/escritorio.svg" width="39%" alt="Una laptop y un celular sobre el hielo">

**Backend**<br>`Java` `Python` `TypeScript`<br>Spring Boot · Django REST Framework · Cloudflare Workers

**Bases de datos**<br>`SQL`<br>PostgreSQL · SQLite · Firestore

**Frontend**<br>`TypeScript` `JavaScript` `HTML` `CSS`<br>React · Angular · Vite

**Android**<br>`Kotlin`<br>Jetpack Compose · Material 3 · StateFlow

**Pruebas y herramientas**<br>JUnit · Testcontainers · Vitest · Git · GitHub · Docker Compose

## Otros proyectos

**[Muebles Aliso](https://github.com/lu11zcb/muebles-aliso-tienda-3d)** · Una tienda con muebles en 3D. Si el cliente reintenta una compra ya registrada, [el servidor recupera el pedido original][pedido] para evitar duplicarlo.

**[Titular](https://github.com/lu11zcb/titular-noticias-android)** · Un lector de noticias de medios peruanos. Como algunos medios vuelven a colocar notas antiguas en portada, [filtro las noticias por fecha e identificador][noticias].

**[Shalom](https://github.com/lu11zcb/sistema-shalom)** · Un simulador de repartos en Lima. Usé [programación dinámica][rutas] para elegir qué paquetes caben en el camión y en qué orden visitar las paradas.

## Contacto

[Portafolio](https://luis-cucho.vercel.app) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/luis-cucho/) &nbsp; · &nbsp; [Instagram](https://www.instagram.com/luiscb.once/) &nbsp; · &nbsp; [Mis repositorios](https://github.com/lu11zcb?tab=repositories)

[reserva]: https://github.com/lu11zcb/ticketera-qr/blob/03504f1b7b3b191acbeda9269381a4c183d1b1c0/servicio-eventos/src/main/java/pe/entradazo/eventos/evento/ZonaRepositorio.java#L14-L22
[prueba]: https://github.com/lu11zcb/ticketera-qr/blob/03504f1b7b3b191acbeda9269381a4c183d1b1c0/servicio-eventos/src/test/java/pe/entradazo/eventos/interno/ReservasInternasTest.java#L46-L76
[pedido]: https://github.com/lu11zcb/muebles-aliso-tienda-3d/blob/25fab1e6abda302ec106bf43d7133beb748cc86c/backend/pedidos/servicios.py#L27-L57
[noticias]: https://github.com/lu11zcb/titular-noticias-android/blob/77d9a033c4099eef8e19a770c2ee3769aa3885bd/worker/src/fuentes/seleccion.ts#L30-L53
[rutas]: https://github.com/lu11zcb/sistema-shalom/blob/164a4c476ddaff43c0ffe4998ef0ffd39e64d333/docs/adr/003-optimizacion.md
