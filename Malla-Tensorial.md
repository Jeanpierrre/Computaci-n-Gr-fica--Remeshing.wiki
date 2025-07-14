> Refina la malla alineando los elementos con las **direcciones principales** de curvatura mediante tensores métricos \(K\). Ideal para modelos con detalles marcadamente direccionales (surcos, estrías, fibras).

---

## Tabla de contenidos
1. [Resumen del algoritmo](#resumen-del-algoritmo)  
2. [Clases implicadas](#clases-implicadas)  
3. [Codigo](#codigo)  
4. [Ejemplo de uso](#ejemplo-de-uso)  


---

## Resumen del algoritmo

1. **Cálculo del tensor métrico \(K\)**  
   - Para cada cara, se estiman curvaturas principales \(k_{max}, k_{min}\) → matriz 3×3.  
2. **Inicialización de clústeres**  
   - Se seleccionan semillas uniformes, **sin** ponderación por curvatura (a diferencia del adaptativo).  
3. **Función de energía anisotrópica**  
   - La energía de un clúster es la suma de cuadrados de energias individual
4. **Optimización iterativa**  
   - Centro del clúster \(c\) se obtiene resolviendo la ecuacion planteada 
5. **Reconstrucción** (`build`)  
   - Se generan vértices “estirados” en direcciones preferentes.  
6. **Exportación**  
   - OBJ final con elementos alineados a la morfología.

---

## Clases implicadas

| Clase | Rol |
|-------|-----|
| **`AnisoRemesher`** | Configura `opts.anisotropic=true`. |
| **`VCClusterAniso`** | Acumula tensores \(K\) y calcula centro anisotrópico. |
| **`VCClusterAniso::energy()`** | Implementa la métrica tensorial. |

---

## Codigo

### Cálculo de centro tensorial

```cpp
inline Vector3d VCClusterAniso::center() {
    if (sumK.determinant() == 0) return weightedSum / area;
    return sumK.inverse() * sumKPos;   // (ΣK)⁻¹ Σ(K·x)
}
```

### Energía anisotrópica

```cpp
double VCClusterAniso::energy() {
    Vector3d c = center();
    double E = 0.0;
    for (VCFace* f : items)
        E += (f->center - c).transpose() * f->K * (f->center - c);
    return E;
}
```

## Ejemplo de uso

```cpp
 {
        AnisoRemesher remesher(
            /* numCluster */ 1000,
            /* ringLevel  */ 2,
            /* validation */ false
        );
        remesher.input("../models/dragon.obj");
        remesher.start();
        remesher.build();
        remesher.output("../output/dragon_anisotropico.obj");
        remesher.stat();
    }
```

