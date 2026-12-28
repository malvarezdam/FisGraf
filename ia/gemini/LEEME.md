# FisGraf para Gemini

FisGraf © 2026 Martín Álvarez de Araya. Uso gratuito citando al autor ([LICENSE](../../LICENSE)).

Con esto, **Gemini CLI** (la terminal de Gemini, gratis con una cuenta de Google) puede usar FisGraf como herramienta para ajustar modelos a datos y crear gráficos científicos.

> **Nota:** la app web y el chat de Gemini (gemini.google.com) no pueden ejecutar programas en tu computador. Para eso está Gemini CLI.

## Instalación automática

En PowerShell:

```powershell
irm https://raw.githubusercontent.com/malvarezdam/FisGraf/main/ia/instalar.ps1 | iex
```

Si ya usaste Gemini CLI al menos una vez (existe `%USERPROFILE%\.gemini`), el instalador registra el servidor `fisgraf` en `%USERPROFILE%\.gemini\settings.json`. Antes guarda una copia `.bak`.

## Como extensión de Gemini CLI

1. Descarga **FisGraf_Gemini.zip** de la [última versión](https://github.com/malvarezdam/FisGraf/releases/latest) y descomprímelo.
2. Instala la carpeta `fisgraf`:

   ```powershell
   gemini extensions install "C:\ruta\a\fisgraf"
   ```

   Si tu versión de Gemini CLI no acepta rutas locales, usa `gemini extensions link "C:\ruta\a\fisgraf"`, o el método manual de abajo.

La extensión trae el ejecutable, la configuración del servidor (`gemini-extension.json`) y las instrucciones para Gemini (`GEMINI.md`).

## Manual

Descarga **fisgraf-cli.exe** y guárdalo, por ejemplo, como `C:\Users\TU_USUARIO\.fisgraf\fisgraf-cli.exe`. Después agrega esto a `%USERPROFILE%\.gemini\settings.json`:

```json
{
  "mcpServers": {
    "fisgraf": {
      "command": "C:\\Users\\TU_USUARIO\\.fisgraf\\fisgraf-cli.exe",
      "args": ["mcp"],
      "timeout": 300000
    }
  }
}
```

Comprueba con `/mcp` dentro de Gemini CLI que aparece `fisgraf` con sus 4 herramientas. Después pídele, por ejemplo: «ajusta los datos de medidas.csv a una exponencial y dame τ con su error».
