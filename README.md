# Post-Contenido 1 — Unidad 10: Memorias del Computador
**Arquitectura de Computadores — Ingeniería de Sistemas — UFPS 2026**
**Juan Rincon**

---

## Objetivo
Implementar y ejecutar un benchmark en C que mide la latencia de acceso 
a memoria para arrays de distintos tamaños, observando empíricamente el 
efecto de la jerarquía de caché (L1, L2, L3, RAM) sobre el rendimiento 
de los programas, interpretando los resultados en función de localidad 
espacial, líneas de caché y cache miss.

---

## Entorno de Compilación
- **Sistema operativo:** Ubuntu 22.04 LTS (WSL2 sobre Windows)
- **Compilador:** gcc 11.x
- **Flags usados:** `-O0` (optimización deshabilitada para evitar que el 
compilador elimine los accesos a memoria)

---

## Checkpoint 1 — Topología de Caché del Procesador

Comando ejecutado:
```bash
for i in 0 1 2 3; do
  echo -n "Cache level $i: "
  cat /sys/devices/system/cpu/cpu0/cache/index${i}/size 2>/dev/null || echo "N/A"
done
```

Resultados obtenidos en este sistema:
![Salida del comando de caché](Capturas/CKP1.PNG)

Estos tamaños determinan los puntos de inflexión que se observan en el 
benchmark: cuando el array supera cada nivel, la latencia aumenta.

---

## Pasos de Ejecución

### 1. Crear directorio de trabajo
```bash
mkdir -p ~/u10post1 && cd ~/u10post1
```

### 2. Compilar el benchmark
```bash
gcc -O0 -o cache_bench cache_bench.c
```

### 3. Ejecutar
```bash
./cache_bench
```

---

## Checkpoint 2 — Acceso Secuencial (ns/byte)

![Tabla de resultados secuencial](Capturas/CKP2.PNG)

Se observan claramente 3 saltos de latencia:
- **L1 → L2:** al superar ~32KB la latencia sube de ~0.9 a ~2.3 ns/byte
- **L2 → L3:** al superar ~256KB la latencia sube de ~2.5 a ~4.1 ns/byte
- **L3 → RAM:** al superar ~8MB la latencia sube de ~4.3 a ~8.7 ns/byte

Esto confirma que el acceso secuencial aprovecha la **localidad espacial**: 
el procesador precarga líneas de caché contiguas, minimizando los cache miss 
mientras el array cabe en cada nivel.

---

## Checkpoint 3 — Acceso Secuencial vs Aleatorio

![Comparativa secuencial vs aleatorio](Capturas/CKP3.PNG)

### Análisis

**Arrays pequeños (≤ L1 ~32KB):**
El acceso aleatorio tiene latencia similar al secuencial porque todos los 
datos caben en L1. Aunque no hay localidad espacial, los datos ya están 
en caché y los accesos son rápidos.

**Arrays medianos (L2/L3, 64KB–8MB):**
El acceso aleatorio genera **cache miss** en casi cada acceso. El 
procesador no puede predecir el siguiente elemento a leer, por lo que 
debe buscarlo en niveles superiores de caché, aumentando drásticamente 
la latencia.

**Arrays grandes (> ~1–2MB, región RAM):**
Además del cache miss, aparece el **TLB miss**: el Translation Lookaside 
Buffer (que traduce direcciones virtuales a físicas) no puede contener 
todas las páginas del array, añadiendo una penalización adicional en cada 
acceso aleatorio.

**Conclusión:** La localidad espacial es fundamental para el rendimiento. 
El acceso secuencial permite que el hardware prefetche datos correctamente, 
mientras que el acceso aleatorio destruye esta ventaja y expone la 
diferencia real de velocidad entre L1, L2, L3 y RAM.

---

## Archivos del repositorio
- `cache_bench.c` — Código fuente del benchmark
- `README.md` — Este archivo
- `Capturas/` — Capturas de los checkpoints