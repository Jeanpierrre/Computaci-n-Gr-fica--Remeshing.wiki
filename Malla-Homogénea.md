> Genera una malla con densidad constante; útil para modelos donde la curvatura es relativamente uniforme o cuando se busca simplicidad geométrica.

---

## Tabla de contenidos
1. [Resumen del algoritmo](#resumen-del-algoritmo)  
2. [Clases implicadas](#clases-implicadas)   
3. [Codigo](#codigo)  
4. [Ejemplo de uso](#ejemplo-de-uso)  


---


## Resumen del algoritmo

1. **Carga del OBJ**  
   - Se construye `VertexGroup` con todos los vértices y sus vecindades.  
2. **Inicialización de clústeres**  
   - Se crean `numCluster` instancias de `VCCluster` equiespaciadas en la malla.  
3. **Iteración de agrupamiento (k-means-like)**  
   - Cada cara (`VCFace`) se asigna al clúster más cercano según distancia euclidiana pura.  
4. **Ajuste de vértices**  
   - El nuevo vértice representativo se ubica en el **centroide** del clúster.  
5. **Reconstrucción** (`VertexClustering::build`)  
   - Se genera la nueva topología respetando conectividades originales.  
6. **Exportación**  
   - Resultado en `*.obj`, listo para visualización o pipeline posterior.

---


## Clases implicadas

| Clase | Rol |
|-------|-----|
| **`UniformRemesher`** | Fachada pública; configura `opts` con `adaptive=false`, `anisotropic=false` y delega todo a `VertexClustering`. |
| **`VertexClustering`** | Orquestador del algoritmo (input → start → build → output). |
| **`VCCluster`** | Contenedor de caras; aquí la energía es el área total del clúster (baja complejidad). |
| **`VCFace` / `VCEdge`** | Primitivas topológicas básicas. |

---

## Codigo

### Creacion del Remesher:

```cpp
UniformRemesher rem(numCluster /*400*/, ringLevel /*2*/, validation /*false*/);

```
### Constructor:

```cpp
inline Vector3d VCCluster::center() {
    return weightedSum / area;  // puro centroide
}
```

## Ejemplo de uso:

```cpp
 {
        UniformRemesher remesher(
            /* numCluster */ 800,
            /* ringLevel  */ 2,
            /* validation */ false
            // semilla por defecto = time(nullptr)
        );
        remesher.input("../models/dragon.obj");
        remesher.start();
        remesher.build();
        remesher.output("../output/dragon_uniform.obj");
        remesher.stat();
    }
```

### Salida esperada:

```pgsql
start to rebuild the mesh from the clusters
Done, uses 0.143 s for building.
angle min: 15.2
angle less than 30: 12.5%
file saved in outputs/bunny_homo.obj
```

