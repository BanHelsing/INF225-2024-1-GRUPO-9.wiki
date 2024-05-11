# HU Nueva:
Por temas de tiempo relacionados al reinicio del proytecto resultó imposible agregar información.


# Consideraciones
El puerto para los test es: 3000.
se encuentran anotadas las URL en el test de forma que deben ser iguales al momento de probarlas.


# Caso de prueba 1: Crear Usuario

* Input: nombre=Prueba, tipo=Funcionario, contraseña=12345, Vcontraseña=12345

* Output esperado: 200 (Todo Ok, registro exitoso o dentro de lo esperado)

* Contexto: En este end-point lo que buscamos es lograr crear un usuario en nuestra página de forma que
sea posible posteriormente iniciar sesión con la web conectada a la base de datos y pasar al home.

Screenshot Prueba:
![Sesion](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/141551596/72a3e817-6c0a-41e6-85f4-a813908cd6eb)



# Caso de prueba 2: Iniciar Sesión

* Input: nombre=Prueba, tipo=Funcionario, contraseña=12345

* Output esperado: 200 (Todo Ok, inicio de sesión exitoso o dentro de lo esperado)

* Contexto: En este end-point lo que se intenta realizar es un inicio de sesión mediante la comprobación
de un usuario existente en la base de datos para posteriormente despacharlo al menú de inicio de la web.

Screenshot Prueba:
![Sesion2](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/141551596/43871afc-5928-4105-afb0-95e2ee7bb760)



# Caso de prueba 3: Agendar Hora

* Input: rut=12345678-9, datetime: 2024-05-05 11:22:33, exam_type: radiografía creaneal, exam_department: radiografía

* Output esperado: 200 (Todo Ok, registro de hora exitoso o dentro de lo esperado)

* Contexto: En este end-point lo que busca el usuario es lograr agendar una hora en la base de datos de forma que
pueda posteriormente asistir al departamento correspondiente con los datos espescificados en el formulario.

Screenshot Prueba:
![Sesion3](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/141551596/4319f2c3-d514-4959-8e99-d6936753ce1f)

# Caso de prueba 4 (No funciona)

# Fotos del código funcionando

## Inicio sesion
![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/141551596/b72ac9f6-cd00-42b4-84fc-14662fa7e041)
![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/141551596/ff465b68-5306-4398-b09a-3e1fe2c5241e)
![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/141551596/250ca77a-8c77-41d4-bc99-f319cdc362ef)


## Registro
![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/141551596/f05e2f99-2226-4d6b-bb24-9e0863a77162)
![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/141551596/22b4f5b3-c7a6-4fb2-b191-7a6e64ec71ae)
![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/141551596/e639726e-5ab8-411e-95b2-d5b0dd72bb04)


## Ingreso hora
![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/141551596/f28dc1ab-3e0d-4c05-853f-fc168d65e0c3)
![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/141551596/f5efed33-ce8a-4a7f-b181-08edfd508637)
![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/141551596/8895aab1-73fe-44a1-a6fd-34d514d5bacd)
![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/141551596/46b30135-b33c-4beb-967a-39c08806a140)




## Consulta hora (No funciona)