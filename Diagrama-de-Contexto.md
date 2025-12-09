## Diagrama
<div align="center">
<img width="782" height="640" alt="Diagrama de Contexto excalidraw" src="https://github.com/user-attachments/assets/39124b94-07e1-42d9-a794-60f0916c86bc" />
</div>

## Actores

- Estudiante/Usuario

## Servicios externos

- Proveedor de Identidad
- Servicio de Storage
- Servicios del Dispositivo

> **¿Porque incluí Servicios del Dispositivo?**: La app **vive** en diferentes dispositivos con distintos servicios para sus funcionalidades disponibles. Por lo que estos servicios son externos al sistema.

## Comentarios

Aun que el diagrama de contexto es bastante simple, creo que había que dejar claro que el sistema esta pensado para ser lo mas simple posible dentro de su implementación, externalizando los servicios de storage, autenticacion y dejandolo sin backend (solo agrega mas costo).

