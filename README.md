# ¿Cuánto vale tu voto el 29N?

Mapa interactivo de España que muestra cuánto pesa el voto de un elector en cada provincia al elegir diputados al Congreso en las elecciones generales del 29 de noviembre de 2026. Madrid se toma como referencia (valor 1). Un elector de Teruel tiene unas 4,1 veces más representación que uno de Madrid.

Versión publicada: https://andresrubio.github.io/cuanto-vale-tu-voto/

## Cómo se calcula

Valor = (electores por escaño en Madrid) ÷ (electores por escaño en la provincia).

- Electores: censo total (residentes en España y en el extranjero) publicado por el INE el 9 de octubre de 2026, 38.728.356 en total.
- Escaños: Real Decreto 806/2026 (Madrid 38, Cádiz 8; el resto igual que en 2023).

Solo mide el peso del censo. No tiene en cuenta el efecto de la ley D'Hondt ni la participación.

Mapa: obra derivada de BDLJE [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es) [ign.es](https://www.ign.es) (Instituto Geográfico Nacional), a partir del fichero [spain-provinces.geojson](https://github.com/codeforgermany/click_that_hood/blob/main/public/data/spain-provinces.geojson) de click_that_hood (Code for America, MIT), simplificado y con Canarias desplazada.

## Uso

Es una sola página HTML sin dependencias externas. Ábrela en el navegador o sírvela con cualquier servidor estático.
