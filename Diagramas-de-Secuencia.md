## Diagramas

En general, la app no esta llena de procesos complejos que necesiten diagramarse, aun que si destacan **2 procesos vitales** para la aplicación:

- **Sincronización con la nube (Sync)**
- **Calculo de Predicciones (GradeSolver)**

> Por simplicidad de la comprensión, los diagramas no serán totalmente puristas.

## Sincronización con la nube
*Aquí se detalla la estrategia de sincronización con la nube*

<img alt="image" src="https://github.com/user-attachments/assets/d1ab5980-2f13-4da9-a1be-635d6ac6b692" />

## Calculo de predicciones
*Este flujo detalla como la interfaz delega el calculo al modulo WASM sin bloquear la UI*

<img alt="image" src="https://github.com/user-attachments/assets/9b32e5c4-5c93-43b5-b580-c34cd2a3d6bd" />
