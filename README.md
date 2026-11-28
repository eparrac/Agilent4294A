# Agilent 4294A · Aplicación para Windows

Aplicación de escritorio para adquirir, visualizar y guardar mediciones del
analizador de impedancia Agilent 4294A mediante GPIB/VISA.

**[Descargar Agilent4294A.exe · Windows x64](https://github.com/eparrac/Agilent4294A/releases/download/v0.1.0/Agilent4294A.exe)**

[Versiones e instrucciones de descarga](https://github.com/eparrac/Agilent4294A/releases)

Este repositorio contiene la documentación y las descargas públicas.
El código fuente se mantiene en un repositorio privado.

## Requisitos

- Windows de 64 bits.
- Para conectar el equipo: NI-VISA o Keysight IO Libraries con soporte VISA de
  64 bits y el controlador de tu adaptador GPIB.
- No es necesario instalar Python ni .NET para ejecutar este archivo portátil.

Los controladores VISA y GPIB se instalan por separado; no se incluyen en la descarga.

## Empezar

1. Descarga `Agilent4294A.exe` y guárdalo en una carpeta de tu computador.
2. Abre la aplicación. Para probar sin instrumento, activa **Modo demostración**
   y pulsa **Barrido**. Los resultados de demostración no son mediciones físicas.
3. Para medir, conecta y enciende el 4294A. Desactiva el modo demostración.
4. En **Settings → Configuración del equipo**, pulsa **Buscar VISA**, selecciona
   una dirección GPIB y pulsa **Usar dirección**. También puedes escribirla manualmente.
5. Pulsa **Leer del equipo** y revisa los ajustes. **Aplicar al equipo** envía los cambios.
6. Selecciona el **Mode** y pulsa **Barrido**. **Get Data** descarga la medición
   existente sin iniciar un barrido nuevo. **Stop** permite solicitar la parada.

## Funciones

- Modos de medición del 4294A con nombres y unidades en cada eje.
- Cursor por frecuencia o punto y presentación con prefijos SI.
- Comparación de CSV en dos gráficas, colores y mostrar/ocultar archivos.
- Nyquist para modos que contienen impedancia compleja.
- Series de barridos a diferentes amplitudes AC o niveles de bias DC,
  con vistas normales y mapas 3D. La frecuencia se toma de Settings.
- Repeticiones y pausas; en AC/DC se repite toda la serie de voltajes.
- Cálculo de circuitos equivalentes por el Agilent real.
- **Guardar todo** para CSV, gráficas, metadatos y configuración.
- **Settings → Cargar configuración** recupera los ajustes guardados en JSON.

## Guardar resultados

En **Guardar todo**, escribe el nombre de la muestra, por ejemplo `Ref_10`,
y selecciona dónde guardarla. Se crea la carpeta `Ref_10` y el CSV principal
`Ref_10.csv`, además de las gráficas y metadatos correspondientes.
Los CSV conservan la precisión de los datos; el redondeo es solo visual.

Las repeticiones se guardan en carpetas separadas. Las series AC incluyen el
voltaje en nombres como `Ref_10_V0.010.csv`; las de DC, `Ref_10_DC_V0.100.csv`.

## Estado de esta versión

Versión preliminar `v0.1.0`. Ha pasado pruebas con un instrumento simulado,
incluidas adquisición, modos, archivos, repeticiones y búsqueda VISA simulada.
La validación de la búsqueda y adquisición con un 4294A conectado está pendiente.

La calibración OPEN/SHORT se realiza manualmente en el instrumento. Los
indicadores de Settings muestran el estado de compensación consultado; no
certifican la calidad de la calibración. Al cargar una configuración, revisa
los valores antes de aplicarlos y vuelve a consultar el estado del equipo.

## Descargas y dependencias

En cada versión se proporciona el `.exe`, su suma SHA-256 y avisos de las
dependencias de .NET. No se publican archivos de mediciones de usuarios.
Los avisos de terceros corresponden únicamente a las dependencias indicadas.

Agilent y Keysight son marcas de sus respectivos titulares. Este proyecto
no es una distribución oficial del fabricante.
