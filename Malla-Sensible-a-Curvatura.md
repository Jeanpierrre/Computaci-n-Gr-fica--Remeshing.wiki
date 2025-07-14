> Aumenta la densidad de la malla en zonas de alta curvatura y la reduce donde la superficie es casi plana, optimizando polígonos y manteniendo detalle.

---

## Tabla de contenidos
1. [Resumen del algoritmo](#resumen-del-algoritmo)  
2. [Clases implicadas](#clases-implicadas)  
3. [Codigo](#codigo)  
4. [Ejemplo de uso](#ejemplo-de-uso)  


---

## Resumen del algoritmo

1. **Estimación de curvatura**  
   - `calcCurvature()` ajusta un polinomio cuadrático local y calcula curvatura gaussiana/media.  
2. **Inicialización adaptativa**  
   - Se pondera la probabilidad de que cada cara sea “semilla” según su curvatura → regiones curvas reciben más clústeres.  
3. **Iteración de clustering**  
   - Distancia métrica = distancia euclidiana × **peso de curvatura**.  
4. **Ajuste de vértices**  
   - Centroide ponderado por área (caro → más peso).  
5. **Reconstrucción** (`build()`)  
   - Se reconstruye respetando los clusters de mayor resolución en zonas curvas.  
6. **Exportación**  
   - OBJ final con densidad variable.

---

## Clases implicadas

| Clase | Rol |
|-------|-----|
| **`AdaptiveRemesher`** | Configura `opts.adaptive=true`; lanza el proceso. |
| **`VertexClustering`** | Ejecuta la lógica, activando `calcCurvature()`. |
| **`VCCluster`** | Igual que en homogénea, pero la elección de caras depende de curvatura. |

---

## Codigo

### Calculo de curvatura

```cpp
// VertexClustering::localCurvature()
double VertexClustering::localCurvature(const std::vector<double>& poly,
                                        Vector2d& egs, Matrix2d& evs)
{
    // Ajuste polinómico y autovalores → egs[0] = k_min, egs[1] = k_max
    // Mayor egs ⇒ zona altamente curva.
}
```

### Ponderacion

```cpp
void VertexClustering::initClusters(std::vector<VCEdge>& edges) {
    // ... seleccionar semillas ...
    double probability = curvaturaCara / curvaturaTotal;
    if (randUniform() < probability) asignarCaraComoCluster(seed);
}
```

## Ejemplo de Uso

```cpp
    {
        AdaptiveRemesher remesher(
            /* numCluster */ 500,
            /* ringLevel  */ 3,
            /* validation */ true
        );
        remesher.input("meshes/entrada.obj");
        remesher.start();
        remesher.build();
        remesher.output("outputs/entrada_adaptativo.obj");
        remesher.stat();
    }
```