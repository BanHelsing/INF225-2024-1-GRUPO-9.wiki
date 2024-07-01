Issue 1, tipo _Responsability_
![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/39969706/ac1d2bde-0165-4a2c-8eeb-e39a605016cb)
Severidad: Alta
El field de password no se encuentra seguro. Arreglarlo es relativamente fácil y solo requiere un par de líneas nuevas.

Issue 2, tipo Intentionality
![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/39969706/516df10a-6006-49e8-8e97-5435769d4413)
Severidad: Alta
En su configuración actual, podría usarse SQL Injection hacia la base de datos, arreglar esto requiere una refactorización completa de este proceso.

Issues en registrarse.php:
![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/39969706/83b7a231-6028-4622-837c-d694b16a996d)

# JMeter

## La siguientes 2 simulaciones serán en la direccion del segundo test, correspondiente a iniciar sesion.

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/f5eaf116-6868-4a22-88fe-58784167fb61)

### Tabla con los resultados de prueba con 100 user en 1 seg.

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/f4c63914-e17e-4bab-b9d6-7451cf0d8468)

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/5ea23462-2ec8-4d13-8f45-3a1318d6274a)

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/585e1bf8-6c8d-4c5e-af48-c8b1d4c60fa2)

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/3432a01c-b33a-4276-991c-9a1a3788032a)

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/adeffdf2-3fba-4de0-9264-9182e6213509)

## Realizamos una segunda simulacion con 500 users en 1 seg

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/549e4600-d339-4d5b-b90d-09f766911332)

### La tabla de resultados es la siguiente

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/aaac6928-4611-412f-ba8a-cb6692fb46f0)

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/91fa7a4a-a1a2-48bf-825e-e45f90d8f114)

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/1065e826-55dc-4847-9512-df98c1849c3a)

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/98dddb57-f59c-4845-8e4a-7766f8a93372)

Podemos observar que con 500 usuarios en 1 seg el sistema comienza a sufrir saturacion y mal funcionamiento. En el contexto de simular un ataque DDos.

## La siguientes 2 simulaciones serán en la direccion del segundo test, correspondiente a crear usuario.
 
![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/fc52dd6e-aa5d-4714-87c3-b25feff928df)

### Tabla con los resultados prueba de 100 usuarios en 10 seg.

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/b5b9589c-f8d9-4d7c-b3d1-5f9fe3db9970)

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/279ba879-2592-4427-bd0e-bfbf669d543a)

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/4c135dc8-ffcf-4a09-b3d1-6ca1001443db)

## Realizamos la segunda simulacion con 500 usuarios en 10 seg

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/e9e1d73f-873b-43c0-b301-f0e6b97ba870)

### Tabla con los resultados.

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/70a57894-69b3-4bc6-a728-645135d86149)

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/573bed66-c954-4422-beff-3d8b01096a6d)

![image](https://github.com/BanHelsing/INF225-2024-1-GRUPO-9/assets/121909049/9c373abd-581e-4ac2-b2ce-b200fe68f184)
