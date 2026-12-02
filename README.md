# Sistema de Gestión de Transporte Escolar

Trabajo final integrador de **Bases de Datos III** (Universidad Champagnat).

---

## 1. Presentación

### Contexto

El proyecto consiste en el diseño de un sistema de gestión para un servicio de transporte escolar. El sistema busca centralizar la información básica de alumnos, responsables, conductores, vehículos, horarios y pagos.

Actualmente, este tipo de servicios suele realizarse de forma manual o mediante mensajes, lo que puede generar desorden, pérdida de información y dificultades para el control de pagos y horarios.

La base de datos será el componente principal del sistema, ya que permitirá almacenar y consultar de manera organizada toda la información necesaria para administrar el servicio de forma eficiente y sin duplicación de datos.

### Funcionalidades principales

El sistema permitirá:

1. Registrar padres, tutores o responsables.
2. Dar de alta alumnos asociados a un responsable.
3. Registrar conductores.
4. Registrar vehículos.
5. Registrar y consultar horarios.
6. Registrar y consultar pagos.
7. Consultar información general del servicio, como alumnos activos, responsables, pagos pendientes, conductores y vehículos disponibles.

### Justificación del enfoque NoSQL

Un modelo orientado a documentos es adecuado para este sistema por cuatro motivos:

- **Los datos se consultan juntos.** El horario, las personas autorizadas y las direcciones de un alumno se leen con él. Guardarlos dentro de su documento permite obtenerlos en una sola lectura, sin uniones entre tablas.
- **La estructura no es idéntica entre registros.** Una alumna tiene domicilios de ida y vuelta distintos según el día, y los pagos pendientes no tienen fecha ni método de pago. En MongoDB cada documento tiene sólo los campos que le corresponden, sin columnas vacías ni cambios de esquema.
- **Las relaciones son simples.** Hay pocas relaciones (responsable → alumnos → pagos) y se resuelven con referencias, sin consultas relacionales complejas.
- **Disponibilidad.** MongoDB incluye Replica Set, que permite tolerar la caída de un nodo con elección automática de un nuevo PRIMARY (Sección 7).

### Tecnologías

- MongoDB 8.3 (base de datos orientada a documentos) con Replica Set de 3 nodos.
- MongoDB Shell (`mongosh`) para las consultas.
- Node.js y el driver oficial `mongodb` para los scripts.
- Windows + PowerShell.

### Estructura del repositorio

```text
.
├── README.md                  Informe técnico (este documento)
├── package.json               Dependencias de Node.js
├── .gitignore                 Excluye keyfile, node_modules y datos de los nodos
├── config/
│   └── mongod.conf            Configuración de los nodos (sin contraseñas)
├── scripts/
│   ├── data/                  Un JSON de datos de ejemplo por colección
│   │   ├── alumnos.json
│   │   ├── conductores.json
│   │   ├── pagos.json
│   │   ├── responsables.json
│   │   └── vehiculos.json
│   ├── sembrado.js            Carga los JSON en la base
│   ├── consultas.js           Consultas MQL (lectura y escritura)
│   ├── failover.js            Inserción continua para la prueba de failover
│   └── transacciones.js       Transacción ACID (exitosa y fallida)
└── docs/img/                  Capturas usadas en este informe
```

> Los datos de ejemplo son inventados. El script de inserción continua de la consigna (`insercion-continua.js`) corresponde en este proyecto a `scripts/failover.js`, y `transaccion.js` corresponde a `scripts/transacciones.js`.

---

## 2. Modelo de datos

Se utiliza la base `sistema-transporte-escolar` con cinco colecciones: `responsables`, `alumnos`, `conductores`, `vehiculos` y `pagos`. La información relacionada con los horarios se almacena dentro de los documentos de los alumnos, debido a que corresponde directamente al servicio que recibe cada alumno y se espera que sea consultada junto con sus datos.

Cada colección tiene al menos 10 documentos de ejemplo (en `scripts/data/`):

| Colección | Documentos |
|---|---|
| `responsables` | 18 |
| `alumnos` | 10 |
| `conductores` | 10 |
| `vehiculos` | 11 |
| `pagos` | 10 |

### Colección `responsables`

La colección `responsables` almacenará la información de los padres, madres, tutores u otras personas responsables que utilizan el sistema.

El responsable será el usuario que tendrá una cuenta en el sistema, podrá iniciar sesión y será quien dé de alta a los alumnos que estén bajo su responsabilidad.

**Esquema:**

| Campo | Tipo | Qué guarda |
|---|---|---|
| `_id` | texto | Código del responsable |
| `nombre`, `apellido`, `dni`, `telefono`, `email` | texto | Datos personales y de contacto |
| `direccion` | objeto | `calle`, `numero` y `localidad` (embebido) |
| `estado` | texto | Si el responsable está activo |

**Ejemplo de documento:**

```json
{
  "_id": "RES001",
  "nombre": "Laura",
  "apellido": "Gómez",
  "dni": "30123456",
  "telefono": "2615555555",
  "email": "laura@email.com",
  "direccion": {
    "calle": "San Martín",
    "numero": 123,
    "localidad": "San Martín"
  },
  "estado": "Activo"
}
```

La información de la dirección se encuentra embebida dentro del documento del responsable, ya que forma parte de sus datos personales y normalmente será consultada junto con el resto de su información.

### Colección `alumnos`

La colección `alumnos` almacenará la información de los niños que utilizan el servicio de transporte escolar.

Los alumnos no tendrán una cuenta propia en el sistema. Serán dados de alta por un responsable desde su propia cuenta.

**Esquema:**

| Campo | Tipo | Qué guarda |
|---|---|---|
| `_id` | texto | Código del alumno |
| `nombre`, `apellido`, `fechaNacimiento` | texto | Datos del alumno |
| `responsable_id` | texto | Referencia al responsable |
| `personas_autorizadas` | lista de objetos | Quiénes pueden retirarlo (nombre, apellido, parentesco y teléfono) |
| `horario` | objeto | `entrada` y `regreso` (embebido) |
| `estado` | texto | Si el alumno está activo |
| `observaciones` | texto | *Opcional.* Indicaciones especiales |
| `direcciones_servicio` | lista de objetos | *Opcional.* Domicilios de ida y vuelta, con los días en que aplican |
| `pagosRegistrados` | número | *Opcional.* Contador de pagos, que se crea con la transacción de la Sección 8 |

**Ejemplo de documento:**

```json
{
  "_id": "ALU001",
  "nombre": "Martina",
  "apellido": "Gómez",
  "fechaNacimiento": "2014-05-12",
  "responsable_id": "RES001",
  "personas_autorizadas": [
    { "nombre": "Laura", "apellido": "Rodríguez", "parentesco": "Madre", "telefono": "2634551001" },
    { "nombre": "Javier", "apellido": "Gómez", "parentesco": "Padre", "telefono": "2634551101" }
  ],
  "horario": {
    "entrada": "07:30",
    "regreso": "13:00"
  },
  "estado": "Activo"
}
```

El campo `responsable_id` permite establecer una referencia hacia el responsable correspondiente.

El campo `personas_autorizadas` es un arreglo con las personas que pueden retirar al alumno. Se encuentra embebido porque pertenece a ese alumno y se consulta junto con sus datos.

El horario se encuentra embebido dentro del documento del alumno porque está directamente relacionado con el servicio que recibe ese alumno y normalmente será consultado junto con sus datos.

### Colección `conductores`

La colección `conductores` almacenará los datos de los conductores que prestan el servicio de transporte escolar.

**Esquema:**

| Campo | Tipo | Qué guarda |
|---|---|---|
| `_id` | texto | Código del conductor |
| `nombre`, `apellido`, `dni`, `telefono` | texto | Datos personales |
| `licencia` | objeto | `numero` y `vencimiento` (embebido) |
| `estado` | texto | Si está habilitado para prestar el servicio |

**Ejemplo de documento:**

```json
{
  "_id": "CHO001",
  "nombre": "Carlos",
  "apellido": "Pérez",
  "dni": "28555111",
  "telefono": "2614444444",
  "licencia": {
    "numero": "12345678",
    "vencimiento": "2027-10-15"
  },
  "estado": "Activo"
}
```

Los datos de la licencia se encuentran embebidos porque pertenecen directamente al chofer y se espera que sean consultados junto con su información.

El campo `estado` permite indicar si el conductor se encuentra actualmente habilitado para prestar el servicio.

### Colección `vehiculos`

La colección `vehiculos` almacenará la información de los vehículos utilizados para prestar el servicio.

**Esquema:**

| Campo | Tipo | Qué guarda |
|---|---|---|
| `_id` | texto | Código del vehículo |
| `marca`, `modelo`, `patente` | texto | Datos del vehículo |
| `capacidad` | número | Cantidad de asientos |
| `estado` | texto | Activo, inactivo o dado de baja |
| `viajesRealizados` | número | *Opcional.* Contador de viajes, que se crea con `$inc` (Sección 6) |

**Ejemplo de documento:**

```json
{
  "_id": "VEH001",
  "marca": "Mercedes-Benz",
  "modelo": "Sprinter",
  "patente": "AB123CD",
  "capacidad": 19,
  "estado": "Activo"
}
```

El campo `estado` permite indicar si el vehículo se encuentra actualmente disponible para formar parte del servicio, si se encuentra inactivo o si fue dado de baja.

Los vehículos se mantienen en una colección independiente porque representan elementos que pueden ser administrados y consultados de forma independiente.

### Colección `pagos`

La colección `pagos` almacenará los pagos realizados por los responsables correspondientes al servicio de transporte escolar.

**Esquema:**

| Campo | Tipo | Qué guarda |
|---|---|---|
| `_id` | texto | Código del pago |
| `responsable_id`, `alumno_id` | texto | Referencias al responsable y al alumno |
| `periodo` | texto | Mes que se paga |
| `monto` | número | Importe |
| `fechaPago`, `metodoPago` | texto | *Opcionales.* Sólo están en los pagos ya realizados |
| `estado` | texto | `Pagado` o `Pendiente` |

**Ejemplo de documento:**

```json
{
  "_id": "PAG001",
  "responsable_id": "RES001",
  "alumno_id": "ALU001",
  "periodo": "Agosto 2026",
  "monto": 85000,
  "fechaPago": "2026-08-05",
  "metodoPago": "Transferencia",
  "estado": "Pagado"
}
```

Los pagos se almacenan en una colección independiente porque un responsable puede realizar múltiples pagos a lo largo del tiempo. De esta manera, cada pago puede registrarse como un documento independiente y conservar un historial sin duplicar toda la información del responsable o del alumno.

Los campos `responsable_id` y `alumno_id` funcionan como referencias hacia las colecciones correspondientes.

### Variaciones de estructura entre documentos

No todos los documentos de una colección tienen exactamente los mismos campos. Esto es posible porque MongoDB no obliga a un esquema fijo:

- **`pagos`:** los pagos con estado `Pendiente` (`PAG004`, `PAG007`, `PAG010`) no tienen `fechaPago` ni `metodoPago`, porque todavía no se pagaron.
- **`alumnos`:** `ALU003` tiene dos campos que los demás no tienen: `observaciones` y `direcciones_servicio`, un arreglo de objetos con direcciones distintas para la ida y la vuelta (la de vuelta incluye además los `dias` en que aplica, porque esa alumna se deja en otro domicilio los martes y jueves). `ALU007` también tiene `observaciones`. El resto de los alumnos usa sólo una dirección (la del responsable) y no tiene estos campos.
- **`alumnos` (arreglo `personas_autorizadas`):** la cantidad de elementos varía entre documentos: la mayoría tiene dos personas autorizadas y `ALU009` y `ALU010` tienen una sola, con parentescos distintos (madre, padre, abuelo, abuela, tía).
- **`vehiculos`:** el campo `viajesRealizados` se agrega recién cuando se registra el primer viaje (se crea con `$inc`, ver Sección 6).

### Anidar o referenciar: decisiones de modelado

| Dato | Decisión | Justificación |
|---|---|---|
| **Dirección** del responsable | Anidado en `responsables` | Son datos personales de ese responsable y se consultan junto con el resto de su información. |
| **Horario** del alumno | Anidado en `alumnos` | Corresponde al servicio que recibe ese alumno y se necesita al mismo tiempo que sus datos. |
| **Personas autorizadas** y **direcciones de servicio** del alumno | Anidados en `alumnos` (arreglos) | Son pocas, sólo tienen sentido dentro de ese alumno y se pueden buscar con operadores como `$elemMatch`. |
| **Licencia** del conductor | Anidada en `conductores` | Pertenece al conductor y se consulta con él, por ejemplo para controlar si está habilitado. |
| **Responsable** de cada alumno | Referencia (`responsable_id`) | Un responsable puede tener varios alumnos: con la referencia sus datos existen una sola vez y no hay que repetirlos ni actualizarlos en varios lugares. |
| **Pagos** | **Referencia**: colección propia que apunta al alumno y al responsable con `alumno_id` y `responsable_id` | Un alumno acumula un pago por período. Si estuvieran anidados en su documento, éste crecería sin límite. Al referenciarlos, cada pago es independiente y el historial se consulta sin tocar al alumno. |
| **Vehículos** | **Colección independiente** (no se anida ni se referencia desde otra colección) | Es una entidad con vida propia: su disponibilidad y su estado no dependen de un alumno ni de un conductor, y se administran por separado. |

**Criterio general:** lo que pertenece a una sola entidad y se lee junto con ella se anida; lo que se relaciona con varios documentos o puede crecer sin límite se referencia.

### Patrones de acceso y consultas proyectadas

Para definir la estructura de los documentos también se tuvieron en cuenta las consultas que se espera realizar en el futuro desde la aplicación.

Algunas de las principales consultas serán:

* Consultar los datos de un responsable que inició sesión.
* Consultar los alumnos asociados a un determinado responsable.
* Consultar los datos de un alumno junto con su horario.
* Consultar y actualizar los datos de un alumno.
* Consultar los pagos realizados por un determinado responsable.
* Consultar el historial de pagos de un alumno.
* Consultar qué alumnos tienen pagos pendientes.
* Consultar los horarios registrados para los alumnos.
* Consultar los conductores habilitados (`estado: "Activo"`) y el vencimiento de sus licencias.
* Consultar los vehículos disponibles para el servicio y su capacidad.

Estos patrones de acceso influyen en la forma en que se organizaron los documentos. Por ejemplo, los horarios se encuentran dentro del documento del alumno porque normalmente se necesitarán junto con sus datos. En cambio, el responsable se mantiene en una colección independiente y el alumno utiliza `responsable_id`, ya que un responsable puede tener uno o varios alumnos y sus datos personales no deberían repetirse en cada documento.

De la misma manera, los pagos se mantienen en una colección independiente porque un alumno puede tener muchos pagos a lo largo del tiempo. Esto permite consultar el historial completo de pagos sin tener que modificar o hacer crecer constantemente el documento del alumno.

Los conductores y los vehículos también tienen sus propias colecciones, ya que se consultan de forma independiente (por ejemplo, para saber quién está habilitado y qué vehículos están disponibles).

De esta manera, la estructura propuesta busca que las consultas más habituales sean sencillas y que la información que puede crecer o modificarse de forma independiente no tenga que repetirse en diferentes documentos.

---

## 3. Cambios en el modelo

El modelo de la Fase 1 se ajustó durante las Fases 2 y 3. Estos son los cambios y su motivo:

| Cambio | Dónde | Motivo |
|---|---|---|
| Se agregó el arreglo `personas_autorizadas` | `alumnos` | Registrar quién puede retirar al alumno y permitir consultas con `$elemMatch`. |
| Se agregó `direcciones_servicio` (sólo en `ALU003`) | `alumnos` | Representar un caso real: una alumna con domicilio de vuelta distinto según el día. |
| Se agregó `observaciones` (en algunos alumnos) y, con `$set`, `contactoEmergencia` | `alumnos` | Registrar indicaciones especiales y probar `$set` sobre un campo existente y sobre uno nuevo. |
| Se agregó el contador `viajesRealizados` | `vehiculos` | Probar el incremento atómico con `$inc`. |
| Se agregó el contador `pagosRegistrados` | `alumnos` | Mantener consistente el alumno al registrar un pago (transacción ACID). |
| Nuevo estado `Dado de baja` | `vehiculos` | Identificar vehículos que ya no se usan y poder eliminarlos con un filtro estricto. |
| Pagos pendientes sin `fechaPago` ni `metodoPago` | `pagos` | Reflejar que un pago pendiente todavía no tiene esos datos. |
| Datos de ejemplo en `scripts/data/*.json` + `sembrado.js` | Repositorio | Que la base se pueda reconstruir desde cero con un solo comando. |
| Autenticación, usuarios y `keyFile` | Configuración | Proteger el acceso (Sección 9). |

Además de los cambios en el modelo, para este informe final se unificaron las tres fases en un único documento: se reemplazó la captura de la eliminación por una con el filtro verificado antes de borrar, y se reescribió la transacción para ejecutarse con el usuario de aplicación y mostrar el estado de los datos antes y después.

---

## 4. Arquitectura

La arquitectura utiliza Node.js y MongoDB con un Replica Set llamado `rs0`, formado por **dos nodos de datos y un árbitro** (esquema PSA: Primary-Secondary-Arbiter).

| Rol | Puerto | Función |
|---|---|---|
| PRIMARY | `27017` | Recibe las lecturas y escrituras. |
| SECONDARY | `27018` | Mantiene una réplica de los datos. |
| ARBITER | `27019` | Vota en las elecciones, no guarda datos. |

![Diagrama de arquitectura del Replica Set](docs/img/arquitectura-diagrama.png)

### Por qué un árbitro

Para elegir un PRIMARY se necesita la **mayoría de los votos** del conjunto. Con tres miembros, la mayoría es 2. Un árbitro aporta el tercer voto sin el costo de guardar una copia más de los datos.

### Qué pasa si falla cada miembro

- **Cae el PRIMARY:** quedan SECONDARY + ARBITER (2 de 3 votos) y el SECONDARY es elegido PRIMARY (se observa en la Sección 7).
- **Cae el árbitro:** quedan PRIMARY + SECONDARY (2 de 3). El servicio sigue funcionando, pero ya no hay margen para otro fallo.
- **Caen el árbitro y un nodo de datos:** queda 1 de 3 votos, no hay mayoría. No se puede elegir PRIMARY y el nodo que queda sólo permite lecturas.

### Limitación del esquema PSA

Cuando cae un nodo de datos, la escritura con `w: "majority"` no se puede confirmar, porque la mayoría de **datos** ya no existe (el árbitro vota pero no guarda). Por eso el script de failover confirma cada escritura en el PRIMARY con `w: 1`.

---

## 5. Puesta en marcha

Todos los comandos se ejecutan en **PowerShell**, dentro de la carpeta del proyecto, salvo que se indique otra cosa. Requisitos: MongoDB 8.x (`mongod` y `mongosh` en el PATH), Node.js y Git.

> Las contraseñas de este ejemplo (`ClaveAdmin123` y `ClaveApp123`) son valores de muestra. Podés usar otras, pero las que elijas para `appTransporte` tienen que ser las mismas que pongas en la variable `MONGO_PASS`. **Nunca las subas al repositorio.**

### 5.1 Clonar el proyecto e instalar dependencias

```powershell
git clone https://github.com/ValeA28/sistema-transporte-escolar.git
cd sistema-transporte-escolar
npm install
```

### 5.2 Crear las carpetas de datos y el keyFile

Cada nodo necesita su propia carpeta de datos:

```powershell
mkdir rs0-data\nodo1
mkdir rs0-data\nodo2
mkdir rs0-data\arbitro
```

El `keyFile` permite que los nodos se autentiquen entre sí. No se sube al repositorio (está en `.gitignore`), por eso se genera en cada instalación:

```powershell
$bytes = New-Object byte[] 756
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
[Convert]::ToBase64String($bytes) | Set-Content -Path config\keyfile -Encoding ascii
```

### 5.3 Levantar los tres nodos

El archivo `config/mongod.conf` define lo común a los tres nodos:

```yaml
net:
  bindIp: 127.0.0.1
replication:
  replSetName: rs0
security:
  authorization: enabled
  keyFile: config/keyfile
```

Abrí **tres ventanas de PowerShell** en la carpeta del proyecto y ejecutá un comando en cada una (quedan corriendo, no las cierres):

```powershell
mongod --config config\mongod.conf --port 27017 --dbpath rs0-data\nodo1
```

```powershell
mongod --config config\mongod.conf --port 27018 --dbpath rs0-data\nodo2
```

```powershell
mongod --config config\mongod.conf --port 27019 --dbpath rs0-data\arbitro
```

> Si en Windows existe el servicio `MongoDB` ocupando el puerto 27017, detenerlo antes (`net stop MongoDB`, desde una consola de administrador).

### 5.4 Inicializar el Replica Set

En una cuarta ventana:

```powershell
mongosh --port 27017
```

Dentro de `mongosh` (se puede hacer sin usuario porque MongoDB permite la primera configuración desde `localhost`):

```javascript
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "127.0.0.1:27017" },
    { _id: 1, host: "127.0.0.1:27018" },
    { _id: 2, host: "127.0.0.1:27019", arbiterOnly: true }
  ]
})
```

Verificar que el nodo es PRIMARY (esperar unos segundos):

```javascript
db.hello().isWritablePrimary
```

Debe devolver `true`.

### 5.5 Crear los usuarios

Siguen en la misma sesión de `mongosh`. Ejecutar **una instrucción por vez**:

```javascript
use admin
```

```javascript
db.createUser({
  user: "adminTransporte",
  pwd: "ClaveAdmin123",
  roles: [{ role: "root", db: "admin" }]
})
```

```javascript
db.auth("adminTransporte", "ClaveAdmin123")
```

```javascript
use sistema-transporte-escolar
```

```javascript
db.createUser({
  user: "appTransporte",
  pwd: "ClaveApp123",
  roles: [{ role: "readWrite", db: "sistema-transporte-escolar" }]
})
```

```javascript
exit
```

### 5.6 Cargar los datos de ejemplo

Los scripts leen las credenciales de variables de entorno (así no hay contraseñas en el código). Desde PowerShell, en la carpeta del proyecto:

```powershell
$env:MONGO_USER = "appTransporte"
$env:MONGO_PASS = "ClaveApp123"
node scripts/sembrado.js
```

Salida esperada: `alumnos: 10`, `conductores: 10`, `pagos: 10`, `responsables: 18` y `vehiculos: 11` documentos cargados.

El sembrado **borra y vuelve a cargar** cada colección, por lo que puede repetirse para volver al estado inicial.

### 5.7 Ejecutar las pruebas

Con las variables `MONGO_USER` y `MONGO_PASS` ya definidas:

**Consultas MQL** (Sección 6):

```powershell
mongosh "mongodb://127.0.0.1:27017/sistema-transporte-escolar?replicaSet=rs0&authSource=sistema-transporte-escolar" -u appTransporte -p
```

Pegar cada consulta de `scripts/consultas.js` en `mongosh` (o usar `load("scripts/consultas.js")`).

**Transacción ACID** (Sección 8):

```powershell
node scripts/transacciones.js
```

**Failover** (Sección 7):

```powershell
node scripts/failover.js
```

Con el script corriendo, detener el nodo PRIMARY con `Ctrl + C` en su ventana y observar la elección.

**Acceso sin autenticación** (Sección 9):

```powershell
mongosh "mongodb://127.0.0.1:27017/sistema-transporte-escolar?directConnection=true" --eval "db.alumnos.find()"
```

Debe fallar con `Unauthorized`.

### 5.8 Detener todo

`Ctrl + C` en cada ventana de `mongod`. Los datos quedan guardados en `rs0-data/`.

![Sembrado de datos](docs/img/sembrado.png)

**Qué muestra:** el sembrado ejecutado con el usuario de aplicación, con las cinco colecciones cargadas (10, 10, 10, 18 y 11 documentos).

**Qué demuestra:** que la base se puede reconstruir desde cero con un solo comando.

---

## 6. Consultas MQL

Las consultas se ejecutan con el usuario de aplicación `appTransporte`. Están reunidas en `scripts/consultas.js`.

### Consultas de lectura

#### Consulta 1 — Coincidencia exacta

**Problema de negocio:** consultar los pagos registrados de un responsable, para controlar lo que abonó cada familia.

```javascript
db.pagos.find({
  responsable_id: "RES001"
})
```

Busca los documentos cuyo `responsable_id` coincide exactamente con `RES001`.

![Consulta 1: coincidencia exacta](docs/img/consulta1-coincidencia-exacta.png)

**Qué muestra:** los dos pagos del responsable `RES001` (`PAG001` y `PAG002`).

**Qué demuestra:** que el filtro por coincidencia exacta devuelve sólo los pagos de ese responsable, es decir, el historial de pagos de una familia.

---

#### Consulta 2 — Operador de comparación

**Problema de negocio:** identificar los pagos de monto superior a $85.000, para analizar los de mayor importe.

```javascript
db.pagos.find({
  monto: { $gt: 85000 }
})
```

`$gt` devuelve los documentos con un valor mayor al indicado.

![Consulta 2: operador de comparación (1)](docs/img/consulta2-comparacion-1.png)
![Consulta 2: operador de comparación (2)](docs/img/consulta2-comparacion-2.png)
![Consulta 2: operador de comparación (3)](docs/img/consulta2-comparacion-3.png)

**Qué muestra:** los pagos con monto mayor a $85.000 (`PAG002`, `PAG004`, `PAG007`, `PAG008`, `PAG009` y `PAG010`, todos de $90.000).

**Qué demuestra:** que `$gt` filtra por un valor numérico. Entre los resultados hay pagos pendientes (por ejemplo `PAG007` y `PAG010`), que no tienen `fechaPago` ni `metodoPago`: es una de las variaciones de estructura del modelo.

---

#### Consulta 3 — Notación de punto

**Problema de negocio:** saber qué alumnos entran a las 07:30, para organizar los recorridos.

```javascript
db.alumnos.find({
  "horario.entrada": "07:30"
})
```

La notación de punto accede al campo `entrada`, que está dentro del objeto embebido `horario`.

![Consulta 3: notación de punto (1)](docs/img/consulta3-dot-notation-1.png)
![Consulta 3: notación de punto (2)](docs/img/consulta3-dot-notation-2.png)
![Consulta 3: notación de punto (3)](docs/img/consulta3-dot-notation-3.png)
![Consulta 3: notación de punto (4)](docs/img/consulta3-dot-notation-4.png)

**Qué muestra:** los alumnos cuyo horario de entrada es `07:30` (`ALU001`, `ALU004`, `ALU007` y `ALU010`).

**Qué demuestra:** que la notación de punto permite filtrar por un campo que está dentro de un documento embebido (`horario.entrada`).

---

#### Consulta 4 — Proyección que excluye `_id`

**Problema de negocio:** obtener un listado de contacto de los conductores sin mostrar datos innecesarios.

```javascript
db.conductores.find(
  {},
  { _id: 0, nombre: 1, apellido: 1, telefono: 1, estado: 1 }
)
```

La proyección elige los campos a mostrar. `_id: 0` excluye explícitamente el identificador.

![Consulta 4: proyección (1)](docs/img/consulta4-proyeccion-1.png)
![Consulta 4: proyección (2)](docs/img/consulta4-proyeccion-2.png)
![Consulta 4: proyección (3)](docs/img/consulta4-proyeccion-3.png)

**Qué muestra:** los conductores con sólo `nombre`, `apellido`, `telefono` y `estado`, sin el campo `_id`.

**Qué demuestra:** que la proyección con `_id: 0` excluye explícitamente el identificador y devuelve únicamente los datos necesarios.

---

#### Consulta 5 — Búsqueda en un arreglo con `$elemMatch`

**Problema de negocio:** encontrar los alumnos que tienen autorizado a un abuelo para retirarlos.

```javascript
db.alumnos.find({
  personas_autorizadas: {
    $elemMatch: { parentesco: "Abuelo" }
  }
})
```

`$elemMatch` busca, dentro del arreglo `personas_autorizadas`, un elemento que cumpla la condición.

![Consulta 5: $elemMatch (1)](docs/img/consulta5-elemmatch-1.png)
![Consulta 5: $elemMatch (2)](docs/img/consulta5-elemmatch-2.png)

**Qué muestra:** los alumnos que tienen entre sus personas autorizadas a alguien con parentesco `Abuelo`: `ALU008` (Fernando Díaz) y `ALU010` (Gabriel García).

**Qué demuestra:** que `$elemMatch` busca dentro de un arreglo de subdocumentos un elemento que cumpla la condición.

---

### Operaciones de escritura

#### Operación 1 — `$set` (modificar un campo existente y agregar uno nuevo)

**Problema de negocio:** actualizar la indicación de retiro de un alumno y registrar un contacto de emergencia.

```javascript
db.alumnos.updateOne(
  { _id: "ALU007" },
  {
    $set: {
      observaciones: "Debe esperar dentro del establecimiento hasta ser retirada por una persona autorizada.",
      contactoEmergencia: "2634559999"
    }
  }
)
```

`$set` modifica `observaciones` (ya existía) y crea `contactoEmergencia` (no existía).

![Operación 1: $set (1)](docs/img/operacion1-set-1.png)
![Operación 1: $set (2)](docs/img/operacion1-set-2.png)

**Qué muestra:** la primera captura, la actualización de `ALU007` (`matchedCount: 1` y `modifiedCount: 1`); la segunda, el documento después del cambio, con `observaciones` modificada y el campo nuevo `contactoEmergencia`.

**Qué demuestra:** que `$set` modifica un campo existente y agrega una propiedad nueva en la misma operación.

---

#### Operación 2 — `$inc` (incremento atómico)

**Problema de negocio:** llevar la cuenta de los viajes realizados por un vehículo.

```javascript
db.vehiculos.updateOne(
  { _id: "VEH001" },
  { $inc: { viajesRealizados: 1 } }
)
```

`$inc` suma de forma atómica, sin necesidad de leer el valor antes. Como `viajesRealizados` no existía, MongoDB lo crea con valor `1`.

![Operación 2: $inc (1)](docs/img/operacion2-inc-1.png)
![Operación 2: $inc (2)](docs/img/operacion2-inc-2.png)

**Qué muestra:** la primera captura, la actualización de `VEH001` (`matchedCount: 1` y `modifiedCount: 1`); la segunda, el vehículo con `viajesRealizados: 1`.

**Qué demuestra:** que `$inc` suma de forma atómica y crea el contador cuando todavía no existe.

---

#### Operación 3 — Eliminación segura con `deleteOne`

**Problema de negocio:** quitar un vehículo que ya fue dado de baja, sin riesgo de borrar otros.

```javascript
db.vehiculos.find({ _id: "VEH011", estado: "Dado de baja" });
db.vehiculos.countDocuments({ _id: "VEH011", estado: "Dado de baja" });
db.vehiculos.deleteOne({ _id: "VEH011", estado: "Dado de baja" });
db.vehiculos.countDocuments({ _id: "VEH011" });
```

El filtro usa dos condiciones (identificador y estado), de modo que sólo se elimina el documento que cumple ambas. **Antes** de borrar se verificó con `find` y `countDocuments` que el filtro coincide con un único documento (`1`). **Después** se comprobó que ya no existe (`0`).

Estado previo (el vehículo `VEH011` existe):

![Estado antes de la eliminación](docs/img/operacion3-antes.png)

Verificación, eliminación (`deletedCount: 1`) y conteo final (`0`):

![Eliminación y verificación](docs/img/operacion3-eliminacion.png)

> Para repetir la prueba se puede volver a cargar el vehículo con `node scripts/sembrado.js`.

---

## 7. Bitácora del failover

### Objetivo

Comprobar que el Replica Set elige automáticamente un nuevo PRIMARY cuando el nodo principal deja de estar disponible, mientras una aplicación sigue insertando datos.

### Estado inicial

El nodo `27017` era PRIMARY, `27018` SECONDARY y `27019` ARBITER.

![Estado inicial del Replica Set (1)](docs/img/failover-estado-inicial-1.png)
![Estado inicial del Replica Set (2)](docs/img/failover-estado-inicial-2.png)

### Script de inserción continua

`scripts/failover.js` se conecta al Replica Set con los tres miembros en la URI e inserta un documento cada 3 segundos en la colección `prueba_failover` (identificador, mensaje, número y fecha). Si no hay PRIMARY, **reintenta la misma inserción** hasta que haya uno, y si el documento ya había sido guardado (error `11000`) lo da por hecho. Así no hay pérdidas ni duplicados.

![Ejecución del script de inserción continua](docs/img/failover-script.png)

### Caída del PRIMARY

Se detuvo intencionalmente el proceso del nodo `27017` (que era PRIMARY) con `Ctrl + C` mientras el script estaba insertando.

![Detención del nodo PRIMARY](docs/img/failover-detencion-primary.png)

### Elección del nuevo PRIMARY

Con `db.hello()` se comprobó que `127.0.0.1:27018` asumió el rol de PRIMARY. La elección tardó unos **16 segundos**.

![Nuevo PRIMARY verificado con db.hello()](docs/img/failover-nuevo-primary-hello.png)

### Continuidad de las inserciones

Durante la elección el script avisó que no había PRIMARY y reintentó la misma inserción. Al elegirse `27018`, las inserciones continuaron con numeración consecutiva, **sin pérdida ni duplicación**. La captura muestra la última inserción antes de la caída (la 38), los avisos de espera y la continuidad desde la 39.

![Continuidad de las inserciones durante el failover](docs/img/failover-continuidad-inserciones.png)

El script confirma cada escritura en el PRIMARY (`w: 1`). Con un árbitro, cuando cae un nodo de datos queda uno solo con datos, y una escritura con `w: "majority"` quedaría en espera (se observó en `majorityWriteDate`, que se detuvo hasta que el nodo caído volvió).

### Recuperación del nodo

Al volver a iniciar `27017`, se reincorporó como SECONDARY y `27018` siguió como PRIMARY.

El nodo recuperado no vuelve a ser PRIMARY: se sincroniza con el PRIMARY actual y queda como copia. El rol lo tiene el nodo que ganó la última elección, no un nodo fijo, y cambiar de PRIMARY otra vez obligaría a una nueva elección sin necesidad.

![Recuperación del nodo caído](docs/img/failover-recuperacion-nodo.png)

### Código del script

<details>
<summary>Ver el código completo y comentado de <code>scripts/failover.js</code></summary>

```javascript
// Script de prueba de alta disponibilidad (failover).
// Inserta un documento cada 3 segundos en el Replica Set rs0.
// Si el PRIMARY cae, espera a que se elija uno nuevo y reintenta
// la MISMA inserción, sin duplicar documentos ni saltear números.

// Importar MongoClient para conectarse a MongoDB.
const { MongoClient } = require("mongodb");

// Credenciales opcionales: solo hacen falta si la autenticación está habilitada.
// Se leen de variables de entorno para no escribir contraseñas en el código.
//   PowerShell:  $env:MONGO_USER="appTransporte"; $env:MONGO_PASS="tu_clave"
const usuario = process.env.MONGO_USER;
const clave = process.env.MONGO_PASS;
const credenciales = usuario
  ? `${encodeURIComponent(usuario)}:${encodeURIComponent(clave)}@`
  : "";
const authSource = usuario ? "&authSource=sistema-transporte-escolar" : "";

// URI con los tres miembros, para seguir conectado aunque cambie el PRIMARY.
const uri =
  `mongodb://${credenciales}127.0.0.1:27017,127.0.0.1:27018,127.0.0.1:27019` +
  `/sistema-transporte-escolar?replicaSet=rs0${authSource}`;

// Espera una cantidad de milisegundos.
const esperar = (ms) => new Promise((resolver) => setTimeout(resolver, ms));

// Devuelve la hora actual como texto (HH:MM:SS).
const hora = () => new Date().toLocaleTimeString("es-AR", { hour12: false });

// Bandera para detener el script ordenadamente con Ctrl + C.
let detener = false;
process.on("SIGINT", () => {
  // Segundo Ctrl + C: salir de inmediato (por si hay una inserción en espera).
  if (detener) process.exit(0);
  detener = true;
  console.log("\nDeteniendo el script... (Ctrl + C otra vez para salir ya)");
});

async function main() {
  // serverSelectionTimeoutMS corto: si no hay PRIMARY, falla rápido
  // y el script lo informa en pantalla en vez de quedar en silencio.
  // writeConcern w:1: la escritura se confirma cuando la recibe el PRIMARY.
  // En un Replica Set con árbitro, si cae el nodo de datos no hay mayoría de
  // nodos con datos y una escritura con w:"majority" quedaría esperando.
  const client = new MongoClient(uri, {
    serverSelectionTimeoutMS: 5000,
    writeConcern: { w: 1 },
  });
  await client.connect();
  console.log("Conectado al Replica Set rs0");

  const coleccion = client
    .db("sistema-transporte-escolar")
    .collection("prueba_failover");

  // Identificador de esta corrida: evita chocar con documentos de pruebas anteriores.
  const corrida = Date.now();
  let numero = 1;

  console.log("Iniciando inserciones cada 3 segundos...");
  console.log("Presioná Ctrl + C para detener el script.\n");

  while (!detener) {
    // Un solo documento por número, con un _id único y fijo.
    const documento = {
      _id: `FAILOVER-${corrida}-${numero}`,
      mensaje: "Inserción de prueba de alta disponibilidad",
      numero,
      fecha: new Date(),
    };

    // Se reintenta el MISMO documento hasta que quede guardado.
    // Nunca hay dos intentos en paralelo: el bucle espera cada resultado.
    let guardado = false;
    while (!guardado && !detener) {
      try {
        await coleccion.insertOne(documento);
        guardado = true;
        console.log(`Inserción ${numero} realizada correctamente - ${hora()}`);
      } catch (error) {
        if (error.code === 11000) {
          // El documento ya estaba guardado: la escritura llegó antes de la caída
          // y solo se perdió la confirmación. No se duplicó nada.
          guardado = true;
          console.log(
            `Inserción ${numero} confirmada (ya se había guardado antes de la caída) - ${hora()}`
          );
        } else if (error.code === 13 || error.code === 18) {
          // Problema de autenticación o permisos: reintentar no lo arregla.
          throw error;
        } else {
          // Sin PRIMARY disponible (elección en curso): esperar y reintentar.
          console.log(
            `Sin PRIMARY disponible, esperando la elección de uno nuevo... - ${hora()}`
          );
          await esperar(1000);
        }
      }
    }

    numero++;
    await esperar(3000);
  }

  await client.close();
  console.log("Script detenido.");
}

main().catch((error) => {
  console.error("Error general:", error.message);
  process.exit(1);
});
```

</details>

---

## 8. Transacción ACID

### Proceso elegido

El **registro de un pago mensual**: se inserta el pago en `pagos` y se incrementa el contador `pagosRegistrados` del alumno. Ambas operaciones deben confirmarse juntas o ninguna.

El script es `scripts/transacciones.js` y se ejecuta con el usuario de aplicación (ver Sección 5.7).

### Cómo funciona

```javascript
const session = client.startSession();
session.startTransaction();

// Las dos operaciones llevan { session }: pertenecen a la misma transacción.
await pagos.insertOne(pago, { session });
await alumnos.updateOne(
  { _id: "ALU001" },
  { $inc: { pagosRegistrados: 1 } },
  { session }
);

await session.commitTransaction();   // todo se confirma
// ...o ante un error:
await session.abortTransaction();    // todo se revierte
```

Antes y después de cada escenario, la función `mostrarEstado` imprime si el pago existe y el valor del contador del alumno `ALU001`. Cada ejecución usa identificadores únicos (`PAG-ACID-<fecha>-1` y `-2`), por lo que el script puede repetirse.

La prueba se ejecuta con los **tres nodos del Replica Set activos**. Con un nodo de datos caído, una confirmación con `w: "majority"` no se puede completar (ver Sección 4), por eso la transacción se prueba antes de simular cualquier falla.

### Escenario 1: transacción exitosa

Se registra un pago de $95.000 y se incrementa el contador. Se confirma con `commitTransaction()`.

| | Pago existe | Contador de `ALU001` |
|---|---|---|
| Antes | `false` | 0 |
| Después | `true` | 1 |

### Escenario 2: transacción fallida (provocada)

Se intenta registrar un pago de monto `0`. Se hacen las dos operaciones dentro de la transacción y luego se valida la regla de negocio (el monto debe ser mayor que cero). Al incumplirse, se lanza un error y se ejecuta `abortTransaction()`.

| | Pago existe | Contador de `ALU001` |
|---|---|---|
| Antes | `false` | 1 |
| Después | `false` | 1 |

El pago inválido no quedó guardado y el contador no se modificó: ambas operaciones fueron revertidas.

### Evidencia

El resumen final muestra el contador al inicio (0), al final (1) y el aumento (1), que corresponde únicamente a la transacción exitosa.

![Ejecución de la transacción ACID](docs/img/transaccion-evidencia.png)

### Por qué se necesita un Replica Set

Una transacción tiene que confirmarse completa o no confirmarse. MongoDB lo logra con el oplog, el registro ordenado de cambios que lleva el PRIMARY. Al confirmar, las dos operaciones (insertar el pago y sumar el contador) se anotan juntas como una sola unidad y los SECONDARY la repiten entera; si se cancela, no se anota nada. Como el oplog sólo existe en un Replica Set, esta prueba se ejecuta sobre `rs0` (ver Sección 4).

### Código completo

<details>
<summary>Ver el código completo y comentado de <code>scripts/transacciones.js</code></summary>

```javascript
// Script de transacciones ACID: registro de pagos mensuales.
// Prueba dos escenarios sobre el Replica Set rs0:
//   1. Transacción exitosa: se registra un pago y se actualiza el contador
//      de pagos del alumno. Ambos cambios se confirman juntos (commit).
//   2. Transacción fallida: se intenta registrar un pago con monto cero.
//      Se viola una regla de negocio y se cancelan todos los cambios (abort).
// Antes y después de cada escenario se muestra el estado de los datos.

// Importar MongoClient para conectarse a MongoDB.
const { MongoClient } = require("mongodb");

// Credenciales del usuario de aplicación: se leen de variables de entorno
// para no escribir contraseñas en el código.
//   PowerShell:  $env:MONGO_USER="appTransporte"
//                $env:MONGO_PASS="tu_clave"
const usuario = process.env.MONGO_USER;
const clave = process.env.MONGO_PASS;
const credenciales = usuario
    ? `${encodeURIComponent(usuario)}:${encodeURIComponent(clave)}@`
    : "";
const authSource = usuario ? "&authSource=sistema-transporte-escolar" : "";

// URI de conexión al Replica Set rs0.
// Se indican los tres miembros para permitir la conexión
// al Replica Set aunque cambie el nodo PRIMARY.
const uri =
    `mongodb://${credenciales}127.0.0.1:27017,127.0.0.1:27018,127.0.0.1:27019` +
    `/sistema-transporte-escolar?replicaSet=rs0${authSource}`;

// Crear el cliente que permitirá conectarse a MongoDB.
const client = new MongoClient(uri, { serverSelectionTimeoutMS: 5000 });

// Muestra el estado de los datos relacionados con un pago:
// si el pago existe y cuánto vale el contador de pagos del alumno.
// Devuelve el valor del contador (si el campo todavía no existe, vale 0).
async function mostrarEstado(titulo, pagos, alumnos, idPago) {
    const pago = await pagos.findOne({ _id: idPago });
    const alumno = await alumnos.findOne(
        { _id: "ALU001" },
        { projection: { pagosRegistrados: 1 } }
    );
    const contador = alumno?.pagosRegistrados ?? 0;

    console.log(`${titulo}:`);
    console.log(`  Pago ${idPago} guardado:`, pago !== null);
    console.log("  Contador de pagos del alumno ALU001:", contador);

    return contador;
}

// Función principal que ejecuta las pruebas de transacciones ACID.
async function ejecutarTransacciones() {
    try {
        // Establecer la conexión con el Replica Set.
        await client.connect();

        console.log("Conectado al Replica Set rs0");

        // Seleccionar la base de datos del proyecto.
        const db = client.db("sistema-transporte-escolar");

        // Obtener las colecciones que participan en las transacciones.
        const pagos = db.collection("pagos");
        const alumnos = db.collection("alumnos");

        // Identificadores únicos para esta ejecución.
        // Así el script se puede repetir sin chocar con los pagos
        // creados en ejecuciones anteriores.
        const corrida = Date.now();
        const idPagoExitoso = `PAG-ACID-${corrida}-1`;
        const idPagoInvalido = `PAG-ACID-${corrida}-2`;

        // ==========================================
        // PRUEBA 1: TRANSACCIÓN EXITOSA
        // ==========================================

        console.log("\n--- PRUEBA 1: TRANSACCIÓN EXITOSA ---");

        // Estado de los datos antes de la transacción.
        const contadorInicial = await mostrarEstado(
            "Estado ANTES",
            pagos,
            alumnos,
            idPagoExitoso
        );

        // Crear una sesión para agrupar las operaciones
        // que deben confirmarse como parte de una misma transacción.
        const sessionExitosa = client.startSession();

        try {
            // Iniciar la transacción dentro de la sesión.
            // Las operaciones asociadas a esta sesión se ejecutan
            // dentro de la transacción hasta confirmar o cancelar.
            sessionExitosa.startTransaction();

            // Preparar los datos del pago que se va a registrar.
            const pago = {
                _id: idPagoExitoso,
                responsable_id: "RES001",
                alumno_id: "ALU001",
                periodo: "Diciembre 2026",
                monto: 95000,
                fechaPago: new Date(),
                metodoPago: "Transferencia",
                estado: "Pagado"
            };

            // Operación 1: insertar el pago dentro de la transacción.
            // La opción session vincula la operación a la sesión activa.
            await pagos.insertOne(pago, {
                session: sessionExitosa
            });

            // Operación 2: incrementar el contador de pagos del alumno.
            // Se utiliza la misma sesión para que ambas operaciones
            // pertenezcan a la misma transacción.
            await alumnos.updateOne(
                { _id: "ALU001" },
                {
                    $inc: {
                        pagosRegistrados: 1
                    }
                },
                {
                    session: sessionExitosa,
                    upsert: false
                }
            );

            // Confirmar la transacción.
            // Si ambas operaciones se ejecutaron correctamente,
            // los cambios se confirman conjuntamente.
            await sessionExitosa.commitTransaction();

            console.log("Pago registrado correctamente.");
            console.log("Cambios confirmados con commitTransaction().");

        } catch (error) {
            // Si ocurre un error antes de confirmar la transacción,
            // intentar cancelar sus operaciones pendientes.
            await sessionExitosa.abortTransaction();

            console.log(
                "Error en la transacción exitosa:",
                error.message
            );
            console.log("Se cancelaron los cambios.");

        } finally {
            // Cerrar la sesión independientemente de si la prueba
            // terminó correctamente o se produjo un error.
            await sessionExitosa.endSession();
        }

        // Estado de los datos después de la transacción exitosa.
        await mostrarEstado(
            "Estado DESPUÉS",
            pagos,
            alumnos,
            idPagoExitoso
        );

        // ==========================================
        // PRUEBA 2: TRANSACCIÓN FALLIDA
        // ==========================================

        console.log("\n--- PRUEBA 2: TRANSACCIÓN FALLIDA ---");

        // Estado de los datos antes de la transacción fallida.
        await mostrarEstado(
            "Estado ANTES",
            pagos,
            alumnos,
            idPagoInvalido
        );

        // Crear una sesión independiente para la segunda prueba.
        // De este modo, la transacción fallida no comparte
        // su sesión con la transacción exitosa.
        const sessionFallida = client.startSession();

        try {
            // Iniciar la segunda transacción.
            sessionFallida.startTransaction();

            // Preparar un pago inválido para comprobar
            // el cumplimiento de la regla de negocio.
            const pagoInvalido = {
                _id: idPagoInvalido,
                responsable_id: "RES001",
                alumno_id: "ALU001",
                periodo: "Enero 2027",
                monto: 0,
                fechaPago: new Date(),
                metodoPago: "Transferencia",
                estado: "Pagado"
            };

            // Operación 1: insertar el pago dentro de la transacción.
            // La inserción todavía no está confirmada definitivamente.
            await pagos.insertOne(pagoInvalido, {
                session: sessionFallida
            });

            // Operación 2: actualizar el contador del alumno
            // utilizando la misma sesión de la transacción.
            await alumnos.updateOne(
                { _id: "ALU001" },
                {
                    $inc: {
                        pagosRegistrados: 1
                    }
                },
                {
                    session: sessionFallida,
                    upsert: false
                }
            );

            // Validar la regla de negocio después de las operaciones.
            // El monto debe ser mayor que cero para aceptar el pago.
            if (pagoInvalido.monto <= 0) {
                // Lanzar un error para interrumpir el proceso
                // y ejecutar el bloque catch.
                throw new Error(
                    "El monto del pago debe ser mayor que cero."
                );
            }

            // Confirmar únicamente si las operaciones terminaron
            // correctamente y se cumplieron las reglas de negocio.
            await sessionFallida.commitTransaction();

        } catch (error) {
            // Ante el error, cancelar las operaciones de la transacción.
            // Esto revierte tanto la inserción del pago como
            // la actualización del contador del alumno.
            await sessionFallida.abortTransaction();

            console.log("Error esperado:", error.message);
            console.log(
                "Transacción cancelada con abortTransaction()."
            );
            console.log(
                "El pago y la actualización del alumno fueron revertidos."
            );

        } finally {
            // Liberar la sesión de la segunda transacción,
            // tanto si terminó correctamente como si falló.
            await sessionFallida.endSession();
        }

        // Estado de los datos después de la transacción fallida.
        const contadorFinal = await mostrarEstado(
            "Estado DESPUÉS",
            pagos,
            alumnos,
            idPagoInvalido
        );

        // ==========================================
        // RESUMEN FINAL
        // ==========================================

        // El contador debe haber aumentado en 1 por la transacción
        // exitosa, y la transacción fallida no debe haber cambiado nada.
        console.log("\n--- RESUMEN FINAL ---");
        console.log("Contador al inicio:", contadorInicial);
        console.log("Contador al final:", contadorFinal);
        console.log(
            "Aumento del contador:",
            contadorFinal - contadorInicial
        );

    } catch (error) {
        // Capturar errores generales, por ejemplo,
        // problemas al conectarse o acceder a la base de datos.
        console.error("Error general:", error.message);

    } finally {
        // Cerrar la conexión del cliente al finalizar el proceso,
        // incluso si se produce un error general.
        await client.close();
    }
}

// Ejecutar la función principal.
ejecutarTransacciones();
```

</details>

---

## 9. Reporte de seguridad

### Configuración

En `config/mongod.conf` se habilitó:

- `security.authorization: enabled`: toda operación exige autenticación.
- `security.keyFile`: permite que los nodos del Replica Set se autentiquen entre sí.

El `keyFile` **no se incluye en el repositorio** (se genera en cada instalación, ver Sección 5.2).

### Usuarios

| Usuario | Base donde se crea | Rol | Uso |
|---|---|---|---|
| `adminTransporte` | `admin` | `root` | Tareas administrativas. |
| `appTransporte` | `sistema-transporte-escolar` | `readWrite` sólo sobre `sistema-transporte-escolar` | Aplicación y scripts del proyecto. |

Todas las pruebas de este informe se ejecutan con `appTransporte`, no con el administrador.

Las contraseñas se ingresaron con `passwordPrompt()`, por lo que no quedan visibles en pantalla:

![Creación de usuarios (1)](docs/img/seguridad-usuarios-1.png)
![Creación de usuarios (2)](docs/img/seguridad-usuarios-2.png)

### Verificación de la configuración y del Replica Set

Archivo de configuración con `authorization: enabled` y `keyFile`. Esta captura corresponde a la instalación original del proyecto (servicio de Windows); en el repositorio la misma configuración está en `config/mongod.conf`, con la ruta del `keyFile` relativa a la carpeta del proyecto.

![Configuración de seguridad](docs/img/seguridad-configuracion.png)

Con el usuario `adminTransporte` autenticado, se consultó la configuración activa (`authorization: 'enabled'` y `keyFile`) y el estado de los tres miembros del Replica Set (PRIMARY, SECONDARY y ARBITER). También se autenticó `appTransporte`.

![Configuración activa y estado del Replica Set con autenticación](docs/img/seguridad-verificacion-configuracion.png)
![Estado del Replica Set con seguridad activa](docs/img/seguridad-estado-replicaset.png)

### Prueba de acceso sin autenticación

Se intentó consultar la colección `alumnos` sin credenciales. MongoDB rechazó la operación con el error `Unauthorized: Command find requires authentication`.

![Acceso sin autenticación rechazado (Unauthorized)](docs/img/seguridad-acceso-sin-autenticacion.png)

### Justificación

Los ataques de secuestro de datos a MongoDB se aprovecharon de instalaciones con la configuración por defecto, que no exigen usuario ni contraseña. Con `authorization: enabled`, toda operación requiere autenticación, como se comprobó en la prueba anterior.

Se crearon dos usuarios con roles distintos siguiendo el **principio de mínimo privilegio**: la aplicación sólo puede leer y escribir en su base y no puede administrar usuarios ni acceder a otras bases. El `keyFile` evita que un proceso ajeno se una al Replica Set.

---

## 10. Conclusiones

En este proyecto se diseñó e implementó, sobre MongoDB, el modelo de datos de un sistema de transporte escolar y se lo llevó de una instalación local simple a una configuración resistente a fallos y protegida.

- **Modelo:** se combinaron documentos embebidos (dirección, horario, licencia) y referencias (alumnos, responsables, pagos) según cómo se consulta y crece cada dato.
- **Consultas:** se resolvieron necesidades concretas del servicio con filtros exactos, comparaciones, notación de punto, proyecciones y búsquedas en arreglos, además de escrituras con `$set`, `$inc` y una eliminación con filtro verificado.
- **Alta disponibilidad:** el Replica Set eligió un nuevo PRIMARY en unos 16 segundos y las inserciones continuaron sin pérdida ni duplicación. La contrapartida del esquema con árbitro es que, con un nodo de datos caído, no se puede exigir confirmación por mayoría.
- **Consistencia:** la transacción garantizó que el pago y el contador del alumno se confirmen o se reviertan juntos.
- **Seguridad:** con autorización y `keyFile`, el acceso anónimo se rechaza y la aplicación opera con permisos mínimos.

Todo el procedimiento puede reproducirse desde cero siguiendo la Sección 5, con datos de ejemplo cargados desde `scripts/data/`.

### Mejoras posibles

- **Correr cada nodo en una computadora distinta.** Hoy los tres nodos del Replica Set funcionan en la misma máquina. Si esa máquina falla, se caen los tres. En un sistema real, cada nodo estaría en un equipo diferente.
- **Avisos automáticos de pagos pendientes.** El sistema ya guarda los pagos de cada responsable; se podría enviar un recordatorio cuando una cuota quede sin pagar.
- **Historial de asistencia de los alumnos.** Una colección nueva que registre qué alumnos viajaron cada día, para tener un registro completo del servicio.
- **Copias de seguridad y cifrado.** Programar backups periódicos y proteger las conexiones con TLS cuando el sistema deje de ser local.