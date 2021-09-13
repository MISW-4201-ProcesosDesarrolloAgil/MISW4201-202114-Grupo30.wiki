## Arquitectura - Inicial
* Vista de contexto

![image](https://user-images.githubusercontent.com/51786163/131230078-c0003ec2-1f82-4c24-9c64-b0d6ae444859.png)

* Vista funcional

![image](https://user-images.githubusercontent.com/51786163/131229888-f873b7d3-57a5-4ffa-9655-9857b9532cbf.png)

* Vista de información

![image](https://user-images.githubusercontent.com/51786163/131229878-b5fc53a7-4f39-4d91-b56e-08d63bba7b5a.png)

* Vista de despliegue

![image](https://user-images.githubusercontent.com/51786163/130726285-1c73906f-e730-4a0c-be37-50af9f4efc71.png)

* Diagrama de flujo de interfaces gráficas de usuario

![DiagramaDeFlujoInterfaces](https://user-images.githubusercontent.com/78881056/131268974-61f0f172-23c7-44d4-a00d-f946d72e8c1a.png)

Para ver el documento completo ir a: [Word](https://uniandes.sharepoint.com/:w:/r/sites/DesarrolloAgil-G30/Documentos%20compartidos/General/Proyecto/Documento-de-Arquitectura.docx?d=w68156bd4f6064302a124ea42e5204ae7&csf=1&web=1&e=JvUn6N)

### Flujo de trabajo 
---
A continuación se presenta el flujo de trabajo GitFlow para el desarrollo del proyecto del curso "Ionic".

### Repositorios
---
| Nombre | Ubicación (url/directorio) | Propósito | 
|----------|------------|---------------| 
| MISW4201-202114-Grupo30 | https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo30.git | Extender las funcionalidades al software “Ionic” para evolucionarlo en un producto completamente usable y funcional para atraer potenciales inversionistas e incentivar el emprendimiento. | 


### Ramas
---
| Nombre rama | Propósito |
|----------|------------|
| Master / Main   | Rama permanente que contiene el paquete de funcionalidades entregadas al cliente. Mantiene las versiones liberadas del producto.  |
| Release   | Esta rama temporal contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código. Se crea al terminar las funcionalidades en "develop" a través de un pull request, si pasa las pruebas se suben los cambios a "main" y posteriormente se elimina esta rama.  |
| Develop | En esta rama permanente se integran los cambios desarrollados en cada feature, es decir donde evolucionan las nuevas características y funcionalidades del producto. Contiene la historia detallada de lo que se agrega al producto. |
| Feature_huxxx   | Cada rama temporal feature contiene la implementación de una funcionalidad o historia de usuario. Se debe derivar de la rama "develop". Al finalizar el desarrollo se debe integrar con la rama "develop" a través de un pull request que ejecuta un workflow que valida las pruebas. |
| Feature_xxxx | Rama temporal sobre la cual se desarrolla una mejora o correcciones de pruebas de integración. Se debe derivar de la rama develop. Al finalizar el desarrollo se debe integrar con la rama "develop" a través de un pull request que ejecuta un workflow que valida las pruebas. |
| Hotfix | Rama temporal sobre la cual se desarrolla una corrección de un bug reportado sobre la rama "main". Se debe derivar de la rama "main". Al finalizar el desarrollo se debe integrar con la rama "main" través de un pull request que ejecuta un workflow que valida las pruebas y si son exitosas se realiza el merge. Al finalizar la corrección del error, este se debe integrar a la rama "develop" para mantener sincronizadas las versiones. Si al finalizar la corrección del error existe una rama "release" activa, la integración se hace a la rama "release" y no a la rama "develop". |

### Flujo
---

![flujo_trabajo](https://user-images.githubusercontent.com/78768306/130850018-28b64087-2f46-459c-b864-3c65d965e6b6.png)


### Acuerdos
---
| Acción | Quién | Cuándo | Dónde |
|----------|------------|---------------|---------------| 
| Clonar a repositorio local | Todos los integrantes | Inicio del proyecto | Repositorio local |
| Pull | Todos los integrantes | Al comenzar el desarrollo de un cambio o nueva funcionalidad | Repositorio local |
| Crear rama develop | Rafael Matiz | Al iniciar este flujo de trabajo GitFlow | Repositorio remoto |
| Crear rama feature | Todos los integrantes | Al iniciar la implementación de una nueva historia de usuario derivada de la rama develop | Repositorio local |
| Crear rama release | Clayderman Rojas | Al finalizar la implementación del grupo de historias de usuario de la semana. Se deriva de la rama develop | Repositorio remoto |
| Commit | Todos los integrantes | Al implementar una sección de código debidamente probado de tal manera que siga su funcionamiento correctamente.  | Repositorio local |
| Push | Todos los integrantes | Al subir funcionalidades debidamente probadas y terminadas de tal manera que los cambios al ser actualizados por otro integrante permitan el funcionamiento del sistema. Solo aplican para ramas temporales (feature_xxx y release) | Repositorio remoto |
| Resolver conflictos | Todos los integrantes | En caso de realizar un push se genera un conflicto, los integrantes se reúnen para evaluar los cambios que quedan sobre el archivo en conflicto. Una vez solucionados los conflictos se realizara el push | Repositorio local y remoto |
| Pull request develop | Todos los integrantes | Al integrar funcionalidades terminadas en ramas feature_xxx con pruebas exitosas  | Repositorio remoto |
| Pull request main| Clayderman Rojas | Al integrar funcionalidades terminadas y probadas en la rama "release" o "hotfix"   | Repositorio remoto |
***