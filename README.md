## Análisis Estructural con Python

## Entorno virtual

Crear entorno virtual:

```bash
python -m venv <nombre-entorno>
```

Activar entorno virtual:

```bash
.\<nombre-entorno>\Scripts\Activate.ps1
```

Instalar librerías del programa en el entorno virtual:

```bash
pip install -r requirements.txt
```

Desactivar entorno virtual:

```bash
deactivate
```

## Uso básico de la librería `anastruct` en Python

1. Importar `anastruct` y el método `SystemElements()`:

```python
from anastruct import SystemElements
se = SystemElements()
```

2. Definir las coordenadas de los nodos, para identificar el nodo inicial y final de nuestros elementos:

* Nodo 1: [0, 0]
* Nodo 2: [3, 4]
* Nodo 3: [8, 4]

```python
ss.add_element([[0, 0], [3, 4]]) # Elemento 1
ss.add_element([[3, 4], [8, 4]]) # Elemento 2
```

3. Definimos una escala, y le decimos que nos muestre la estructura que estamos creando:

```python
scale = 0.60
ss.show_structure(scale=scale)
```

4. Debemos identificar que tipo de reestricciones tiene nuestra estructura:

* Nodo 1: APOYO FIJO "HINGED"
* Nodo 2 APOYO EMPOTRADO "FIXED"

```python
se.add_support_hinged(1)
se.add_support_fixed(3)
```

5. El **Elemento 2** tiene una carga distribuida de 10 kg/m en sentido de **-Y**.

Habiendo definido todas las condiciones de nuestro sistema, le pediremos que lo resuelva y que nos lo muestre:

```python
se.q_load(element_id=2, q=-10)
se.solve()
se.show_structure(scale=scale)
```

6. Ahora, podremos visualizar las **Fuerzas de Reacciones en los Apoyos**:

```python
ss.show_reaction_force(scale=scale)
```

7. El diagrama de **Fuerzas Axiales**:

```python
ss.show_axial_force(scale=scale)
```

8. El diagrama de **Fuerzas Cortantes**:

```python
ss.show_shear_force(scale=scale)
```

9. El diagrama de **Momentos Flectores**:

```python
ss.show_bending_moment(scale=scale)
```

10. El diagrama de **Desplazamientos**:

```python
ss.show_displacement(scale=scale)
```

11. Y muchos otros resultados más.