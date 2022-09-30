### Funcionamiento General
El algoritmo destinado a realizar la paginación de la imagen esta contenido en una clase llamado ImagePagination, esta clase obtiene atributos básicos de la imagen y de los segmentos que quiero realizar. Además tanto el cliente como el servidor implementan esta clase para trabajar la imagen

### Funciones Específicas
La primera función importante es llamada separateImage() que opera sobre una variable Mat global que contiene la imagen dada por el cliente. La clase sabe previamente cuantos bloques debe generar y de que tamaño deben ser por lo tanto recorre la imagen realizando cortes usando la función que nos proporciona openCV llamada rect() que genera una copia de una sección específica de la imagen. Estos cortes que va realizando los guarda en una estructura de datos dinámica llamada vector.

![image](https://user-images.githubusercontent.com/82533619/193183914-22b02aca-08ed-4318-bc60-8a7fbbd22c50.png)

La segunda función fundamental para el código de paginación es remakeImage() que toma los bloques dentro del vector y arma de nuevo la imagen. Esta función recorre cada uno de los bloques, recorre cada uno de los píxeles  de los bloques obteniendo el valor RGB (usando vec3b de openCV), guarda su valor y luego se lo asigna a la imagen original (la colorea de nuevo básicamente). Repite este proceso para cada uno de los bloques hasta que la imagen rearmada queda completamente coloreada. 

![image](https://user-images.githubusercontent.com/82533619/193186174-d3f91501-5c88-4c96-b55d-4ee017800e7b.png)
