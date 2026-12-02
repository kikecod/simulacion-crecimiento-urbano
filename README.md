# Simulación del crecimiento urbano con autómatas celulares

Página web interactiva del **Escenario D (crecimiento urbano)** del Examen Parcial 3 de Simulación de Sistemas.

Modela cómo una ciudad se expande sobre una cuadrícula de 10 × 10 y cómo las áreas protegidas y agrícolas frenan ese crecimiento.

## El modelo

- **Estados:** 0 disponible, 1 urbanizado, 2 protegido, 3 agrícola.
- **Vecindad de Moore** (8 vecinas) con bordes fijos y actualización síncrona.
- **Reglas** (U = vecinas urbanizadas):
  - Un terreno disponible se urbaniza si U ≥ 2.
  - Un terreno agrícola se urbaniza si U ≥ 3.
  - Lo urbanizado y lo protegido nunca cambian.
- **Experimentos:**
  - 1: sin áreas protegidas.
  - 2 y 3a: 15 protegidas dispersas, sorteadas con semilla 42.
  - 3b: 15 agrupadas en un bloque.
  - 3c: 15 en barrera.

## Qué ofrece la página

- **Ciudad 3D:** las parcelas urbanizadas son casas y edificios, las protegidas bosque, las agrícolas cultivos y las disponibles terreno baldío.
- **Plano:** la cuadrícula clásica, con el valor de U en cada parcela.
- Reproducción paso a paso, indicadores, gráfico de evolución e inspector de parcelas.
- Comparación de los cinco experimentos.
- Modo libre para dibujar un mapa propio.
- Tema claro, oscuro o según el sistema.

La página es un solo archivo (`index.html`), no necesita instalación y funciona sin conexión.

## Integrantes

- Nohemy Ruth Mamani Apaza
- Enrique Rafael Fernandez Chiri
