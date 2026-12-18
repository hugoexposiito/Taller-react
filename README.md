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

## Fase 3. useMemo

### Actividad 3.1. Memorizar el cálculo del catálogo

Se ha importado `useMemo` y se ha sustituido la llamada directa a `calculate` por un cálculo memorizado:

```tsx
const result = useMemo(
  () => calculate(PRODUCTS, category),
  [category]
);
```

La dependencia utilizada es `category`, porque es el único valor que interviene en el resultado del catálogo. `PRODUCTS` es una constante externa y `seconds` y `cart` no intervienen en el cálculo.

Después de recargar la aplicación y realizar cinco clics en «Cambiar padre +1», se obtuvieron estos resultados:

**Tabla A. Ejecuciones adicionales tras cinco clics**

| Contador | Inicial | Final | Diferencia |
|---|---:|---:|---:|
| App | 1 | 6 | 5 |
| calculate | 1 | 1 | 0 |
| Summary | 1 | 1 | 0 |
| ProductList | 1 | 6 | 5 |

**Tabla B. Duración del cálculo**

| Fase | Carga inicial | Tiempos tras clics 1–5 | Media |
|---|---:|---|---:|
| + useMemo | 2325,04 ms | No ejecutado en los cinco clics | No procede |

**Conclusión:** `useMemo` evita repetir el cálculo cuando solo cambia el estado del reloj. App sigue renderizándose, pero reutiliza el resultado anterior mientras la categoría no cambie.

### Actividad 3.2. Experimentos con las dependencias

Se han probado diferentes configuraciones para comprobar cómo afectan al resultado.

**Prueba con `[]`**

Al utilizar un array de dependencias vacío, el cálculo se realiza inicialmente, pero no vuelve a ejecutarse cuando se cambia la categoría.

Al seleccionar Audio, la aplicación seguía mostrando:

- 1.200 productos.
- 544.500 € de total.
- Categoría seleccionada: Audio.

Los datos eran incorrectos para esa categoría porque se conservaba el resultado del primer cálculo.

**Prueba con `[category, seconds]`**

Al añadir `seconds` a las dependencias, el cálculo también se ejecutaba cuando cambiaba el contador del reloj o se pulsaba «Cambiar padre +1».

Esto provocaba cálculos innecesarios, ya que el número de segundos no interviene en los productos ni en el total del catálogo.

**Restauración de `[category]`**

Finalmente se restauraron las dependencias correctas.

Se comprobó que el reloj avanzaba hasta cinco segundos sin ejecutar nuevos cálculos. Al cambiar la categoría de Todos a Audio, sí se realizó un nuevo cálculo y los resultados fueron:

- 400 productos.
- 181.300 € de total.

**Conclusión:** las dependencias deben incluir los valores que realmente intervienen en el cálculo. En este caso, la dependencia correcta es únicamente `category`.

### Actividad 3.3. La tarjeta «Último cálculo»

Se ha comprobado la relación entre el tiempo mostrado en la tarjeta y el mensaje `Catálogo` de la consola.

Después de recargar la aplicación:

- Tiempo de consola: 2116,55 ms aproximadamente.
- Tiempo de la tarjeta: 2116,70 ms.

Al pulsar cinco veces «Cambiar padre +1», la tarjeta mantuvo el mismo valor y no aparecieron nuevos mensajes `Catálogo`, aunque App siguió renderizándose.

Después, al cambiar la categoría a Hogar, se realizó un nuevo cálculo:

- Tiempo de consola: 2093,62 ms aproximadamente.
- Tiempo de la tarjeta: 2093,70 ms.

**Conclusión:** la tarjeta muestra el tiempo del último cálculo realmente realizado. Como `useMemo` conserva el objeto `result`, también conserva su propiedad `ms` mientras no cambien las dependencias. Por eso el valor no se actualiza cuando solamente cambia el reloj.

Para las mediciones de la tabla B se utilizan los nuevos mensajes `Catálogo` de la consola, no el tiempo de la tarjeta.

### Actividad 3.4. Comprobar el historial de categorías

Se ha realizado la secuencia indicada en el ejercicio:

1. Todos.
2. Audio.
3. Hogar.
4. Audio otra vez.

En la consola se observaron cuatro ejecuciones de `calculate`, incluida una nueva ejecución al volver a Audio.

**Conclusión:** `useMemo` no conserva un historial de todos los resultados de las categorías anteriores. Normalmente mantiene el último resultado memorizado y vuelve a calcular cuando cambia la dependencia, aunque ya se haya seleccionado esa categoría anteriormente.

### Actividad 3.5. ProductList sigue renderizándose

Se ha comprobado el contador de `ProductList` después de aplicar `useMemo` y realizar cinco clics en «Cambiar padre +1».

Los resultados observados fueron:

| Contador | Inicial | Final | Diferencia |
|---|---:|---:|---:|
| App | 2 | 7 | 5 |
| calculate | 2 | 2 | 0 |
| Summary | 2 | 2 | 0 |
| ProductList | 2 | 7 | 5 |

**Conclusión:** `items` mantiene su referencia gracias a `useMemo`, ya que el resultado no cambia mientras la categoría sea la misma. Sin embargo, `onAdd` sigue siendo una función nueva en cada renderizado de App.

Como `ProductList` recibe esa nueva función, `memo` detecta que una de sus props ha cambiado y vuelve a renderizar el componente.

La siguiente optimización será utilizar `useCallback` para conservar la referencia de `onAdd`.

### Cuestiones de la fase 3

**Q6.** `memo` memoriza componentes para evitar renderizados innecesarios cuando sus props no cambian. `useMemo`, en cambio, memoriza el resultado de una operación para no tener que repetir un cálculo.

La tarjeta «Último cálculo» conserva su tiempo cuando cambia el reloj porque `useMemo` reutiliza el objeto `result`. Cuando cambia la categoría, se ejecuta un nuevo cálculo y se actualiza el valor de `ms`.

**Q7.** Con `[]`, el resultado se calculaba una sola vez y los datos quedaban desactualizados al cambiar la categoría. Al incluir `seconds`, el cálculo también se repetía cuando cambiaba el reloj, aunque no fuese necesario.

Al volver a Audio después de seleccionar Hogar, se ejecutó otro cálculo. Esto demuestra que `useMemo` no conserva un historial de todas las categorías.

La dependencia definitiva es `[category]`, porque es el único valor que determina el resultado del catálogo.

**Q8.** `ProductList` todavía puede ejecutarse porque, aunque `items` mantiene su referencia gracias a `useMemo`, la función `onAdd` se crea de nuevo cada vez que se renderiza App. Al cambiar esa referencia, `memo` detecta una prop diferente y vuelve a ejecutar el componente.

## Fase 4. useCallback

### Actividad 4.1. Identidad de una función

Se han ejecutado las expresiones de comparación en la consola del navegador.

```javascript
const f1 = (x) => x + 1;
const f2 = (x) => x + 1;

console.log(f1(5) === f2(5));
console.log(f1 === f2);
```

Los resultados obtenidos fueron:

- `f1(5) === f2(5)`: `true`, porque ambas funciones devuelven el mismo resultado.
- `f1 === f2`: `false`, porque son funciones diferentes y tienen referencias distintas.

**Conclusión:** dos funciones pueden realizar exactamente la misma operación y devolver el mismo resultado, pero tener referencias diferentes.

### Actividad 4.2. Estabilizar add

Se ha importado `useCallback` y se ha aplicado a la función `add`:

```tsx
const add = useCallback((id: number) => {
  setCart(previous => [...previous, id]);
}, []);
```

Se utiliza un array de dependencias vacío porque la función no necesita consultar ningún valor reactivo externo.

- `id` es un parámetro que recibe la función, no una dependencia externa.
- `setCart` mantiene una referencia estable.
- La actualización funcional permite acceder al estado anterior mediante `previous`, sin depender directamente del valor de `cart`.

**Tabla A. Contadores después de cinco clics**

| Contador | Inicial | Final | Diferencia |
|---|---:|---:|---:|
| App | 1 | 6 | 5 |
| calculate | 1 | 1 | 0 |
| Summary | 1 | 1 | 0 |
| ProductList | 1 | 1 | 0 |

**Tabla B. Duración del cálculo**

| Fase | Carga inicial | Tiempos tras clics 1–5 | Media |
|---|---:|---|---:|
| + useCallback | 2127,97 ms | No ejecutado en los cinco clics | No procede |

**Comprobación de la cesta**

Se han añadido tres productos desde la aplicación y se ha comprobado que el contador de la cesta aumenta de 0 a 3.

**Conclusión:** `useCallback` conserva la referencia de la función `add` entre renderizados. Al combinarlo con `memo` y `useMemo`, `ProductList` ya no necesita volver a renderizarse cuando únicamente cambia el estado del reloj.

También se ha comprobado que el cálculo del catálogo no vuelve a ejecutarse durante esos cambios.

## Evidencias

## Evidencias

### Fase 1. Diagnóstico inicial
- evidencias/Actividad1.2.png: diagnóstico inicial con cinco clics.

### Fase 2. memo
- evidencias/Actividad2.1.png: mediciones de memo con cinco clics y contadores de los componentes.
- evidencias/Actividad2.3.png: pruebas de Object.is() en la consola del navegador.

### Fase 3. useMemo
- evidencias/Actividad3.1.png: mediciones después de aplicar useMemo.
- evidencias/1Prueba3.2.png: experimento con dependencias vacías.
- evidencias/Category3.2.png: comprobación del cambio de categoría con dependencias vacías.
- evidencias/category-seconds3.2.png: experimento incluyendo seconds en las dependencias.
- evidencias/Reloj3.2.png: comprobación del reloj con las dependencias restauradas.
- evidencias/Recarga3.3.png: tiempo inicial de la tarjeta y de la consola.
- evidencias/2Prueba3.3.png: comprobación de la tarjeta después de los clics.
- evidencias/3Prueba3.3.png: comprobación del nuevo tiempo después de cambiar la categoría.
- evidencias/Actividad3.4.png: ejecuciones al cambiar entre categorías.
- evidencias/Actividad3.5.png: contadores de ProductList después de cinco clics.

### Fase 4. useCallback
- evidencias/Actividad4.1.png: comparación de resultados y referencias de dos funciones.
- evidencias/Actividad4.2.png: contadores después de aplicar useCallback y realizar cinco clics.
- evidencias/Cesta4.2.png: comprobación de la cesta después de añadir tres productos.