# SQL Cheatsheet

Acest document este gandit ca referinta practica pentru SQL de la operatii de baza pana la interogari si tehnici mai avansate, folosite in analytics, aplicatii si administrare de date.

## 1. Ce este SQL

SQL este limbajul standard folosit pentru:

- definirea structurii datelor
- citirea datelor
- modificarea datelor
- controlul accesului
- administrarea tranzactiilor

Zone mari in SQL:

| Zona | Nume | Exemple |
|---|---|---|
| DDL | Data Definition Language | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DML | Data Manipulation Language | `INSERT`, `UPDATE`, `DELETE`, `MERGE` |
| DQL | Data Query Language | `SELECT` |
| DCL | Data Control Language | `GRANT`, `REVOKE` |
| TCL | Transaction Control Language | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

## 2. Structura minima a unei interogari

```sql
SELECT coloana1, coloana2
FROM tabel
WHERE conditie
ORDER BY coloana1;
```

Ordinea logica de procesare este, simplificat:

1. `FROM`
2. `JOIN`
3. `WHERE`
4. `GROUP BY`
5. `HAVING`
6. `SELECT`
7. `ORDER BY`
8. `LIMIT` sau echivalent

## 3. Tipuri de date comune

| Tip | Ce retine | Exemple |
|---|---|---|
| `INT`, `BIGINT` | numere intregi | id-uri, contoare |
| `DECIMAL(p,s)` | numere exacte | sume, preturi |
| `FLOAT`, `REAL` | numere aproximative | calcule stiintifice |
| `VARCHAR(n)` | text variabil | nume, email |
| `CHAR(n)` | text fix | coduri fixe |
| `TEXT` | text lung | descrieri |
| `DATE` | data | `2026-03-29` |
| `TIME` | ora | `14:35:00` |
| `TIMESTAMP` | data si ora | audit, evenimente |
| `BOOLEAN` | adevarat/fals | flag-uri |

## 4. SELECT de baza

```sql
SELECT *
FROM customers;
```

```sql
SELECT customer_id, first_name, city
FROM customers;
```

Reguli bune:

- evita `SELECT *` in query-uri importante
- cere explicit coloanele necesare
- foloseste alias-uri clare

## 5. Alias-uri

```sql
SELECT
    customer_id AS id,
    first_name AS prenume,
    last_name AS nume
FROM customers AS c;
```

Beneficii:

- query mai usor de citit
- diferentiere in `JOIN`
- output mai clar pentru rapoarte

## 6. Filtrare cu `WHERE`

```sql
SELECT *
FROM orders
WHERE status = 'SHIPPED';
```

Operatori uzuali:

| Operator | Rol |
|---|---|
| `=` | egal |
| `<>` sau `!=` | diferit |
| `>` `<` `>=` `<=` | comparatii numerice/date |
| `AND` | toate conditiile |
| `OR` | cel putin una |
| `NOT` | negare |

Exemple:

```sql
SELECT *
FROM employees
WHERE department = 'Finance'
  AND salary > 5000;
```

```sql
SELECT *
FROM products
WHERE category = 'Laptop'
   OR category = 'Monitor';
```

## 7. `IN`, `BETWEEN`, `LIKE`, `IS NULL`

```sql
SELECT *
FROM orders
WHERE status IN ('NEW', 'PROCESSING', 'FAILED');
```

```sql
SELECT *
FROM payments
WHERE amount BETWEEN 100 AND 500;
```

```sql
SELECT *
FROM customers
WHERE email LIKE '%@company.com';
```

```sql
SELECT *
FROM employees
WHERE manager_id IS NULL;
```

Observatii:

- `BETWEEN` este inclusiv la capete
- `%` in `LIKE` inseamna orice secventa de caractere
- `_` in `LIKE` inseamna un singur caracter
- `NULL` nu se compara cu `=`; se foloseste `IS NULL` sau `IS NOT NULL`

## 8. Sortare si limitare

```sql
SELECT *
FROM products
ORDER BY price DESC, name ASC;
```

```sql
SELECT *
FROM logs
ORDER BY created_at DESC
LIMIT 100;
```

In unele baze de date se folosesc si:

- `TOP 10` in SQL Server
- `FETCH FIRST 10 ROWS ONLY` in unele dialecte ANSI/Oracle-like

### `DISTINCT`, `CAST` si conversii

```sql
SELECT DISTINCT city
FROM customers;
```

```sql
SELECT CAST('123' AS INT);
SELECT CAST(order_date AS DATE);
```

```sql
SELECT CONVERT(VARCHAR(10), order_date, 120);
```

Ce fac:

- `DISTINCT` elimina duplicatele din rezultatul selectat
- `CAST` converteste explicit un tip de date in altul
- `CONVERT` face aceeasi conversie in anumite dialecte, mai ales SQL Server

Cand le folosesti:

- `DISTINCT` cand vrei valori unice, dar fii atent la cost si la semantica
- `CAST` cand ai nevoie de conversie clara si portabila
- `CONVERT` cand lucrezi in SQL Server sau in dialecte care il suporta nativ

Exemple utile:

```sql
SELECT CAST(amount AS DECIMAL(10,2))
FROM orders;
```

```sql
SELECT CAST(customer_id AS VARCHAR(20))
FROM customers;
```

```sql
SELECT NULLIF(discount, 0)
FROM order_items;
```

## Functii de igienizare si conversie

| Functie | Ce face |
|---|---|
| `COALESCE` | intoarce prima valoare nenula |
| `NULLIF` | transforma o valoare intr-un `NULL` daca este egala cu alta |
| `CAST` | conversie explicita de tip |
| `CONVERT` | conversie explicita, dialect-specific |
| `ROUND` | rotunjeste numere |
| `FLOOR` | rotunjeste in jos |
| `CEILING` / `CEIL` | rotunjeste in sus |

## 9. Insert, update, delete

## `INSERT`

```sql
INSERT INTO customers (customer_id, first_name, last_name, city)
VALUES (101, 'Ana', 'Popescu', 'Bucuresti');
```

Insert multiplu:

```sql
INSERT INTO customers (customer_id, first_name, last_name)
VALUES
    (102, 'Mihai', 'Ionescu'),
    (103, 'Ioana', 'Georgescu');
```

## `UPDATE`

```sql
UPDATE customers
SET city = 'Cluj-Napoca'
WHERE customer_id = 101;
```

## `DELETE`

```sql
DELETE FROM customers
WHERE customer_id = 103;
```

Atentie:

- fara `WHERE`, `UPDATE` si `DELETE` afecteaza toate randurile

## 10. DDL: creare si modificare tabele

## `CREATE TABLE`

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE,
    city VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## `ALTER TABLE`

```sql
ALTER TABLE customers
ADD phone VARCHAR(30);
```

```sql
ALTER TABLE customers
ALTER COLUMN phone TYPE VARCHAR(50);
```

## `DROP TABLE`

```sql
DROP TABLE customers;
```

## `TRUNCATE`

```sql
TRUNCATE TABLE staging_events;
```

Diferenta practica:

- `DELETE` sterge randuri si poate folosi `WHERE`
- `TRUNCATE` goleste rapid tabelul complet
- `DROP` sterge structura tabelului

## 11. Chei si constrangeri

| Constrangere | Rol |
|---|---|
| `PRIMARY KEY` | identifica unic fiecare rand |
| `FOREIGN KEY` | leaga tabele intre ele |
| `UNIQUE` | impune unicitate |
| `NOT NULL` | coloana obligatorie |
| `CHECK` | valideaza o regula |
| `DEFAULT` | pune valoare implicita |

Exemplu:

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    amount DECIMAL(10,2) CHECK (amount >= 0),
    status VARCHAR(30) DEFAULT 'NEW',
    CONSTRAINT fk_orders_customer
        FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

## 12. Agregari

Functii uzuale:

- `COUNT`
- `SUM`
- `AVG`
- `MIN`
- `MAX`

```sql
SELECT COUNT(*) AS total_orders
FROM orders;
```

```sql
SELECT
    customer_id,
    COUNT(*) AS nr_comenzi,
    SUM(amount) AS suma_totala
FROM orders
GROUP BY customer_id;
```

## 13. `GROUP BY` si `HAVING`

`WHERE` filtreaza randuri inainte de agregare.

`HAVING` filtreaza grupuri dupa agregare.

```sql
SELECT
    department,
    AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 7000;
```

## 14. JOIN-uri

## `INNER JOIN`

Returneaza doar randurile care au corespondenta in ambele tabele.

```sql
SELECT
    o.order_id,
    c.first_name,
    o.amount
FROM orders o
INNER JOIN customers c
    ON o.customer_id = c.customer_id;
```

## `LEFT JOIN`

Pastreaza toate randurile din stanga, chiar daca nu exista match in dreapta.

```sql
SELECT
    c.customer_id,
    c.first_name,
    o.order_id
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id;
```

## `RIGHT JOIN`

Simetric cu `LEFT JOIN`, dar pastrand toate randurile din dreapta.

## `FULL OUTER JOIN`

Pastreaza toate randurile din ambele tabele.

## `CROSS JOIN`

Produce produs cartezian intre doua tabele.

```sql
SELECT *
FROM colors
CROSS JOIN sizes;
```

Foloseste cu grija, pentru ca poate genera foarte multe randuri.

## 15. Subquery

## Subquery in `WHERE`

```sql
SELECT *
FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE region = 'EMEA'
);
```

## Subquery scalar

```sql
SELECT
    employee_id,
    salary,
    (SELECT AVG(salary) FROM employees) AS avg_company_salary
FROM employees;
```

## Correlated subquery

```sql
SELECT e.employee_id, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

## 16. `EXISTS`

`EXISTS` este foarte util cand te intereseaza daca exista macar un rand corelat.

```sql
SELECT c.customer_id, c.first_name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

Este adesea mai potrivit decat `IN` pentru anumite pattern-uri de performanta.

## 17. CTE: `WITH`

CTE inseamna Common Table Expression.

```sql
WITH high_value_orders AS (
    SELECT order_id, customer_id, amount
    FROM orders
    WHERE amount > 1000
)
SELECT *
FROM high_value_orders;
```

Cand e bun:

- query-uri mai lizibile
- logica impartita pe pasi
- recursivitate

## 18. Window functions

Foarte importante in analytics si raportare.

## `ROW_NUMBER`

```sql
SELECT
    employee_id,
    department,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department
        ORDER BY salary DESC
    ) AS rn
FROM employees;
```

## `RANK` si `DENSE_RANK`

```sql
SELECT
    employee_id,
    salary,
    RANK() OVER (ORDER BY salary DESC) AS salary_rank,
    DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_salary_rank
FROM employees;
```

## `SUM OVER`

```sql
SELECT
    order_id,
    customer_id,
    amount,
    SUM(amount) OVER (
        PARTITION BY customer_id
        ORDER BY order_id
    ) AS running_total
FROM orders;
```

Window functions:

- nu reduc numarul de randuri ca `GROUP BY`
- calculeaza valori pe o "fereastra" logica de randuri

## 19. `CASE WHEN`

```sql
SELECT
    order_id,
    amount,
    CASE
        WHEN amount >= 1000 THEN 'high'
        WHEN amount >= 300 THEN 'medium'
        ELSE 'low'
    END AS order_bucket
FROM orders;
```

Foarte util pentru:

- clasificari
- mapari de status
- metrici derivate

## 20. Operatii pe seturi

| Operator | Ce face |
|---|---|
| `UNION` | combina rezultate distincte |
| `UNION ALL` | combina rezultate, pastrand duplicatele |
| `INTERSECT` | pastreaza randurile comune |
| `EXCEPT` | scade randurile din al doilea set |

Exemplu:

```sql
SELECT email FROM customers_2025
UNION
SELECT email FROM customers_2026;
```

## 21. View-uri

```sql
CREATE VIEW active_customers AS
SELECT customer_id, first_name, last_name
FROM customers
WHERE is_active = TRUE;
```

Rol:

- ascund complexitate
- standardizeaza access patterns
- pot simplifica reporting-ul

## 22. Indexuri

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

```sql
CREATE INDEX idx_orders_status_created_at
ON orders(status, created_at);
```

Ce fac:

- accelereaza cautarea si join-urile
- costa spatiu
- incetinesc scrierile daca sunt prea multe

Semne ca ai nevoie de index:

- query lent pe coloane filtrate frecvent
- join-uri repetate pe aceleasi chei
- sortari frecvente pe aceleasi coloane

## 23. Tranzactii

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE account_id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE account_id = 2;

COMMIT;
```

Daca apare o eroare:

```sql
ROLLBACK;
```

Concept important:

- o tranzactie grupeaza mai multe operatii intr-o unitate atomica

## 24. ACID pe scurt

| Principiu | Inteles |
|---|---|
| Atomicity | totul sau nimic |
| Consistency | datele raman valide |
| Isolation | tranzactiile nu se incurca intre ele necontrolat |
| Durability | dupa commit, datele persista |

## 25. Izolare si locking

Niveluri uzuale de izolare:

- read uncommitted
- read committed
- repeatable read
- serializable

Probleme clasice:

- dirty reads
- non-repeatable reads
- phantom reads
- deadlocks

Comanda utila in unele cazuri:

```sql
SELECT *
FROM orders
WHERE order_id = 10
FOR UPDATE;
```

Aceasta blocheaza randurile selectate pentru update concurent.

## 26. Upsert si `MERGE`

Dialectele SQL difera.

Exemple uzuale:

## PostgreSQL

```sql
INSERT INTO customers (customer_id, email, city)
VALUES (101, 'ana@company.com', 'Bucuresti')
ON CONFLICT (customer_id)
DO UPDATE SET
    email = EXCLUDED.email,
    city = EXCLUDED.city;
```

## SQL Server / Oracle-like `MERGE`

```sql
MERGE INTO customers AS target
USING staging_customers AS source
ON target.customer_id = source.customer_id
WHEN MATCHED THEN
    UPDATE SET target.city = source.city
WHEN NOT MATCHED THEN
    INSERT (customer_id, city)
    VALUES (source.customer_id, source.city);
```

## 27. Date si timp

Exemple frecvente:

```sql
SELECT CURRENT_DATE;
SELECT CURRENT_TIMESTAMP;
```

```sql
SELECT *
FROM orders
WHERE created_at >= CURRENT_DATE - INTERVAL '7 days';
```

Functii exacte difera intre PostgreSQL, MySQL, SQL Server, Oracle.

Ideea de baza ramane:

- extragi componente din data
- faci aritmetica pe date
- agregi pe zi, luna, an

## 28. String functions utile

```sql
SELECT
    UPPER(first_name),
    LOWER(email),
    TRIM(city),
    LENGTH(first_name)
FROM customers;
```

Functii comune:

- `UPPER`
- `LOWER`
- `TRIM`
- `SUBSTRING`
- `CONCAT`
- `REPLACE`
- `COALESCE`

## 29. `COALESCE`

Intoarce prima valoare nenula.

```sql
SELECT
    customer_id,
    COALESCE(phone, mobile_phone, 'no-phone') AS preferred_phone
FROM customers;
```

Foarte util pentru:

- default-uri in rapoarte
- coloane optionale
- eliminarea `NULL` in output

## 30. Query tuning de baza

Reguli practice:

- evita `SELECT *`
- filtreaza cat mai devreme
- pune index pe coloane folosite frecvent in `JOIN`, `WHERE`, `ORDER BY`
- evita functii pe coloane indexate in filtre, daca poti
- verifica planul de executie
- fii atent la cardinalitate si la explozia de randuri in `JOIN`

## 31. `EXPLAIN`

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 101;
```

Ajuta sa vezi:

- scan secvential vs index scan
- cost estimat
- ordinea join-urilor
- posibile bottleneck-uri

In unele sisteme exista:

- `EXPLAIN ANALYZE`
- execution plan grafic

## 32. Erori si capcane frecvente

## `NULL` strica logica asteptata

```sql
SELECT *
FROM customers
WHERE phone = NULL;
```

Aceasta este gresita.

Corect:

```sql
SELECT *
FROM customers
WHERE phone IS NULL;
```

## `LEFT JOIN` anulat accidental

```sql
SELECT *
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
WHERE o.status = 'NEW';
```

Acest `WHERE` poate transforma logic rezultatul intr-un `INNER JOIN`.

## Lipsa lui `WHERE` la `UPDATE` sau `DELETE`

Este una dintre cele mai costisitoare greseli operationale.

## Grupare incorecta

Toate coloanele non-agregate din `SELECT` trebuie de regula sa fie in `GROUP BY`, in functie de dialect si reguli.

## 33. Modele utile de interogare

## Top N per grup

```sql
WITH ranked AS (
    SELECT
        employee_id,
        department,
        salary,
        ROW_NUMBER() OVER (
            PARTITION BY department
            ORDER BY salary DESC
        ) AS rn
    FROM employees
)
SELECT *
FROM ranked
WHERE rn <= 3;
```

## Duplicates detection

```sql
SELECT email, COUNT(*) AS cnt
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;
```

## Anti-join

Clienti fara comenzi:

```sql
SELECT c.customer_id, c.first_name
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
WHERE o.customer_id IS NULL;
```

## 34. Permisiuni

```sql
GRANT SELECT, INSERT ON orders TO analyst_user;
REVOKE DELETE ON orders FROM analyst_user;
```

In enterprise, accesul se da de regula prin:

- roluri
- grupuri
- service accounts
- principii de least privilege

## 35. Staging, warehouse, OLTP, OLAP

Unde apare SQL:

| Context | Caracteristici |
|---|---|
| OLTP | multe tranzactii mici, aplicatii operationale |
| OLAP | analytics, scanari mari, agregari |
| staging | date brute, intermediare |
| data warehouse | modelare dimensionala, raportare, BI |

Ce merge bine in OLTP nu este intotdeauna optim in OLAP si invers.

## 36. Diferente intre dialecte

SQL nu este identic peste tot.

Diferente apar la:

- limitare rezultate: `LIMIT`, `TOP`, `FETCH`
- upsert: `ON CONFLICT`, `MERGE`, `INSERT ... ON DUPLICATE KEY`
- functii de data
- tipuri de date
- quoting de identificatori

Exemple de platforme:

- PostgreSQL
- MySQL
- SQL Server
- Oracle
- SQLite
- Snowflake
- BigQuery

## 37. Checklist practic pentru query-uri sanatoase

- defineste clar ce randuri vrei
- alege coloanele explicit
- verifica logica cu `NULL`
- intelege cardinalitatea join-urilor
- foloseste agregari si window functions corect
- adauga indexuri unde chiar ajuta
- ruleaza `EXPLAIN` pentru query-uri lente
- protejeaza `UPDATE` si `DELETE` cu `WHERE`
- foloseste tranzactii pentru operatii corelate

## 38. Rezumat scurt

SQL inseamna mult mai mult decat `SELECT`. Ca sa lucrezi bine, ai nevoie de baza solida pe filtrare, join-uri si agregari, apoi pe CTE-uri, window functions, tranzactii, indexuri si performanta. Daca stapanesti aceste blocuri, poti citi si scrie interogari robuste atat in aplicatii, cat si in analytics sau platform engineering.

## 39. `EXISTS` vs `IN` vs `JOIN`

Acestea rezolva probleme similare, dar nu sunt identice.

## `IN`

```sql
SELECT *
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
);
```

## `EXISTS`

```sql
SELECT *
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

## `JOIN`

```sql
SELECT DISTINCT c.*
FROM customers c
JOIN orders o
    ON o.customer_id = c.customer_id;
```

Cand alegi fiecare:

- `IN` cand lista este mica sau logica este simpla
- `EXISTS` cand vrei doar sa verifici existenta unei potriviri
- `JOIN` cand ai nevoie si de coloane din ambele tabele

## 40. Self join si relatii ierarhice

```sql
SELECT
    e.employee_id,
    e.first_name,
    m.first_name AS manager_name
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.employee_id;
```

Util pentru:

- organigrame
- relatii copil-parinte
- comparatii intre randuri din acelasi tabel

## 41. Seturi avansate si `DISTINCT` extins

```sql
SELECT DISTINCT department
FROM employees;
```

```sql
SELECT COUNT(DISTINCT customer_id) AS unique_customers
FROM orders;
```

In PostgreSQL exista si:

```sql
SELECT DISTINCT ON (department)
    department,
    employee_id,
    salary
FROM employees
ORDER BY department, salary DESC;
```

Acesta pastreaza primul rand pentru fiecare grup definit in `DISTINCT ON`.

## 42. Functii de date si timp mai avansate

Functiile difera intre dialecte, dar ideile sunt aceleasi.

```sql
SELECT EXTRACT(YEAR FROM created_at) AS year
FROM orders;
```

```sql
SELECT DATE_TRUNC('month', created_at) AS month_start
FROM orders;
```

```sql
SELECT DATEDIFF(day, start_date, end_date) AS days_between
FROM subscriptions;
```

```sql
SELECT DATEADD(day, 7, created_at)
FROM orders;
```

```sql
SELECT created_at AT TIME ZONE 'UTC'
FROM events;
```

Foloseste-le pentru:

- raportare pe zi/luna/an
- ferestre de timp
- calcul de durate
- conversii intre fusuri orare

## 43. String aggregation si liste

```sql
SELECT
    customer_id,
    STRING_AGG(product_name, ', ') AS products
FROM order_items
GROUP BY customer_id;
```

Alte variante comune:

- `GROUP_CONCAT` in MySQL
- `LISTAGG` in Oracle-like systems

Cand e util:

- raportare compacta
- exporturi
- rezumate per grup

## 44. JSON in SQL

In multe baze moderne, JSON este important pentru date semi-structurate.

```sql
SELECT data->>'name' AS name
FROM events;
```

```sql
SELECT JSON_VALUE(payload, '$.user.id')
FROM api_logs;
```

Utilizari:

- evenimente aplicative
- payload-uri API
- coloane flexibile in staging sau analytics

Atentie:

- functiile JSON sunt foarte dialect-specific
- indexarea pe JSON necesita deseori optiuni speciale

## 45. Recursive CTE

```sql
WITH RECURSIVE org_tree AS (
    SELECT employee_id, manager_id, first_name, 0 AS level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT e.employee_id, e.manager_id, e.first_name, ot.level + 1
    FROM employees e
    JOIN org_tree ot
        ON e.manager_id = ot.employee_id
)
SELECT *
FROM org_tree;
```

Cand il folosesti:

- arbori
- ierarhii
- traversari recursive
- grafuri simple

## 46. Temporary tables si staging logic

```sql
CREATE TEMP TABLE tmp_high_value_orders AS
SELECT *
FROM orders
WHERE amount > 1000;
```

```sql
CREATE TABLE #temp_orders (
    order_id INT,
    amount DECIMAL(10,2)
);
```

Folosite pentru:

- preprocesare
- debug
- pipeline-uri ETL
- interogari intermediare

## 47. Views si materialized views

```sql
CREATE VIEW v_active_customers AS
SELECT customer_id, first_name, last_name
FROM customers
WHERE is_active = TRUE;
```

```sql
CREATE MATERIALIZED VIEW mv_monthly_sales AS
SELECT DATE_TRUNC('month', created_at) AS month_start, SUM(amount) AS total
FROM orders
GROUP BY 1;
```

Materialized view:

- stocheaza rezultatul
- accelereaza citirile
- trebuie refresh-uit explicit sau programat, in functie de sistem

## 48. Stored procedures si functii

```sql
CALL refresh_sales_report();
```

```sql
SELECT get_customer_lifetime_value(101);
```

Folosite pentru:

- logica repetitiva
- encapsulare business logic
- operatii controlate in baza de date

Atentie:

- in multe echipe business logic complex se pastreaza in aplicatie, nu in DB
- procedurile pot deveni greu de testat daca sunt prea mari

## 49. Indexuri avansate si partitioning

```sql
CREATE INDEX idx_orders_created_at
ON orders(created_at);
```

```sql
CREATE INDEX idx_orders_lower_email
ON customers (LOWER(email));
```

Partitioning:

- imparte un tabel mare in parti mai mici
- ajuta la volume mari, arhivare si pruning
- este foarte dependent de baza folosita

Cand ai de obicei nevoie:

- tabele foarte mari
- retentie pe intervale de timp
- scans prea costisitoare

## 50. Monitoring si troubleshooting

Cand o interogare este lenta, verifica:

- planul de executie
- indexurile folosite
- cardinalitatea join-urilor
- filtrele pe coloane indexate
- lock-uri si blocking
- statistici vechi

Comenzi utile in unele sisteme:

```sql
SHOW INDEX FROM orders;
```

```sql
ANALYZE orders;
```

```sql
VACUUM;
```

Acestea sunt dialect-specific, dar apar frecvent in administrare.

## 51. Checklist extins pentru SQL bun

- foloseste `DISTINCT` doar cand chiar ai nevoie
- foloseste `CAST` sau `CONVERT` cand tipurile nu se potrivesc
- prefera `EXISTS` pentru verificari de existenta
- alege `JOIN` cand ai nevoie de date din ambele tabele
- foloseste `GROUP BY` + `HAVING` pentru agregari corecte
- pune `WHERE` pe `UPDATE` si `DELETE`
- foloseste `CTE` pentru lizibilitate
- foloseste window functions pentru top N, ranking si running totals
- foloseste tranzactii pentru seturi de schimbari corelate
- verifica `EXPLAIN` inainte de optimizari
- evita sa impingi business logic foarte mare in SQL fara motiv clar
