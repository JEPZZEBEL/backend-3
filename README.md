# batch-demo (Spring Boot + Spring Batch)

Proyecto de ejemplo para procesar datos en **Spring Batch** con **Spring Boot 3.5.x**.  
El repositorio incluye dos caminos de trabajo (demos) que puedes usar según tu objetivo:

1) **Demo simple “people”**: lee `src/main/resources/data.csv` y escribe un archivo `output.txt` transformado.  
2) **Job “dailyTransactions” (más realista)**: procesa un CSV de transacciones bancarias con validaciones, escritura JDBC y listeners de resumen/errores.

> ⚠️ **Importante**: el código mezcla ambos ejemplos y hay diferencias de paquetes/SQL que debes ajustar antes de usar en producción. En la sección **TODO / Inconsistencias** más abajo tienes un checklist para dejarlo redondo.

---

## 📁 Estructura relevante

src/main/java/com/duoc/batch_demo/
├─ BatchDemoApplication.java
├─ DataSourceConfiguration.java # H2 en memoria + schema-all.sql
├─ config/
│ ├─ ReaderConfig.java # (demo people) lector CSV
│ ├─ ProcessorConfig.java # (demo people) processor de Person
│ └─ WriterConfig.java # (demo people) writer a output.txt
├─ job/
│ └─ DailyTransactionsJobConfig.java # (txns) job/step, parametros, paralelismo
├─ listener/
│ ├─ DailySummaryListener.java # (txns) resumen diario
│ └─ ErrorSkipListener.java # (txns) log de errores/skip
├─ model/ / domain/
│ └─ TransactionRecord.java # (txns) POJO de transacción
├─ oi/ (io)
│ ├─ CsvReadersConfig.java # (txns) lector CSV parametrizable
│ └─ JdbcWritersConfig.java # (txns) writer JDBC parametrizable
└─ processor/
└─ TransactionProcessor.java # (txns) validaciones y normalización

makefile
Copiar código

Recursos:
src/main/resources/
├─ application.properties # H2 en memoria
├─ data.csv # (demo people)
└─ schema-all.sql # tablas Spring Batch + tabla people

yaml
Copiar código

---

## ✅ Requisitos

- **Java 17+**  
- **Maven** (`mvnw`/`mvnw.cmd`)  
- Opción base: **H2** en memoria  
- Opción avanzada: **PostgreSQL**

---

## 🚀 Cómo ejecutar

### Opción A — Demo simple “people” (sin parámetros)

```bash
./mvnw spring-boot:run
Genera un output.txt en el directorio raíz.

Opción B — Job “dailyTransactions” (con parámetros)
El CSV debe tener cabecera:

Copiar código
externalId,accountId,txnDate,amount,currency,txnType,notes
Ejemplo de ejecución:

bash
Copiar código
./mvnw spring-boot:run \
  -Dspring-boot.run.arguments="--job.name=dailyTransactionsJob day=2025-08-31 inputPath=/ruta/a/transactions.csv"
Parámetros:

day=YYYY-MM-DD → fecha del lote

inputPath=/ruta/al/csv → archivo CSV

También puedes ejecutar el JAR:

bash
Copiar código
java -jar target/batch-demo-0.0.1-SNAPSHOT.jar --job.name=dailyTransactionsJob day=2025-08-31 inputPath=/ruta/txn.csv
🗄️ Base de datos
Por defecto usa H2 con schema-all.sql.
Para dailyTransactions necesitas crear estas tablas (ejemplo PostgreSQL):

sql
Copiar código
CREATE TABLE bank_transaction (...);
CREATE TABLE daily_summary (...);
CREATE TABLE batch_error_log (...);
🔎 Actuator
GET /actuator/health

GET /actuator/info

🧪 Pruebas
bash
Copiar código
./mvnw test
🛠️ TODO / Inconsistencias detectadas
Unificar model vs domain para TransactionRecord.

Revisar fuentes de Person/PersonItemProcessor.

Crear tablas bank_transaction, daily_summary, batch_error_log.

Adaptar SQL ON CONFLICT si mantienes H2.

Revisar pom.xml (Java version, PostgreSQL driver).

🧭 Comandos útiles
bash
Copiar código
./mvnw clean package
./mvnw spring-boot:run
java -jar target/batch-demo-0.0.1-SNAPSHOT.jar --job.name=dailyTransactionsJob ...
