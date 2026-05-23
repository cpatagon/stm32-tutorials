# Semihosting en STM32CubeIDE con FreeRTOS (STM32F446RE)

> **Referencia:** AN4989 → STM32 Microcontroller Debug Toolbox → §7.4.3 STM32CubeIDE

---

## Objetivo

Usar `printf()` sin UART, enviando mensajes directamente al **Debugger Console** mediante Semihosting.

```
STM32 → ST-Link → OpenOCD/GDB → STM32CubeIDE Console
```

---

## ¿Qué es Semihosting?

Semihosting permite que el microcontrolador use recursos del computador anfitrión a través del debugger: `printf()`, acceso a archivos, E/S estándar, etc.

### Ventajas y limitaciones

| ✅ Ventajas | ❌ Limitaciones |
|------------|----------------|
| Depuración rápida sin hardware extra | Ralentiza la ejecución |
| No requiere UART | Detiene temporalmente el procesador |
| Fácil de configurar | Afecta tiempos del scheduler en FreeRTOS |
| | Solo funciona en modo **Debug** |

> **Alternativas para producción:** SWV/ITM · UART · SEGGER RTT

---

## Paso 1 — Excluir `syscalls.c`

CubeMX genera automáticamente `Core/Src/syscalls.c`, que **conflictúa** con `rdimon`.

1. Ir a **Project Explorer**
2. Clic derecho sobre `Core/Src/syscalls.c`
3. Seleccionar **Resource Configurations → Exclude from Build**
4. Marcar **Debug** y **Release** → Aceptar

El archivo quedará atenuado (gris) en el árbol del proyecto.

---

## Paso 2 — Agregar la biblioteca `rdimon`

1. Ir a **Project → Properties → C/C++ Build → Settings**
2. Seleccionar **MCU/MPU GCC Linker → Libraries**
3. Agregar: `rdimon`

Esto incluye el flag `-lrdimon` en el comando de enlazado.

---

## Paso 3 — Eliminar `nosys.specs`

1. Ir a **MCU/MPU GCC Linker → General**
2. En **System calls**, cambiar:
   - ~~`Minimal implementation (--specs=nosys.specs)`~~
   - → **`Do not use system calls from library`**

Esto elimina el flag `--specs=nosys.specs`.

---

## Paso 4 — Agregar `rdimon.specs` manualmente

1. Ir a **MCU/MPU GCC Linker → Miscellaneous**
2. En **Other flags**, agregar:

```
-specs=rdimon.specs
```

> ⚠️ Usar `-specs` (un guion), **no** `--specs` (dos guiones).

---

## Paso 5 — Limpiar y recompilar

```
Project → Clean
Project → Build Project
```

### Verificación del build

Al final del log deben aparecer:

```
-lrdimon
-specs=rdimon.specs
```

Y **no** debe aparecer:

```
--specs=nosys.specs
```

---

## Paso 6 — Inicializar Semihosting en `main.c`

Declarar la función externa antes de `main()`:

```c
extern void initialise_monitor_handles(void);
```

Llamarla al inicio de `main()`, antes de cualquier `printf()`:

```c
int main(void)
{
    HAL_Init();

    initialise_monitor_handles();   // ← habilita semihosting

    printf("Inicio correcto\r\n");

    // ...resto del código
}
```

---

## Paso 7 — Configurar el Debugger (OpenOCD)

1. Ir a **Run → Debug Configurations**
2. Seleccionar la configuración **ST-Link OpenOCD**
3. Ir a la pestaña **Startup**
4. Agregar el comando:

```
monitor arm semihosting enable
```

---

## Paso 8 — Ejecutar en modo Debug

> ❌ **No usar** `Run` — los `printf()` no funcionarán.  
> ✅ **Usar** `Debug`

Al iniciarse aparecerá la ventana **Confirm Perspective Switch** → seleccionar **Switch**.

Luego presionar **Resume** (`F8`) o el botón ▶ para ejecutar.

---

## Paso 9 — Abrir la consola

1. Ir a **Window → Show View → Console**
2. Los mensajes aparecerán en el panel **Debugger Console**

```
Inicio correcto
```

---

## Ejemplo con FreeRTOS

```c
void StartDefaultTask(void *argument)
{
    for(;;)
    {
        printf("Task viva\r\n");
        osDelay(1000);
    }
}
```

**Salida esperada:**

```
Task viva
Task viva
Task viva
...
```

---

## Comportamiento normal durante Debug

| Mensaje en consola | Significado |
|--------------------|-------------|
| `semihosting` | Configuración correcta en OpenOCD |
| `halted due to breakpoint` | Normal en sesión Debug |

---

## Checklist de configuración final

- [ ] `syscalls.c` excluido del build
- [ ] `rdimon` agregado en Libraries
- [ ] `nosys.specs` eliminado
- [ ] `-specs=rdimon.specs` en Miscellaneous flags
- [ ] `initialise_monitor_handles()` llamado en `main()`
- [ ] `monitor arm semihosting enable` en Startup del Debugger
- [ ] Proyecto ejecutado en modo **Debug** (no Run)
- [ ] `printf()` visible en Debugger Console

---

## Resumen del flujo

```
syscalls.c excluido
       ↓
rdimon agregado + nosys eliminado
       ↓
-specs=rdimon.specs en flags
       ↓
initialise_monitor_handles() en main()
       ↓
"monitor arm semihosting enable" en OpenOCD Startup
       ↓
Debug → Resume → Debugger Console
```