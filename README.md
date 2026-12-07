# Distribution network design · Mosel / FICO Xpress

Individual coursework project, B.Sc. Logistics Engineering (Facility Location, 2021).

A company launching an electronic product in new regions must decide where to open warehouses and how to serve 30 cities. There are 6 candidate sites; most sites offer several warehouse sizes (14 options in total), each with its own capacity and fixed cost.

## Model (`NetworkDesign.mos`)

Capacitated fixed-charge facility location with mutually exclusive size options:

```
min  Σ_ij c_ij x_ij + Σ_i f_i y_i
s.t. Σ_{i ∈ options(s)} y_i ≤ 1        ∀ site s      (at most one size per site)
     Σ_j x_ij ≤ a_i y_i                ∀ option i    (capacity only if open)
     Σ_i x_ij = b_j                    ∀ city j      (meet demand)
     y_i ∈ {0,1}, x_ij ≥ 0
```

with `c_ij = km_ij · α` (cost per unit per km). The model prints total, fixed and transport cost, the flows from each open warehouse, and writes the flow matrix to `resultados.txt`.

## Data

`data.txt` is a **synthetic instance** with the same structure as the course case (6 sites, 14 options, 30 cities). The original case data is not included.

---

**ES:** Proyecto individual de Ingeniería en Logística. Modelo de localización con capacidad y costo fijo en Xpress: qué almacén abrir en cada sitio (una sola opción de tamaño por sitio) y cómo abastecer a 30 ciudades al menor costo. Los datos incluidos son sintéticos.
