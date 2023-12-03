## Historias de Usuario desarrolladas en el sprint 3

**NOTA:** Las historias [HU03](https://github.com/santiagomd11/Vinilos-Mobile/wiki/HU03) y [HU04](https://github.com/santiagomd11/Vinilos-Mobile/wiki/HU04) ya fueron desarrolladas en el [sprint 1](Sprint-1) y las [HU01](HU01), [HU02](HU02) y [HU07](HU07) en el [sprint 2](Sprint-2) las cuales encontrará su respectiva descripción en cada una de las secciones indicadas, aquí solo encontrará las del sprint 3 [HU05](HU05), [HU06](HU06) y [HU08](HU08)

En resumen se desarrollaron un **total** de **8 historias de usuario**, repartidas de la siguiente manera:
* Sprint 1: 2 historias de usuario
* Sprint 2: 3 historias de usuario
* Sprint 3: 3 historias de usuario

| Id   | Nombre                                      | Descripción                                                              |
| ---- | ------------------------------------------- | ------------------------------------------------------------------------ |
| [HU05](HU05) | Consultar listado de coleccionistas  | Como usuario visitante, quiero consultar el listado de coleccionistas para seleccionar el que más me interese. |
| [HU06](HU06) | Consultar la información detallada de coleccionista | Como usuario visitante, quiero ver el detalle de un coleccionista para conocer sus gustos musicales. |
| [HU08](HU08) | Asociar tracks con un álbum   | Como coleccionista, quiero agregar tracks a un álbum para actualizar el catálogo. |

## Diseño UI

Enlace: [https://www.figma.com/file/Xz8yA4ApPuRPIrTHUFW80f/Vinilos?type=design&node-id=24%3A468&mode=design&t=mFO9sAlizLteC79Y-1](https://www.figma.com/file/Xz8yA4ApPuRPIrTHUFW80f/Vinilos?type=design&node-id=24%3A468&mode=design&t=mFO9sAlizLteC79Y-1)


## Documento de arquitectura: 
Enlace: https://uniandes-my.sharepoint.com/:b:/g/personal/vs_montano_uniandes_edu_co/EdxJs24WLMNJp38e09jRvtEBjHy0JGSWxBZXcabVkksaVA


## Estrategia de pruebas:
Enlace: https://uniandes-my.sharepoint.com/:b:/g/personal/vs_montano_uniandes_edu_co/ESqy-5XDvpZHlh8QI_JHKKsB5QYTgZV3HruLnxITaAuINA

## Burdown chart 

![image](https://github.com/santiagomd11/Vinilos-Mobile/assets/76823894/a4af451f-dada-4540-be45-a7c67a797778)


## APK

https://github.com/santiagomd11/Vinilos-Mobile/blob/release-sprint-3-beta/app/release/app-release.apk

## Resultados de las pruebas con lo desarrollado del sprint 1, 2 y 3:

En la siguiente imagen se puede observar que las 25 pruebas en espresso se ejecutan y pasan correctamente

![image](https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/c24d9f31-b2a3-4ec9-8f3e-5c753ce84061)

## Resultados del perfilamiento de la app

- Características el dispositivo virtual utilizado para las pruebas

![image](https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/e05e9d0e-595d-43c9-af44-6a00dc0aa28e)

- Pruebas de perfilamiento:

En esta prueba de perfilamiento realizada durante 1 hora y 8 minutos se puede observar el cumplimiento del objetivo propuesto en la estrategia de pruebas de no superar el 60% del consumo con la aplicación ejecutándose en el dispositivo móvil y accionando sobre las funcionalidades desarrolladas en el sprint 3. Los puntos rojos que corresponde a la ejecución de cada una de las funcionalidades de la app móvil vinilos demostraron que los resultados arrojados son bastante favorables, el consumo de CPU se mantiene inferior al 35%, y la RAM de 1500 MB asignados solo se está consumiendo menos de 128 MB y el consumo de energía es liviano, todo esto junto con los otros procesos que está corriendo el dispositivo a la vez. Estos resultados muestran que la app está en óptimas condiciones para no fallar en un dispositivo con recursos algo limitados. Destacando el uso de optimizaciones dentro de la app y de buenas prácticas de memoria como el RecyclerView.

Con lo anterior se puede concluir que la aplicación móvil desarrollada cumple satisfactoriamente con el buen desempeño que debe tener una aplicación. Adicionalmente al ejecutarse una segunda prueba de perfilamiento con todas las funcionalidades de la app, se tuvo una combinación de los resultados mostrados acá, junto con los del sprint 2, el cual sigue cumpliendo la no superación del 60% del consumo.

![image](https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/9b09abd6-de87-4921-aae7-3c163446e5d5)


## Estrategias utilizadas para el uso de buenas prácticas de memoria:

Las siguientes fueron las estrategias usadas en la app vinilo con el fin de hacer buen uso sobre la memoria del dispositivo y que también se tuvieron en cuenta en el desarrollo del sprint 3:

- FileNotFoundException
- RecyclerView

## Buenas prácticas para evitar ANRs:

Para evitar ANRs se implementaron coroutines dentro de las funcionalidades

![image](https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/646cb958-a7ea-4db8-ab0d-83ada6d1c89a)


## Prácticas de accesibilidad implementadas:

Se implementó la descripción en los botones y campos para garantizar la accesibilidad de la aplicación a personas con discapacidad visual

![image](https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/f90aa339-b06d-4830-80a8-789cf0d56fd7)

## Reporte de análisis de accesibilidad

Es realizada la prueba de accesibilidad con la app de "Test de accesibilidad" y en total encontró 39 sugerencias relacionados a problemas de accesibilidad categorizados como se puede observar a continuación:

![4e7d9749-90ff-4d46-9c15-b2881091c6a0](https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/4e01f1a5-410f-4ecf-bd4a-4822b59901d2)

Con lo anterior se pone en evidencia que las sugerencias de accesibilidad en su mayoría son de contrastes de los colores tanto en imagen como en los textos y lo de la ubicación de los elementos dentro de algunas vistas, las cuales en su layout tienen un espacio definido que se dispersa de lo realmente mostrado, haciendo que la herramienta sugiera ciertas confirguraciones de código para evitar que en otras pantallas esto sea un problema.

- Problemas con los contrastes: Presentes en todas las barras superiores (tool bar) donde se muestra un fondo púrpura y una letra blanca

![79b07032-5103-423d-85db-bab79b5429ec](https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/cee8dc27-f280-4d72-826c-681ed37eb842)

Sugerencias de la herramienta para corregir este problema de accesibilidad

![imagen](https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/899fa378-803b-4f3f-8783-bfe3ed6503aa)

- Problemas en el tamaño de los elementos dentro del layout: Aunque la vista se muestra correctamente en la dimensión de la pantalla del dispositivo donde se realizó la pruebe, puede que en otros tamaños de pantalla el resultado no sea el deseado, dado que las dimensiones de los elementos están por fuera de las definidas, permitiendo un comportamiento dinámicamente no controlado.

![image](https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/5b323f3c-a6be-482b-b816-5fd342cee528)

- Problemas de desorganización de elementos por mensajes de advertencia:

![2023-12-02 at 09 23 46](https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/233f53e0-19c8-4825-9021-b744a6f628c2)

Por último, en cuanto a los mensajes mostrados en los cards cuando el registro es exitoso o cuando es mostrada alguna validación mediante esta forma, le herramienta no realizó sugerencias, por lo tanto estos cards cubren el 100% de los criterios de accesibilidad.

![2023-12-02 at 09 23 46 (2)](https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/579f7652-75ff-406f-89e5-4bad7c4d45b8)

![2023-12-02 at 09 23 46 (1)](https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/0bf223ff-e257-4981-a69e-e048a1345452)


