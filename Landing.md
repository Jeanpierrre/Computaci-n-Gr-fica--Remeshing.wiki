# Backend de Remeshing 3D

_Backend para generar mallas optimizadas a partir de modelos OBJ, con cuatro estrategias de remeshing totalmente modulares._

---

## Índice rápido
| Sección                                 | ¿Qué encontrarás?                                    |
|-----------------------------------------|------------------------------------------------------|
| [1. Visión general](#1-visión-general)  | Objetivo y casos de uso                              |
| [2. Instalación](#2-instalación)        | Compila y ejecuta en ≤3 min                          |
| [3. Modos de remeshing](#3-modos-de-remeshing) | Tabla comparativa + enlaces                         |
| [4. CLI rápido](#4-cli-rápido)          | Ejemplos listos para copiar y pegar                  |
| [5. Arquitectura](#5-arquitectura)      | Estructura de carpetas y diagrama Mermaid            |

---

## 1. Visión general
Este motor procesa archivos `.obj`, aplica **vertex clustering** siguiendo una de cuatro variantes de remeshing y exporta la malla resultante:

| Variante                         | Propósito principal |
|---------------------------------|---------------------|
| **Malla Homogénea** (`uniform`) | Densidad constante (simplificación global) |
| **Malla Sensible a Curvatura** (`adaptive`) | Más resolución en zonas de alta curvatura |
| **Malla Tensorial** (`aniso`) | Refina según tensores métricos (direccionalidad) |
| **Malla Cuádrica-Tensorial** (`anisoquad`) | Combina métrica tensorial + error cuádruple |

---

## 2. Instalación
```bash

git clone https://github.com/<tu-usuario>/<repo>.git
cd <repo>
mkdir build && cd build
cmake ..
make -j$(nproc)      # genera el binario ./quadratic_remesh
```

## 3. Modos de remeshing
| Variante                       | Página wiki                                         | Flag CLI     |
|--------------------------------|-----------------------------------------------------|--------------|
| **Malla Homogénea**            | [`01_Malla_Homogénea`](wiki/01_Malla_Homogénea)     | `uniform`    |
| **Malla Sensible a Curvatura** | [`02_Malla_Sensible_a_Curvatura`](wiki/02_Malla_Sensible_a_Curvatura) | `adaptive`   |
| **Malla Tensorial**            | [`03_Malla_Tensorial`](wiki/03_Malla_Tensorial)     | `aniso`      |
| **Malla Cuádrica-Tensorial**   | [`04_Malla_Cuadrica_Tensorial`](wiki/04_Malla_Cuadrica_Tensorial) | `anisoquad` |

## 4. CLI rápido

```bash
# Sintaxis general
./quadratic_remesh <tipo> <input.obj> <output.obj> [numCluster] [ringLevel] [validation]


# 1) Malla Homogénea (uniforme)
./quadratic_remesh uniform meshes/bunny.obj outputs/bunny_uni.obj

# 2) Malla Sensible a Curvatura
./quadratic_remesh adaptive meshes/teapot.obj outputs/teapot_curv.obj 600 3 1

# 3) Malla Tensorial
./quadratic_remesh aniso meshes/dragon.obj outputs/dragon_tens.obj 800

# 4) Malla Cuádrica-Tensorial
./quadratic_remesh anisoquad meshes/armadillo.obj outputs/arm_quad.obj 300
```

## Arquitectura

- 📁 `meshes`: Contiene los objetos de prueba
- 📁 `output`: Contiene los objetos de salida
- 📁 `source`
- | 📄 `main.cpp`: Archivo principal
- | 📁 `remeshers`: Carpeta que contiene a los 4 tipos de remeshers Voronoi
- | | 📄 `UniformRemesher.h/.cpp`
- | | 📄 `AdaptiveRemesher.h/.cpp`
- | | 📄 `AnisoRemesher.h/.cpp`
- | | 📄 `AnisoQuadRemesher.h/.cpp`
- | 📁 `clustering`: núcleo algorítmico header-only
- | | 📄 `VCCluster.h`
- | | 📄 `VCClusterAniso.h`
- | | 📄 `VCClusterQuad.h`
- | | 📄 `VCClusterAnisoQuad.h`
- | | 📄 `VCFace.h / VCEdge.h`
- | | 📄 `VertexClustering.h`
- | 📁 `utils`: helpers matemáticos (Eigen)
- | | 📄 `vectores.h`



