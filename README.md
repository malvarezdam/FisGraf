<p align="center"><img src="assets/logo.png" width="140" alt="Logo de FisGraf"></p>

<h1 align="center">FisGraf</h1>

<p align="center"><b>De tu Excel de laboratorio a un gráfico en LaTeX, con ajustes e incertidumbres</b></p>

<p align="center">
  <a href="https://github.com/malvarezdam/FisGraf/releases/latest"><img src="https://img.shields.io/github/v/release/malvarezdam/FisGraf?label=versi%C3%B3n&color=1E3A66" alt="Última versión"></a>
  <a href="#descargas"><img src="https://img.shields.io/badge/Windows-10%20y%2011-1E3A66" alt="Windows: 10 y 11"></a>
  <a href="#compilar-desde-el-código"><img src="https://img.shields.io/badge/hecho%20en-Rust-1E3A66?logo=rust" alt="hecho en: Rust"></a>
  <a href="#compilar-desde-el-código"><img src="https://img.shields.io/badge/validado%20con-NIST%20StRD-1E3A66" alt="validado con: NIST StRD"></a>
  <a href="#descargas"><img src="https://img.shields.io/badge/idioma-espa%C3%B1ol%20%7C%20English-1E3A66" alt="idioma: español | English"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/uso-gratuito%2C%20citando%20al%20autor-FFA412" alt="uso: gratuito, citando al autor"></a>
</p>

<p align="center">
  <a href="https://github.com/malvarezdam/FisGraf/releases/latest/download/FisGraf-portable.zip"><b>⬇ Descargar FisGraf</b></a> ·
  <a href="manual/Manual_FisGraf.pdf">Manual</a> ·
  <a href="manual/Manual_FisGraf_EN.pdf">Manual in English</a> ·
  <a href="#usarlo-con-una-ia">Usarlo con una IA</a> ·
  <a href="#cómo-citar">Cómo citar</a>
</p>

**© 2026 Martín Álvarez de Araya.** Todos los derechos reservados. El uso es **gratuito** y siempre se debe **citar al autor**. Está prohibido venderlo, presentarlo como propio, copiar o modificar su código y usarlo para entrenar IA. Ver [LICENSE](LICENSE).

---

Convierte las mediciones de un Excel o CSV en un **gráfico con calidad de publicación**: ajusta modelos teóricos, calcula el error de cada parámetro y exporta en **LaTeX (pgfplots)**, PDF, PNG o SVG. La lógica numérica está escrita en Rust y validada con los datos certificados del NIST.

<p align="center"><img src="datos_de_prueba/graficos/01_caida_libre.png" width="560" alt="Ejemplo de gráfico de FisGraf: caída libre con ajuste y barras de error"></p>

Incluye una herramienta para que **Claude**, **ChatGPT** (Codex) y **Gemini** (Gemini CLI) hagan los mismos ajustes y gráficos. Si solo necesitas propagar errores, existe **[FisErr](https://github.com/malvarezdam/FisErr)**, un programa aparte.

**Contenido:** [¿FisGraf o FisErr?](#fisgraf-o-fiserr) · [Descargas](#descargas) · [Gráficos y ajustes](#gráficos-y-ajustes) · [Cómo escribir ecuaciones](#cómo-escribir-ecuaciones) · [Cómo leer los resultados](#cómo-leer-los-resultados) · [Usarlo con una IA](#usarlo-con-una-ia) · [Cómo pedirle las cosas a la IA](#cómo-pedirle-las-cosas-a-la-ia) · [Problemas frecuentes](#problemas-frecuentes) · [Cómo citar](#cómo-citar) · [Compilar](#compilar-desde-el-código)

> **English:** FisGraf turns lab data from Excel or CSV into publication-quality LaTeX plots with fits, error bars and parameter uncertainties. Open the **Idioma / Language** menu and choose **English**. Free to use, always citing the author ([LICENSE](LICENSE)). In English, numbers use a decimal point. Manual: [FisGraf manual (PDF)](manual/Manual_FisGraf_EN.pdf).

## ¿FisGraf o FisErr?

| | **FisGraf** (este) | **[FisErr](https://github.com/malvarezdam/FisErr)** |
|---|---|---|
| **Para qué** | Analizar una tabla de datos y hacer el gráfico | Obtener el error de una magnitud calculada con una fórmula |
| **Partes de** | Un Excel o CSV con mediciones | Una ecuación y el valor ± σ de cada medición |
| Barras de error y ajuste de modelos (parámetros ± σ, R², χ²) | Sí | No |
| Gráficos en LaTeX, PDF, PNG y SVG | Sí | No |
| Propagación de errores (cinco métodos, función del error) | Sí, en la pestaña **Propagación** | Sí, es todo el programa |
| Necesita MiKTeX o TeX Live | Solo para la vista LaTeX y para exportar | No |
| Skill para IA | `fisgraf`: ajustes y gráficos | `fiserr`: propagación de errores |

FisGraf ya incluye la calculadora de errores: con él no necesitas FisErr. FisErr es la opción ligera para quien solo quiere propagar errores, sin gráficos. La excepción es la IA: la propagación solo está en la skill `fiserr`.

## Descargas

Todo está en la **[última versión (Releases)](https://github.com/malvarezdam/FisGraf/releases/latest)**. Es un programa para Windows 10 u 11 que no necesita instalación: descomprimes y haces doble clic.

| Archivo | Qué es |
|---|---|
| **[FisGraf-portable.zip](https://github.com/malvarezdam/FisGraf/releases/latest/download/FisGraf-portable.zip)** | FisGraf con su manual, proyectos de ejemplo y 8 experimentos de prueba. |
| **[FisGraf_Claude.zip](https://github.com/malvarezdam/FisGraf/releases/latest/download/FisGraf_Claude.zip)** | Skill `fisgraf` para Claude Code con la herramienta incluida. |
| **[FisGraf_ChatGPT-Codex.zip](https://github.com/malvarezdam/FisGraf/releases/latest/download/FisGraf_ChatGPT-Codex.zip)** | Herramienta y configuración para Codex (ChatGPT). |
| **[FisGraf_Gemini.zip](https://github.com/malvarezdam/FisGraf/releases/latest/download/FisGraf_Gemini.zip)** | Extensión para Gemini CLI con la herramienta incluida. |
| **[fisgraf-cli.exe](https://github.com/malvarezdam/FisGraf/releases/latest/download/fisgraf-cli.exe)** | La herramienta sola (línea de comandos y servidor MCP), para cualquier otra app. |

- Necesita [MiKTeX](https://miktex.org) (o TeX Live) solo para la vista LaTeX y para exportar los gráficos.
- Si Windows muestra «Windows protegió su PC», pulsa *Más información → Ejecutar de todas formas* (los `.exe` no están firmados).

**Idioma:** la interfaz está en **español e inglés**. Se elige en el menú **Idioma / Language**, cambia al instante y se recuerda para la próxima vez. En inglés, los números llevan siempre punto decimal; en español, coma o punto, a elección.

**Manual:** este README es un resumen; cada opción está explicada en [Manual_FisGraf.pdf](manual/Manual_FisGraf.pdf) ([inglés](manual/Manual_FisGraf_EN.pdf)). Para leer en GitHub: [MANUAL.md](manual/MANUAL.md).

## Gráficos y ajustes

| | | |
|---|---|---|
| <img src="datos_de_prueba/graficos/03_carga_condensador.png" alt="Carga de un condensador"> | <img src="datos_de_prueba/graficos/06_resonancia_rlc.png" alt="Resonancia RLC con eje logarítmico"> | <img src="datos_de_prueba/graficos/08_ley_de_boyle.png" alt="Ley de Boyle con panel de residuos"> |
| Carga de un condensador | Resonancia RLC, con eje logarítmico | Ley de Boyle, con residuos |

### Primer gráfico en 6 pasos

1. **Datos → Abrir Excel…** y elige tu archivo (`.xlsx`, `.xlsm`, `.xls`, `.xlsb`, `.ods`, `.csv`, `.tsv` o `.txt`).
2. Selecciona las columnas x, y y, si tienes, σy: clic en la primera celda y **Mayús+clic** en la última. Pulsa **Crear serie con la selección**.
3. **Ajustes → + Nuevo ajuste**, escribe la ecuación (por ejemplo, `a*x + b`) y pulsa **Actualizar parámetros**.
4. **Ejes**: escribe los títulos en LaTeX, por ejemplo `Tiempo $t$ [\unit{s}]`.
5. Revisa la **Vista LaTeX** y el panel **Resultados**.
6. **Exportar**: elige los formatos y pulsa **Exportar**.

Guarda con **Ctrl+S**: el proyecto queda en un `.fisgraf.json`, que recuerda la ruta del Excel. Para practicar, usa **Archivo → Abrir ejemplo** o **Abrir datos de prueba**: son 8 experimentos simulados y cada Excel trae una hoja **Notas** con los valores reales.

### Qué hay en cada pestaña

| Pestaña | Qué puedes hacer |
|---|---|
| **Datos** | Abrir el archivo, elegir hoja y seleccionar rangos. Con *Hasta el final de la columna* (`B2:B`), el rango crece si agregas filas. |
| **Series** | Varias series con su color, marcador, leyenda y error. Puntos con o sin barras de error, y unión de puntos. |
| **Ajustes** | Ecuación propia, valores iniciales, parámetros fijos y límites, método de ajuste, método de incertidumbre, banda de confianza y cuadro de resultados en el gráfico. |
| **Referencias** | Curvas teóricas fijas, sin ajuste, para comparar con los datos. |
| **Ejes** | Títulos, límites, escala lineal o logarítmica, marcas, decimales, notación científica y coma decimal. |
| **Estilo** | Tamaño y proporción, fuente, motor LaTeX, cuadrícula, leyenda, cuadro de resultados, panel de residuos y preámbulo propio. |
| **Exportar** | PDF, PNG (300 ppp por defecto), SVG, `.tex` completo o fragmento `tikzpicture` para `\input{}` en tu informe. |
| **Propagación** | Calculadora de errores según la GUM, guardada en el proyecto. Sirve, por ejemplo, para obtener una magnitud a partir de la pendiente de un ajuste. |

Hay dos vistas: la **rápida** es instantánea y aproximada, y la **LaTeX** muestra el gráfico final. El panel **Resultados** entrega cada parámetro con su error, χ², χ²_red, p-valor, R², AIC/BIC y correlaciones, con botones para copiar la tabla en LaTeX.

### Cómo indicar el error de las mediciones

| Tipo | Significado |
|---|---|
| Sin error | No se dibujan barras. |
| Columna del Excel | Un error por medición. |
| Constante | El mismo σ para todas. |
| Porcentaje | σ = un % del valor medido. |
| Resolución del instrumento | σ = resolución / (2√3), según la GUM. |

### Qué método elegir

| Método de ajuste | Úsalo cuando… |
|---|---|
| **Automático** | No sabes cuál: decide según el modelo y los errores. |
| Mínimos cuadrados lineales | El modelo es lineal en los parámetros (rectas, polinomios). |
| Levenberg–Marquardt | Es el caso general no lineal. |
| Gauss–Newton | Es no lineal y los valores iniciales son buenos. |
| Nelder–Mead + LM | Los valores iniciales están lejos de la solución. |
| Varianza efectiva / ODR | Hay errores en x y en y; ODR es el tratamiento más riguroso. |

| Incertidumbre de parámetros | Úsala cuando… |
|---|---|
| **Matriz de covarianza** | Casi siempre. *Absoluta* si tus σ son confiables; *escalada por χ²_red* si no lo son. |
| Bootstrap | No quieres suponer errores normales. |
| Monte Carlo | Quieres propagar los σ de tus datos. |
| Jackknife | Quieres ver cuánto depende el resultado de cada punto. |
| Perfil de χ² | El modelo es muy no lineal: da errores asimétricos −σ/+σ. |

### Ejemplos incluidos

- **Archivo → Abrir ejemplo:** `imanes` (réplica de un gráfico de informe con dos curvas de referencia), `pendulo` (errores en x e y, banda de confianza y propagación de g), `hooke` (Excel con coma decimal y error por resolución) y `decaimiento` (eje logarítmico y errores asimétricos por perfil de χ²).
- **Archivo → Abrir datos de prueba:** 8 experimentos simulados, explicados en [datos_de_prueba/README.md](datos_de_prueba/README.md).

## Cómo escribir ecuaciones

La sintaxis es la misma en la aplicación y en la IA.

| Elemento | Cómo se escribe |
|---|---|
| Operaciones | `+ - * / ^` (también `**`). La multiplicación puede ir implícita: `2pi`, `2(x+1)`. |
| Funciones | `sin cos tan asin acos atan sinh cosh tanh exp ln log10 sqrt abs` |
| Constantes | `pi`, `e` |
| Logaritmo | ⚠️ **`log` es el logaritmo natural**, igual que `ln`. Para base 10, usa `log10`. |
| Ángulos | ⚠️ **En radianes.** Para grados: `sin(t*pi/180)`. |
| Potencias | `-x^2` es −(x²); `2^3^2` es 2⁹. |
| Nombres | `omega` → ω, `T0` → T₀, `T_teo` → T_teo (se convierten solos a LaTeX). |

Todo texto del gráfico se escribe en **LaTeX**: lo que no va entre `$…$` es texto normal, y las unidades van con siunitx (`[\unit{m/s^2}]`).

## Cómo leer los resultados

| Indicador | Interpretación |
|---|---|
| **χ²_red ≈ 1** | El modelo y los errores son coherentes. |
| **χ²_red ≫ 1** | Errores subestimados, o el modelo no describe los datos. |
| **χ²_red ≪ 1** | Errores sobrestimados. |
| **p-valor** | Probabilidad de un χ² igual o peor si el modelo es correcto; menos de 0,05 es sospechoso. |
| **R²** | Fracción de la variación de y que explica el modelo. Por sí solo no garantiza un buen ajuste. |
| **Residuos** | Deben repartirse al azar alrededor de 0. Si muestran una forma, el modelo no es el adecuado. |
| **\|ρ\| > 0,95** | Dos parámetros casi no se pueden separar con estos datos. |

**Redondeo (GUM):** la incertidumbre se da con 1 o 2 cifras significativas (regla del PDG) y el valor se redondea a la misma posición decimal: `9,793 ± 0,021`, `239 ± 4`.

## Usarlo con una IA

La IA llama a `fisgraf-cli` en vez de calcular por su cuenta, así que obtiene los mismos números que la aplicación y los gráficos con el mismo estilo LaTeX. Todo se ejecuta en tu computador. Detalles en [ia/README.md](ia/README.md).

**Instalador para Claude Desktop, Codex y Gemini CLI**, en PowerShell:

```powershell
irm https://raw.githubusercontent.com/malvarezdam/FisGraf/main/ia/instalar.ps1 | iex
```

Registra la herramienta en las apps que encuentre, guarda antes una copia `.bak` de cada configuración, y luego debes reiniciar la app.

**Plugin para Claude Code**, escribiendo en Claude Code:

```text
/plugin marketplace add malvarezdam/FisGraf
/plugin install fisgraf@fisgraf
```

| Dónde | Cómo |
|---|---|
| **Un solo proyecto de Claude Code** | Descomprime `FisGraf_Claude.zip` en la raíz del proyecto. |
| **ChatGPT** | Con **Codex**: ver [ia/chatgpt](ia/chatgpt/LEEME.md). |
| **Gemini** | Con **Gemini CLI**: ver [ia/gemini](ia/gemini/LEEME.md). |
| **Antigravity, Cursor, VS Code y otras** | Servidor MCP: `fisgraf-cli.exe` con el argumento `mcp`. También puedes pedirle al agente que lea y siga [`SKILL.md`](ia/claude/skills/fisgraf/SKILL.md). |

> Se necesita un agente que pueda ejecutar programas en tu computador con Windows. Los chats web (claude.ai, ChatGPT, Gemini) no pueden, aunque tengas una suscripción de pago. Por eso se usan Claude Code, Codex y Gemini CLI.

| La IA puede | Herramienta MCP | Comando |
|---|---|---|
| Ajustar un modelo | `ajustar_modelo` | `fisgraf-cli ajustar entrada.json` |
| Generar un gráfico (necesita LaTeX) | `generar_grafico` | `fisgraf-cli grafico proyecto.fisgraf.json` |
| Ver un JSON de ejemplo | `plantilla` | `fisgraf-cli plantilla ajustar` (o `grafico`) |
| Consultar el formato de un proyecto | `referencia_proyecto` | [`referencia.md`](ia/claude/skills/fisgraf/referencia.md) |

Para que la IA propague errores de una magnitud calculada, usa [FisErr](https://github.com/malvarezdam/FisErr), que tiene su propia skill.

## Cómo pedirle las cosas a la IA

La skill ya le explica a la IA cómo usar la herramienta, así que no necesitas escribir JSON ni comandos. Lo que la IA no puede adivinar son **los datos y las decisiones físicas de tu experimento**, y de eso depende que el resultado sea correcto.

Normalmente la IA reconoce sola estas tareas. Si no lo hace, agrega **«usa FisGraf»** al pedido.

### Lo que conviene incluir siempre

| Detalle | Cómo decirlo | Si lo omites |
|---|---|---|
| **Qué significa cada ±** | «σ estándar», «resolución de 1 mm» o «U expandida con k = 2». | La herramienta trabaja con la incertidumbre **estándar**. Si un ± es otra cosa y no lo aclaras, el error final queda mal. |
| **Dónde están los datos** | Ruta del archivo, hoja, columnas y primera fila: «hoja Mediciones, x en A, y en B, σy en C, desde la fila 2». | La IA tiene que suponer qué columna es cuál. |
| **Unidades** | Las de cada magnitud y las que quieres en el resultado. | Pueden mezclarse, por ejemplo cm con m. |
| **Ecuación exacta** | La fórmula, sin ambigüedad: «ln es natural, θ en grados». | Recuerda que `log` es natural y que los ángulos van en radianes. |
| **Decimales** | «Con punto decimal», si lo prefieres. | Se usa coma decimal. |

### Detalles importantes para ajustes

- **Di si confías en tus σ.** Si son confiables, pide **«covarianza absoluta»**. La herramienta usa por defecto la covarianza *escalada por χ²_red*, y la diferencia puede cambiar el error de los parámetros.
- **Nombra la variable independiente** y los parámetros: «ajusta `A*exp(-t/tau) + B`, con variable t».
- **En modelos no lineales, da valores iniciales** del orden correcto: «τ cerca de 5 s». Si no converge, pide `nelder_mead`.
- **Indica límites y parámetros fijos:** «B fijo en 0», «τ positivo».
- **Si hay error en x**, dilo y da su columna; puedes pedir **ODR**.
- **Pide el diagnóstico:** χ²_red, R², residuos y correlación entre parámetros.

### Detalles importantes para gráficos

- **Títulos de ejes con unidades:** «eje x: Tiempo t en s». Si quieres control total, escríbelos en LaTeX: `Tiempo $t$ [\unit{s}]`.
- **Qué debe aparecer:** barras de error, curva ajustada, R² en la leyenda, cuadro de resultados con la ecuación, panel de residuos, banda de confianza o curva teórica de referencia.
- **Formato y salida:** «PDF y PNG a 300 ppp», «fragmento tikzpicture para mi informe» y la carpeta de destino.
- **Estilo, si importa:** ancho en cm, proporción, fuente, escala logarítmica o posición de la leyenda.
- **Revisión:** pide que **mire la imagen** y compruebe que la leyenda y el cuadro no tapen datos.
- **Para retocarlo a mano:** pide que guarde el `.fisgraf.json` y ábrelo con FisGraf.

### Ejemplos de prompts

**Ajuste desde un Excel:**

```text
Con FisGraf, ajusta los datos de C:\lab\descarga.xlsx, hoja Mediciones:
t en la columna A, V en B y σV en C, desde la fila 2.
Modelo: V = A*exp(-t/tau) + B, con t como variable. Valores iniciales: A = 5,
tau = 10 y B = 0; tau debe ser positivo.
Los σV son confiables: usa covarianza absoluta. Dame A, tau y B con su error,
χ²_red, R² y la correlación entre parámetros, y dime si el modelo es adecuado.
```

**Gráfico para un informe:**

```text
Con FisGraf, haz un gráfico de los datos de ohm.csv (I en A, V en B, σV en C,
desde la fila 2), con barras de error y el ajuste V = R*I.
- Eje x: Corriente $I$ [\unit{A}]. Eje y: Voltaje $V$ [\unit{V}]
- Cuadro de resultados con la ecuación y R², y panel de residuos
- Coma decimal, ancho 12 cm, PDF y PNG a 300 ppp
Comprueba en la imagen que el cuadro no tape los datos, y deja también el
.fisgraf.json para retocarlo con la app.
```

### Antes de usar la respuesta

- Comprueba que los valores y σ que usó la IA sean los tuyos.
- Mira χ²_red y los residuos, no solo R².
- Si el resultado va en un informe, [cita la herramienta](#cómo-citar).

## Problemas frecuentes

| Problema | Solución |
|---|---|
| «no se encontró lualatex» | Instala MiKTeX y reinicia el programa. |
| La primera compilación tarda o se queda esperando | MiKTeX está instalando paquetes. En *MiKTeX Console → Settings*, elige «Always install missing packages». |
| «error de LaTeX en la línea N» | Revisa los textos del gráfico: escribe `\%` en vez de `%`, y `\_` para un guion bajo fuera de `$…$`. |
| «la celda Hoja1!B7 contiene «abc», que no es un número» | El rango incluye un encabezado o texto: empieza una fila más abajo. |
| El ajuste no converge | Acerca los valores iniciales, prueba Nelder–Mead + LM o pon límites a los parámetros. |
| La leyenda o el cuadro tapan los datos | Cambia su posición en *Estilo*. |
| «Parámetros en la ecuación: …» | Pulsa **Actualizar parámetros** (o **Detectar variables** en la pestaña Propagación). |
| El Excel cambió y no se ve | **Datos → Recargar**. |

## Cómo citar

Si usas FisGraf en un informe, artículo, tesis o presentación, cítalo así:

> Álvarez de Araya, M. (2026). *FisGraf* (v1.0) [Software]. https://github.com/malvarezdam/FisGraf

La app tiene el botón **Ayuda → Acerca de → Copiar cita**.

## Compilar desde el código

Requisitos: [Rust](https://rustup.rs) 1.85 o más nuevo, y [MiKTeX](https://miktex.org) o TeX Live para los gráficos (`lualatex`, y `pdftoppm` y `pdftocairo` para PNG y SVG). Paquetes LaTeX: `pgfplots`, `siunitx`, `amsmath` y, según la fuente elegida, `newtx`, `newpx`, `libertine`, `XCharter` o `FiraSans`. MiKTeX instala los que falten.

```bash
cargo run --release
```

```bash
cargo build --release -p fisgraf-cli
```

```bash
cargo test --workspace
```

La prueba de las 7 fuentes con los dos motores LaTeX tarda unos 2 minutos y se pide aparte:

```bash
cargo test --test render -- --ignored
```

| Script (doble clic) | Qué hace |
|---|---|
| `crear_ejecutable.bat` | `FisGraf.exe` en esta carpeta. |
| `crear_portable.bat` | `dist\FisGraf-portable.zip`. |
| `ia\crear_paquetes.bat` | Los zips de IA y `fisgraf-cli.exe` en `dist\`. |
| `manual\compilar.bat` | El manual en PDF, en español e inglés. |
| `crear_distribucion.bat` | Todo lo anterior: los archivos de una Release. |

| Carpeta | Contenido |
|---|---|
| `src/` | La aplicación y la biblioteca con toda la lógica: `data` (Excel y CSV), `model` (ecuaciones), `fit` (ajustes), `uncertainty`, `propagation`, `pipeline.rs`, `render` (pgfplots) y `gui`. |
| `tests/`, `examples/`, `datos_de_prueba/` | Pruebas (con la validación NIST), proyectos de ejemplo y experimentos simulados. |
| `ia/` | `fisgraf-cli` (comandos JSON y servidor MCP), la skill de Claude y las integraciones para ChatGPT y Gemini. |
| `manual/` | Fuente LaTeX del manual, sus PDF y el manual en Markdown. |
| `PLAN.md` | Arquitectura, decisiones e historial. |
