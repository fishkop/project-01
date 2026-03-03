# project-01

PostgreSQL Setup fuer die Datenbank `helloKitty` mit Rollen, Tabelle, Rechten und Beispieldaten.

## Dateien
- `setup_hellokitty.sh`
- `Anforderung-01.txt`
- `README.md`

## Voraussetzungen
- PostgreSQL lokal installiert und gestartet
- Ein vorhandener Admin-User, z. B. `sire`
- `psql` im `PATH`

## Ausfuehrung
```bash
PG_SUPERUSER=sire bash setup_hellokitty.sh
```

Optional:
```bash
DB_NAME=helloKitty \
PG_SUPERUSER=sire \
HK_RW_PASSWORD='rw_secret' \
HK_RO_PASSWORD='ro_secret' \
bash setup_hellokitty.sh
```

## Skript
```bash
#!/usr/bin/env bash
set -euo pipefail

# Usage:
#   PG_SUPERUSER=postgres \
#   HK_RW_PASSWORD='rw_secret' \
#   HK_RO_PASSWORD='ro_secret' \
#   ./setup_hellokitty.sh
#
# Optional:
#   DB_NAME=helloKitty

DB_NAME="${DB_NAME:-helloKitty}"
PG_SUPERUSER="${PG_SUPERUSER:-postgres}"

RW_GROUP="hk_rw_group"
RO_GROUP="hk_ro_group"
RW_USER="hk_app_rw"
RO_USER="hk_app_ro"

RW_PASSWORD="${HK_RW_PASSWORD:-rw_password_change_me}"
RO_PASSWORD="${HK_RO_PASSWORD:-ro_password_change_me}"

echo "[1/4] Creating roles and database..."
psql -v ON_ERROR_STOP=1 -U "$PG_SUPERUSER" -d postgres <<SQL
DO \$\$
BEGIN
  IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = '${RW_GROUP}') THEN
    CREATE ROLE ${RW_GROUP} NOLOGIN;
  END IF;
  IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = '${RO_GROUP}') THEN
    CREATE ROLE ${RO_GROUP} NOLOGIN;
  END IF;
  IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = '${RW_USER}') THEN
    CREATE ROLE ${RW_USER} LOGIN PASSWORD '${RW_PASSWORD}';
  ELSE
    ALTER ROLE ${RW_USER} WITH LOGIN PASSWORD '${RW_PASSWORD}';
  END IF;
  IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = '${RO_USER}') THEN
    CREATE ROLE ${RO_USER} LOGIN PASSWORD '${RO_PASSWORD}';
  ELSE
    ALTER ROLE ${RO_USER} WITH LOGIN PASSWORD '${RO_PASSWORD}';
  END IF;
END
\$\$;

GRANT ${RW_GROUP} TO ${RW_USER};
GRANT ${RO_GROUP} TO ${RO_USER};

SELECT format('CREATE DATABASE %I OWNER %I', '${DB_NAME}', '${RW_GROUP}')
WHERE NOT EXISTS (SELECT 1 FROM pg_database WHERE datname = '${DB_NAME}')
\gexec
SQL

echo "[2/4] Creating schema objects..."
psql -v ON_ERROR_STOP=1 -U "$PG_SUPERUSER" -d "$DB_NAME" <<'SQL'
CREATE SEQUENCE IF NOT EXISTS meinekitties_id_seq
  START WITH 3000
  INCREMENT BY 10
  MINVALUE 3000;

CREATE TABLE IF NOT EXISTS "MeineKitties" (
  kitty_id integer PRIMARY KEY DEFAULT nextval('meinekitties_id_seq'),
  name text NOT NULL UNIQUE CHECK (length(btrim(name)) > 0),
  geburtsdatum char(6) NOT NULL
    CHECK (
      geburtsdatum ~ '^[0-9]{6}$'
      AND to_char(to_date(geburtsdatum, 'DDMMYY'), 'DDMMYY') = geburtsdatum
    ),
  rasse text,
  geschlecht text NOT NULL CHECK (geschlecht IN ('maennlich', 'männlich', 'weiblich', 'divers')),
  farbe text,
  wert numeric(10,2) CHECK (wert >= 0)
);
SQL

echo "[3/4] Applying permissions..."
psql -v ON_ERROR_STOP=1 -U "$PG_SUPERUSER" -d "$DB_NAME" <<SQL
GRANT CONNECT ON DATABASE "${DB_NAME}" TO ${RW_GROUP}, ${RO_GROUP};
GRANT USAGE ON SCHEMA public TO ${RW_GROUP}, ${RO_GROUP};

GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE "MeineKitties" TO ${RW_GROUP};
GRANT USAGE, SELECT ON SEQUENCE meinekitties_id_seq TO ${RW_GROUP};

GRANT SELECT ON TABLE "MeineKitties" TO ${RO_GROUP};
SQL

echo "[4/4] Inserting sample data..."
psql -v ON_ERROR_STOP=1 -U "$PG_SUPERUSER" -d "$DB_NAME" <<'SQL'
DO $$
DECLARE
  male_label text := 'maennlich';
BEGIN
  IF EXISTS (
    SELECT 1
    FROM pg_attribute a
    JOIN pg_class c ON c.oid = a.attrelid
    JOIN pg_namespace n ON n.oid = c.relnamespace
    JOIN pg_type t ON t.oid = a.atttypid
    JOIN pg_enum e ON e.enumtypid = t.oid
    WHERE n.nspname = 'public'
      AND c.relname = 'MeineKitties'
      AND a.attname = 'geschlecht'
      AND e.enumlabel = 'männlich'
  ) THEN
    male_label := 'männlich';
  END IF;

  EXECUTE format($fmt$
    INSERT INTO "MeineKitties" (name, geburtsdatum, rasse, geschlecht, farbe, wert) VALUES
      ('Minka',  '010123', 'Europaeisch Kurzhaar', 'weiblich',  'schwarz',      150.00),
      ('Simba',  '120822', 'Maine Coon',            %L,          'rot',          900.00),
      ('Luna',   '230521', 'Siam',                  'weiblich',  'creme',        700.00),
      ('Felix',  '040720', 'Britisch Kurzhaar',     %L,          'grau',         650.00),
      ('Nala',   '151119', 'Bengal',                'weiblich',  'goldbraun',   1200.00),
      ('Oreo',   '060618', 'Ragdoll',               'divers',    'schwarz-weiss',800.00),
      ('Kira',   '171017', 'Norwegische Waldkatze', 'weiblich',  'tabby',        500.00),
      ('Tiger',  '280916', 'Sibirisch',             %L,          'braun',        550.00),
      ('Coco',   '090815', 'Perser',                'divers',    'weiss',        450.00),
      ('Milo',   '201214', 'Abessinier',            %L,          'rehbraun',     750.00)
    ON CONFLICT (name) DO NOTHING
  $fmt$, male_label, male_label, male_label, male_label);
END
$$;
SQL

echo "Done. Database '${DB_NAME}' is ready."
```

## Testverlauf
### 1) Erster Lauf
```text
[1/4] Creating roles and database...
psql: error: connection to server on socket "/tmp/.s.PGSQL.5432" failed: Operation not permitted
```

### 2) Lauf mit Rechten, aber falscher DB-User (Default `postgres`)
```text
[1/4] Creating roles and database...
psql: error: connection to server on socket "/tmp/.s.PGSQL.5432" failed: FATAL:  role "postgres" does not exist
```

### 3) Lauf mit `PG_SUPERUSER=sire` vor Skriptanpassung
```text
[4/4] Inserting sample data...
ERROR:  invalid input value for enum geschlecht_typ: "maennlich"
```

### 4) Nach Skriptanpassung: erfolgreicher Lauf
```text
PG_SUPERUSER=sire bash setup_hellokitty.sh
[1/4] Creating roles and database...
...
[4/4] Inserting sample data...
DO
Done. Database 'helloKitty' is ready.
```

## Ergebnis
- Setup ist idempotent (mehrfach ausfuehrbar).
- Rechte fuer Read/Write- und Read-Only-Rollen sind gesetzt.
- Beispieldaten werden ohne Duplikate eingefuegt (`ON CONFLICT DO NOTHING`).
