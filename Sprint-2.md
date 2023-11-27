## Historias de Usuario desarrolladas en el sprint 2

**NOTA:** Las historias [HU03](https://github.com/santiagomd11/Vinilos-Mobile/wiki/HU03) y [HU04](https://github.com/santiagomd11/Vinilos-Mobile/wiki/HU04) ya fueron desarrolladas en el [sprint 1](Sprint-1) y su respectiva descripción la encontrará en esa sección, aquí solo encontrará las del sprint 2

| Id   | Nombre                                      | Descripción                                                              |
| ---- | ------------------------------------------- | ------------------------------------------------------------------------ |
| [HU01](HU01) | Consultar catálogo de álbumes               | Como usuario visitante, quiero navegar el catálogo de álbumes para escoger los que más me interesan. |
| [HU02](HU02) | Consultar la información detallada de un álbum | Como usuario visitante, quiero ver el detalle de un álbum para ampliar la información sobre él. |
| [HU07](HU07) | Crear un álbum                               | Como coleccionista, quiero agregar un álbum al listado. |





## Diseño UI

Enlace: [https://www.figma.com/file/Xz8yA4ApPuRPIrTHUFW80f/Vinilos?type=design&node-id=24%3A468&mode=design&t=mFO9sAlizLteC79Y-1](https://www.figma.com/file/Xz8yA4ApPuRPIrTHUFW80f/Vinilos?type=design&node-id=24%3A468&mode=design&t=mFO9sAlizLteC79Y-1)


## Documento de arquitectura: 
Enlace: https://uniandes-my.sharepoint.com/:b:/g/personal/vs_montano_uniandes_edu_co/EUQZUzg1sOBClacWlXTgxwUBnHwtyWNwKuZM17QZ1CwfQg?e=hh7zdH


## Estrategia de pruebas:
Enlace: https://uniandes-my.sharepoint.com/:b:/g/personal/vs_montano_uniandes_edu_co/ERxtMWN0_gRPpKtm6wTkDBMBN52fzIvIQ_2nkncWXemWPQ


## Resultados de las pruebas con lo desarrollado del sprint 2 e incluye las ya desarrolladas en el sprint 1:

En la siguiente imagen se pueden observar que las pruebas en espresso se ejecutan y pasan correctamente

<img width="483" alt="pruebas espresso" src="https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/5d341825-898c-4d66-be40-317badeade30">

## Resultados del perfilamiento de la app

- Características el dispositivo virtual utilizado para las pruebas

![image](https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/e05e9d0e-595d-43c9-af44-6a00dc0aa28e)

- Pruebas de perfilamiento:

En esta prueba se puede observar los puntos rojos que corresponde a la ejecución de cada una de las funcionalidades de la app móvil vinilos y los resultados arrojados son buenos, el consumo de CPU se mantiene inferior al 20%, y la RAM de 1500 MB asignados solo se está consumiendo menos de 128 MB y el consumo de energía es liviano, todo esto junto con los otros procesos que está corriendo el dispositivo a la vez. Estos resultados muestran que la app está en óptimas condiciones para no fallar en un dispositivo con recursos algo limitados.

![image](https://github.com/santiagomd11/Vinilos-Mobile/assets/123957494/1e19181c-2a70-4065-bea2-2205ea60a1a8)


## Estrategias utilizadas para el uso de buenas prácticas de memoria:

Las siguientes fueron las estrategias usadas en la app vinilo con el fin de hacer buen uso sobre la memoria del dispositivo:

- FileNotFoundException
- RecyclerView

**APK** 

https://github.com/santiagomd11/Vinilos-Mobile/tree/release-sprint-2/app/release


## Retrospectiva 

| Miembro del Equipo | Eliminar  | Agregar   | Mantener  | Mejorar   |
|--------------------|-----------|-----------|-----------|-----------|
| Tomas Rodriguez    | Entregas sobre el día límite del sprint |  Revisión detallada de los entregables  | Comunicación con el equipo  |  Tener claros todos los nuevos criterios que aparecen en los nuevos sprints   |
| Camilo Cortez      | Tareas dependientes de otras|           | Comunicación efectiva, trabajo en equipo| Entrega de los avances|
| Steven Arevalo     |          |     Code reviews mas minuciosos   |           |           |
| Victor Santiago Montaño |     Retrasos por dependencias      |           |      Buena comunicacion y trabajo en equipo  |           |

**Acciones de mejora:**

* Mejorar el manejo de dependecias y comunicarse con el compañero que esta generando la dependencia para mejorar el flujo de trabajo.

* Revisar bien las actividades para que todos los entregables concidan con el resultafo esperado para el sprint.