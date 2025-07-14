> Variante híbrida que **minimiza simultáneamente** el error cuadrático (QEM) y alinea los elementos con las direcciones principales de curvatura mediante tensores métricos.  
> Combina la fidelidad geométrica de los **Quadric Error Metrics** con la direccionalidad de la **malla tensorial**.


---

## Tabla de contenidos
1. [Resumen del algoritmo](#resumen-del-algoritmo)  
2. [Clases implicadas](#clases-implicadas)   
3. [Codigo](#codigo)  
4. [Ejemplo de uso](#ejemplo-de-uso)  


---

## Resumen del algoritmo

1. **Cálculo del tensor \(K\)** — igual que en la malla tensorial.  
2. **Construcción de matrices cuádricas \(E\)** — una por cara (plano × planoᵀ).  
3. **Inicialización híbrida**  
   - Semillas uniformes; cada clúster acumula **\(K\)** y **\(E\)**.  
4. **Función de energía dual**  
5. **Resolución del centro óptimo**  
6. **Iteración hasta converger** (habitualmente 2–3 pasadas).  
7. **Reconstrucción y exportación**.

---


## Clases implicadas

| Clase | Rol |
|-------|-----|
| **`AnisoQuadRemesher`** | Fachada; fija `anisotropic=true` y `quadMetric=true`. |
| **`VCClusterAnisoQuad`** | Hereda de `VCClusterAniso` **y** `VCIQuad`; mezcla métricas \(K\) y \(E\). |
| **`VCIQuad`** | Interface con `solveQuadMetric()` (minimiza QEM). |

---

## Codigo

### Cálculo del centro híbrido

```cpp
inline Vector3d VCClusterAnisoQuad::center() {
    Matrix3d A = sumK + sumE.head<3>().leftCols<3>();   // ΣK + ΣE(3×3)
    if (A.determinant() == 0) return VCClusterAniso::center(); // fallback
    Vector3d b = sumKPos;                               // Σ(K·x)
    return A.inverse() * b;
}

### Energía dual


```cpp
double VCClusterAnisoQuad::energy() {
    Vector3d c = center();
    double E_total = 0.0;
    for (VCFace* f : items) {
        Vector3d d = f->center - c;
        double e_tensor = d.transpose() * f->K * d;
        double e_quad   = (Vector4d(c(0), c(1), c(2), 1).transpose() *
                          f->E * Vector4d(c(0), c(1), c(2), 1));
        E_total += e_tensor + e_quad;
    }
    return E_total;
}

## Ejemplo de uso

```cpp
 {
        AnisoQuadRemesher remesher(
            /* numCluster */ 300,
            /* ringLevel  */ 2,
            /* validation */ false
        );
        remesher.input("meshes/entrada.obj");
        remesher.start();
        remesher.build();
        remesher.output("outputs/entrada_aniso_quad.obj");
        remesher.stat();
    }
```

```
```