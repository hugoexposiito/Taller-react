# Taller React

## Datos 

- **Nombre:** Hugo Expósito Torres
- **Grupo:** 2.º DAW
- **Node.js:** v22.19.0
- **Navegador:** Google Chrome.
- **Repositorio:** https://github.com/hugoexposiito/Taller-react

## Preparación del entorno

Proyecto desarrollado con React 19, TypeScript, Vite y Emotion.

Para instalar las dependencias y ejecutar el proyecto:

```bash
npm install
npm run dev
```

## Fase 1. Diagnóstico inicial

### Ajuste de la carga artificial

Se ha modificado el límite del bucle de la función `calculate` para conseguir una duración aproximada de entre 2 y 3 segundos.

- **Iteraciones definitivas:** 1.400.000.000.
- **Tiempo del cálculo inicial:** 2.162,84 ms.
- **Navegador:** Google Chrome.

Este límite se mantendrá durante todas las fases de medición.

### Tabla A. Ejecuciones adicionales tras cinco clics

| Fase   | App | calculate | Summary | ProductList |
|Inicial |  5  |     5     |    5    |       5     |

### Tabla B. Duración del cálculo (ms)

| Fase    | Carga inicial| Tiempos tras clics 1–5                          | Media   |
| Inicial | 2162,84      | 1982,27 / 2025,96 / 4099,03 / 2014,36 / 2102,63 | 2444,85 |

### Cuestiones 

**Q0.** Al pulsar «Cambiar padre +1» cambia el estado `seconds` de App, incrementándose en una unidad.

**Q1.** `calculate` se ejecuta porque está llamada directamente dentro del componente App. Cuando cambia el estado `seconds`, React vuelve a ejecutar App y, por tanto, también se repite el cálculo aunque la categoría no haya cambiado.

**Q2.** No necesariamente cambia el DOM de Summary. El componente se ejecuta durante el render, pero como la categoría sigue siendo la misma, su contenido no cambia. El commit solo aplica al DOM los cambios necesarios.

**Q3.**

a) Un cálculo de 0 ms significa que la función se ha ejecutado, pero su duración es tan pequeña que la medición registra cero. «No ejecutado» significa que la función no se ha llamado.

b) Los tiempos pueden variar dependiendo de los recursos del equipo, otros procesos en ejecución, el navegador y las optimizaciones internas de JavaScript.

### Evidencia 

Captura adjuntada de las pruebas.

(evidencias/Actividad1.2.png)