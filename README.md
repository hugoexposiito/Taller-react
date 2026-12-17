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

| Fase | App | calculate | Summary | ProductList |
|---|---:|---:|---:|---:|
| Inicial | 5 | 5 | 5 | 5 |

### Tabla B. Duración del cálculo (ms)

| Fase | Carga inicial | Tiempos tras clics 1–5 | Media |
|---|---:|---|---:|
| Inicial | 2162,84 | 1982,27 / 2025,96 / 4099,03 / 2014,36 / 2102,63 | 2444,85 |

### Cuestiones 

**Q0.** Al pulsar «Cambiar padre +1» cambia el estado `seconds` de App, incrementándose en una unidad.

**Q1.** `calculate` se ejecuta porque está llamada directamente dentro del componente App. Cuando cambia el estado `seconds`, React vuelve a ejecutar App y, por tanto, también se repite el cálculo aunque la categoría no haya cambiado.

**Q2.** No necesariamente cambia el DOM de Summary. El componente se ejecuta durante el render, pero como la categoría sigue siendo la misma, su contenido no cambia. El commit solo aplica al DOM los cambios necesarios.

**Q3.**

a) Un cálculo de 0 ms significa que la función se ha ejecutado, pero su duración es tan pequeña que la medición registra cero. «No ejecutado» significa que la función no se ha llamado.

b) Los tiempos pueden variar dependiendo de los recursos del equipo, otros procesos en ejecución, el navegador y las optimizaciones internas de JavaScript.

### Actividad 1.3. Ensayos adicionales

Se ha probado el reloj automático durante aproximadamente seis segundos y posteriormente se ha pausado. También se ha comprobado el selector de categorías:

- **Audio:** 400 productos y un total de 181.300 €.
- **Todos:** 1.200 productos y un total de 544.500 €.

Los datos del catálogo cambian correctamente al seleccionar otra categoría.

## Fase 2. memo

### Actividades 2.1 y 2.2. Memorizar componentes

Se ha aplicado `memo` a los componentes `Summary` y `ProductList`, conservando sus props, tipos, JSX e instrumentación.

`Summary` recibe `category`, una cadena que no cambia cuando únicamente se actualiza el reloj. Por ello, React puede omitir su render mientras esa prop permanezca igual.

`ProductList` recibe `items` y `onAdd`. Aunque se aplique `memo`, puede seguir renderizándose porque `filter` crea un array nuevo y `add` se declara de nuevo en cada render de App.

### Mediciones de la fase 2

Después de aplicar `memo`, he realizado cinco clics en «Cambiar padre +1».

**Tabla A. Contadores**

| Contador | Inicial | Final | Diferencia |
|---|---:|---:|---:|
| App | 1 | 6 | 5 |
| calculate | 1 | 6 | 5 |
| Summary | 1 | 1 | 0 |
| ProductList | 1 | 6 | 5 |

**Tabla B. Tiempos**

| Clic | Tiempo |
|---|---:|
| 1 | 2162,73 ms |
| 2 | 2038,28 ms |
| 3 | 1975,38 ms |
| 4 | 1993,27 ms |
| 5 | 1978,39 ms |
| Media | 2029,61 ms |

**Conclusión:** `memo` evita que Summary se renderice cuando solo cambia el reloj. ProductList sigue renderizándose porque recibe nuevas referencias en sus props. El cálculo también continúa ejecutándose.

### Actividad 2.3. Comprobación de referencias

He ejecutado las cuatro expresiones de `Object.is()` en la consola del navegador.

- `"Audio"` y `"Audio"`: `true`, porque son valores primitivos iguales.
- `[1, 2]` y `[1, 2]`: `false`, porque son dos arrays diferentes, aunque tengan el mismo contenido.
- Dos funciones creadas por separado: `false`, porque tienen referencias distintas.
- `a` y `a`: `true`, porque ambas comparaciones utilizan exactamente el mismo array.

**Conclusión:** los valores primitivos se comparan por su valor, mientras que los arrays y las funciones se comparan por su referencia.

## Evidencias

- evidencias/Actividad1.2.png: captura del diagnóstico inicial con cinco clics.
- evidencias/Actividad2.1.png: captura de las mediciones de memo con cinco clics y los contadores de los componentes.
- evidencias/Actividad2.3.png: captura de las cuatro pruebas de Object.is() en la consola del navegador.