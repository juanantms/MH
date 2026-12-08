# 🧬 Metaheurísticas

**Grado en Ingeniería Informática · Universidad de Granada · Curso 2021/22**

![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![Optimización](https://img.shields.io/badge/optimización-combinatoria-555)

Resolución del **Problema de la Mínima Dispersión Diferencial (MDD)** con distintas metaheurísticas: elegir *m* elementos de un conjunto de *n* para que las distancias entre ellos sean lo más homogéneas posible.

Todas las prácticas se evalúan sobre **50 instancias GKD-b de la MDPLIB** (*n* entre 25 y 150, *m* entre 2 y 45).

## 📚 Prácticas

| Práctica | Algoritmos |
| --- | --- |
| [**P1 · Búsqueda local y greedy**](P1) | Greedy · Búsqueda local (BL) |
| [**P2 · Algoritmos basados en poblaciones**](P2) | Genéticos generacionales (AGG) y estacionarios (AGE) con cruce uniforme y por posición · Algoritmos meméticos (AM) |
| [**P3 · Búsquedas por trayectorias**](P3) | Enfriamiento simulado (ES) · Búsqueda multiarranque básica (BMB) · Búsqueda local reiterada (ILS) · ILS con enfriamiento simulado (ILS-ES) |
| [**Práctica final · BBO**](BBO) | *Biogeography-based optimization*, una metaheurística no vista en clase, adaptada al MDD e hibridada con búsqueda local |

### Práctica final · Biogeography-based optimization

El BBO es un algoritmo evolutivo inspirado en cómo migran las especies entre islas:

- Cada **hábitat** es una solución: una cadena binaria de tamaño *n* con *m* unos.
- Su **índice de idoneidad (HSI)** es mejor cuanto menor es la dispersión.
- Los hábitats buenos **emigran** componentes hacia los peores, y los peores los **reciben**, con tasas de migración λ y μ.
- Se mantiene una élite por generación y se aplica **búsqueda local** para refinar las soluciones (versión híbrida).

```bash
cd BBO/software
mkdir -p bin lib obj
make
./script.sh    # ejecuta el BBO sobre las 50 instancias y guarda los resultados en BBO.txt
```

📄 Cada práctica incluye su documentación en PDF con el análisis de resultados.

## 📁 Estructura

```
MH/
├── P1/ P2/ P3/   Código fuente (FUENTES) y documentación de cada práctica
└── BBO/          Práctica final: código, instancias, documentación y tablas de resultados
```
