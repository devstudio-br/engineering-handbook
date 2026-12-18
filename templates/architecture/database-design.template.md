
# {{PRODUCT_NAME}} — Database Design

### `{Data Architecture & Database Engineering — Dev Studio}`

<!--
Replace all placeholders with actual project information.

This template covers:
- Conceptual data modeling
- Logical data modeling
- Physical data modeling
- Data dictionary
- Data integrity
- Database migrations
- Security and privacy
- Performance
- Backup and recovery

SQL and Prisma examples use PostgreSQL.
Adapt them to the selected database technology.

Never include production credentials or personal data.
-->

## 1. Document Information

| Field | Information |
|-------|-------------|
| Product | {{PRODUCT_NAME}} |
| Document ID | DB-001 |
| Version | {{DOCUMENT_VERSION}} |
| Author | {{AUTHOR}} |
| Reviewer | {{REVIEWER_OR_NA}} |
| Created At | {{YYYY-MM-DD}} |
| Last Updated | {{YYYY-MM-DD}} |
| Status | Draft |
| Database Version | {{DATABASE_VERSION}} |
| Schema Baseline | {{TAG_OR_COMMIT_SHA}} |

## 2. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1.0 | {{YYYY-MM-DD}} | {{AUTHOR}} | Initial database design |

## 3. Introduction

### 3.1 Purpose

{{DOCUMENT_PURPOSE}}

### 3.2 Scope

{{DATABASE_SCOPE}}

### 3.3 Related Documents

| Document | Reference |
|----------|-----------|
| Product Vision | {{PRODUCT_VISION_PATH}} |
| Requirements Specification | {{REQUIREMENTS_PATH}} |
| Software Architecture | {{ARCHITECTURE_PATH}} |
| OpenAPI Specification | {{OPENAPI_PATH}} |
| Architecture Decision Records | {{ADR_PATH}} |

## 4. Database Requirements

### 4.1 Functional Requirements

| Requirement | Data Requirement | Related Entity |
|-------------|------------------|----------------|
| FR-{{NUMBER}} | {{DESCRIPTION}} | {{ENTITY}} |

### 4.2 Non-functional Requirements

| Requirement | Attribute | Target |
|-------------|-----------|--------|
| NFR-{{NUMBER}} | Performance | {{TARGET}} |
| NFR-{{NUMBER}} | Availability | {{TARGET}} |
| NFR-{{NUMBER}} | Security | {{TARGET}} |
| NFR-{{NUMBER}} | Recoverability | {{TARGET}} |

### 4.3 Business Rules

| Rule | Description | Enforcement |
|------|-------------|-------------|
| BR-{{NUMBER}} | {{BUSINESS_RULE}} | {{ENFORCEMENT_METHOD}} |

### 4.4 Data Volume Estimation

| Entity | Initial Volume | Monthly Growth | Estimated Annual Volume |
|--------|----------------|----------------|-------------------------|
| {{ENTITY}} | {{VOLUME}} | {{GROWTH}} | {{VOLUME}} |

<!--
Clearly identify estimates and their assumptions.
Do not present estimated volumes as measured values.
-->

## 5. Database Technology

### 5.1 Technology Selection

| Field | Decision |
|-------|----------|
| Database Model | {{DATABASE_MODEL}} |
| Database Management System | {{DBMS}} |
| Database Version | {{VERSION}} |
| ORM / Query Builder | {{TECHNOLOGY}} |
| Migration Tool | {{TOOL}} |
| Hosting | {{HOSTING}} |
| Character Encoding | UTF-8 |
| Time Zone Strategy | UTC |

### 5.2 Selection Rationale

{{DATABASE_SELECTION_RATIONALE}}

### 5.3 Related Architecture Decision

[ADR-{{NUMBER}} — Database Technology]({{ADR_PATH}})

## 6. Conceptual Data Model

### 6.1 Entity Catalog

| ID | Entity | Business Description |
|----|--------|----------------------|
| ENT-001 | User | {{DESCRIPTION}} |
| ENT-002 | Resource | {{DESCRIPTION}} |

### 6.2 Conceptual Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ RESOURCE : owns
```

### 6.3 Business Relationships

| Source Entity | Relationship | Target Entity | Cardinality |
|---------------|--------------|---------------|-------------|
| User | Owns | Resource | One-to-Many |

### 6.4 Business Constraints

- {{BUSINESS_CONSTRAINT}}
- {{ENTITY_EXISTENCE_RULE}}
- {{RELATIONSHIP_RULE}}

## 7. Logical Data Model

### 7.1 Logical Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ RESOURCE : owns

    USER {
        identifier id PK
        string name
        string email UK
        datetime created_at
        datetime updated_at
    }

    RESOURCE {
        identifier id PK
        identifier user_id FK
        string name
        string description
        string status
        datetime created_at
        datetime updated_at
    }
```

### 7.2 Logical Attributes

| Entity | Attribute | Logical Type | Required | Key |
|--------|-----------|--------------|----------|-----|
| User | id | Identifier | Yes | PK |
| User | name | Text | Yes | - |
| User | email | Email | Yes | UK |
| Resource | id | Identifier | Yes | PK |
| Resource | user_id | Identifier | Yes | FK |
| Resource | name | Text | Yes | - |
| Resource | description | Text | No | - |
| Resource | status | Enumeration | Yes | - |

### 7.3 Relationship Catalog

| ID | Parent | Child | Cardinality | Optionality |
|----|--------|-------|-------------|-------------|
| REL-001 | User | Resource | 1:N | Resource requires User |

### 7.4 Normalization

| Normal Form | Evaluation | Evidence |
|-------------|------------|----------|
| 1NF | {{STATUS}} | {{EVIDENCE}} |
| 2NF | {{STATUS}} | {{EVIDENCE}} |
| 3NF | {{STATUS}} | {{EVIDENCE}} |

### 7.5 Denormalization Decisions

| Entity | Decision | Justification | Consistency Strategy |
|--------|----------|---------------|----------------------|
| {{ENTITY}} | {{DECISION_OR_NA}} | {{RATIONALE}} | {{STRATEGY}} |

<!--
Denormalization must be justified by actual
requirements or measured performance constraints.
-->

## 8. Physical Data Model

### 8.1 Naming Conventions

| Object | Convention | Example |
|--------|------------|---------|
| Tables | plural snake_case | flight_routes |
| Columns | snake_case | created_at |
| Primary Keys | id | id |
| Foreign Keys | entity_id | user_id |
| Unique Constraints | uq_table_columns | uq_users_email |
| Foreign Key Constraints | fk_table_column | fk_resources_user_id |
| Check Constraints | ck_table_rule | ck_resources_status |
| Indexes | idx_table_columns | idx_resources_user_id |

### 8.2 Data Type Standards

| Data Category | PostgreSQL Type | Notes |
|---------------|-----------------|-------|
| Identifier | UUID / BIGINT | Select per project |
| Short Text | VARCHAR(n) | Business-defined limit |
| Long Text | TEXT | Variable-length content |
| Boolean | BOOLEAN | True or false |
| Integer | INTEGER / BIGINT | Select appropriate range |
| Exact Decimal | NUMERIC(p,s) | Avoid floating-point rounding |
| Monetary Amount | BIGINT / NUMERIC | Minor units or exact decimal |
| Currency | VARCHAR(3) | ISO 4217 currency code |
| Date | DATE | Calendar date |
| Timestamp | TIMESTAMPTZ | Store absolute instants |
| Structured Data | JSONB | When justified |

### 8.3 Physical Entity Relationship Diagram

```mermaid
erDiagram
    users ||--o{ resources : owns

    users {
        uuid id PK
        varchar name
        varchar email UK
        timestamptz created_at
        timestamptz updated_at
    }

    resources {
        uuid id PK
        uuid user_id FK
        varchar name
        text description
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }
```

### 8.4 Table Catalog

| ID | Table | Module | Description |
|----|-------|--------|-------------|
| TBL-001 | users | Identity | Stores user records |
| TBL-002 | resources | {{MODULE}} | Stores owned resources |

## 9. Data Dictionary

<!--
Duplicate the following section for each table.

Document actual constraints, defaults,
classification and business meaning.
-->

### 9.1 Table: users

| Field | Information |
|-------|-------------|
| Table ID | TBL-001 |
| Module | Identity |
| Description | Stores user records |
| Primary Key | id |
| Related Requirements | FR-{{NUMBER}} |
| Data Classification | Confidential |
| Retention Policy | {{RETENTION_POLICY}} |

| Column | Type | Nullable | Default | Key | Description |
|--------|------|----------|---------|-----|-------------|
| id | UUID | No | gen_random_uuid() | PK | Unique identifier |
| name | VARCHAR(150) | No | - | - | User display name |
| email | VARCHAR(254) | No | - | UK | User email |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - | Creation instant |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - | Last update instant |

### Constraints

| Constraint | Type | Columns | Rule |
|------------|------|---------|------|
| users_pkey | Primary Key | id | Unique identifier |
| uq_users_email | Unique | email | Prevent duplicate stored email |

### 9.2 Table: resources

| Field | Information |
|-------|-------------|
| Table ID | TBL-002 |
| Module | {{MODULE}} |
| Description | Stores user-owned resources |
| Primary Key | id |
| Related Requirements | FR-{{NUMBER}} |
| Data Classification | {{CLASSIFICATION}} |
| Retention Policy | {{RETENTION_POLICY}} |

| Column | Type | Nullable | Default | Key | Description |
|--------|------|----------|---------|-----|-------------|
| id | UUID | No | gen_random_uuid() | PK | Unique identifier |
| user_id | UUID | No | - | FK | Resource owner |
| name | VARCHAR(150) | No | - | - | Resource name |
| description | TEXT | Yes | NULL | - | Optional description |
| status | VARCHAR(20) | No | active | - | Resource status |
| created_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - | Creation instant |
| updated_at | TIMESTAMPTZ | No | CURRENT_TIMESTAMP | - | Last update instant |

### Constraints

| Constraint | Type | Columns | Rule |
|------------|------|---------|------|
| resources_pkey | Primary Key | id | Unique identifier |
| fk_resources_user_id | Foreign Key | user_id | References users.id |
| ck_resources_status | Check | status | active or inactive |
| ck_resources_name | Check | name | Non-empty trimmed name |
| ck_resources_description | Check | description | Maximum 1000 characters |

## 10. Relationships and Referential Integrity

### 10.1 Foreign Key Catalog

| Constraint | Source | Target | On Delete | On Update |
|------------|--------|--------|-----------|-----------|
| fk_resources_user_id | resources.user_id | users.id | RESTRICT | RESTRICT |

### 10.2 Referential Actions

| Action | Usage |
|--------|-------|
| RESTRICT | Prevent changes that violate references |
| CASCADE | Propagate changes when explicitly required |
| SET NULL | Preserve optional dependent records |
| NO ACTION | Enforce referential integrity according to constraint timing |

### 10.3 Relationship Validation

{{RELATIONSHIP_VALIDATION_STRATEGY}}

<!--
Avoid using CASCADE indiscriminately.
Deletion behavior must follow business and retention rules.
-->

## 11. Database Schema

### 11.1 SQL Schema Example

<!--
Illustrative PostgreSQL schema.

Choose a single migration source of truth.
Do not execute this SQL separately when equivalent
tables are already managed by ORM migrations.
-->

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(150) NOT NULL,
    email VARCHAR(254) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL
        DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL
        DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_users_email
        UNIQUE (email)
);

CREATE TABLE resources (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL,
    name VARCHAR(150) NOT NULL,
    description TEXT,
    status VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at TIMESTAMPTZ NOT NULL
        DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL
        DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_resources_user_id
        FOREIGN KEY (user_id)
        REFERENCES users(id)
        ON DELETE RESTRICT
        ON UPDATE RESTRICT,

    CONSTRAINT ck_resources_status
        CHECK (status IN ('active', 'inactive')),

    CONSTRAINT ck_resources_name
        CHECK (char_length(trim(name)) > 0),

    CONSTRAINT ck_resources_description
        CHECK (char_length(description) <= 1000)
);

CREATE INDEX idx_resources_user_id_created_at
    ON resources (user_id, created_at DESC);
```

### 11.2 Automatic Timestamp Management

```sql
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_users_updated_at
BEFORE UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER trg_resources_updated_at
BEFORE UPDATE ON resources
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();
```

<!--
Choose a consistent timestamp strategy.
Database triggers cover writes outside the ORM.
Avoid conflicting application and database behavior.
-->

### 11.3 ORM Schema Example

<!--
Illustrative Prisma model definitions.
Configure the datasource and generator according
to the installed Prisma version.

Database CHECK constraints and triggers may require
custom SQL migrations.
-->

```prisma
model User {
  id        String   @id
    @default(dbgenerated("gen_random_uuid()"))
    @db.Uuid

  name      String   @db.VarChar(150)
  email     String   @unique(map: "uq_users_email")
    @db.VarChar(254)

  createdAt DateTime @default(now())
    @map("created_at")
    @db.Timestamptz(6)

  updatedAt DateTime @default(now())
    @map("updated_at")
    @db.Timestamptz(6)

  resources Resource[]

  @@map("users")
}

model Resource {
  id          String   @id
    @default(dbgenerated("gen_random_uuid()"))
    @db.Uuid

  userId      String   @map("user_id") @db.Uuid
  name        String   @db.VarChar(150)
  description String?  @db.Text
  status      String   @default("active") @db.VarChar(20)

  createdAt   DateTime @default(now())
    @map("created_at")
    @db.Timestamptz(6)

  updatedAt   DateTime @default(now())
    @map("updated_at")
    @db.Timestamptz(6)

  user User @relation(
    fields: [userId],
    references: [id],
    onDelete: Restrict,
    onUpdate: Restrict,
    map: "fk_resources_user_id"
  )

  @@index(
    [userId, createdAt(sort: Desc)],
    map: "idx_resources_user_id_created_at"
  )

  @@map("resources")
}
```

<!--
This example assumes database-managed updated_at
through the SQL triggers described above.

If the project adopts Prisma @updatedAt instead,
document the alternative and its limitations.

Format and validate the schema using the installed
Prisma CLI before generating migrations.
-->

### 11.4 Schema Source of Truth

| Field | Decision |
|-------|----------|
| Schema Definition | {{SCHEMA_PATH}} |
| Migration Directory | {{MIGRATION_PATH}} |
| Custom SQL | {{CUSTOM_SQL_PATH_OR_NA}} |
| Schema Owner | {{OWNER}} |

## 12. Indexing Strategy

### 12.1 Index Catalog

| Index | Table | Columns | Type | Purpose |
|-------|-------|---------|------|---------|
| users_pkey | users | id | B-tree | Primary key |
| uq_users_email | users | email | Unique B-tree | Email lookup |
| resources_pkey | resources | id | B-tree | Primary key |
| idx_resources_user_id_created_at | resources | user_id, created_at DESC | B-tree | Owner filtering and date ordering |

### 12.2 Query Patterns

| ID | Query Pattern | Expected Frequency | Related Index |
|----|---------------|--------------------|---------------|
| QRY-001 | Find user by email | {{FREQUENCY}} | uq_users_email |
| QRY-002 | List resources by owner | {{FREQUENCY}} | idx_resources_user_id_created_at |

### 12.3 Query Example

```sql
SELECT
    id,
    name,
    status,
    created_at
FROM resources
WHERE user_id = $1
ORDER BY created_at DESC
LIMIT $2;
```

### 12.4 Query Execution Analysis

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    id,
    name,
    status,
    created_at
FROM resources
WHERE user_id = '00000000-0000-4000-8000-000000000001'
ORDER BY created_at DESC
LIMIT 20;
```

<!--
Use representative test data.

EXPLAIN ANALYZE executes the query.
Avoid running expensive or modifying statements
against production without appropriate controls.
-->

### 12.5 Index Review

- [ ] Indexes support actual query patterns.
- [ ] Redundant indexes are identified.
- [ ] Foreign key access patterns are evaluated.
- [ ] Write overhead is considered.
- [ ] Query plans are evaluated with representative data.

## 13. Data Integrity

### 13.1 Entity Integrity

{{ENTITY_INTEGRITY_STRATEGY}}

### 13.2 Referential Integrity

{{REFERENTIAL_INTEGRITY_STRATEGY}}

### 13.3 Domain Integrity

{{DOMAIN_INTEGRITY_STRATEGY}}

### 13.4 Business Rule Enforcement

| Rule | Domain Layer | Database Constraint | Verification |
|------|--------------|---------------------|--------------|
| BR-{{NUMBER}} | {{RULE}} | {{CONSTRAINT_OR_NA}} | {{TEST_ID}} |

### 13.5 Validation Responsibilities

| Layer | Responsibility |
|-------|----------------|
| Frontend | Immediate user feedback |
| Presentation | Request validation |
| Domain | Business invariants |
| Database | Persistent data integrity |

## 14. Transactions and Concurrency

### 14.1 Transaction Strategy

{{TRANSACTION_STRATEGY}}

### 14.2 ACID Properties

| Property | Application |
|----------|-------------|
| Atomicity | Related operations succeed or fail together |
| Consistency | Valid database constraints are preserved |
| Isolation | Concurrent operations follow defined isolation rules |
| Durability | Committed changes survive supported failure scenarios |

### 14.3 Transaction Boundaries

| Operation | Transaction Scope | Isolation Level |
|-----------|-------------------|-----------------|
| {{OPERATION}} | {{SCOPE}} | {{ISOLATION_LEVEL}} |

### 14.4 Concurrency Control

{{OPTIMISTIC_OR_PESSIMISTIC_LOCKING_STRATEGY}}

### 14.5 Transaction Failure Handling

{{ROLLBACK_AND_RETRY_STRATEGY}}

## 15. Migration Strategy

### 15.1 Migration Tool

{{MIGRATION_TOOL}}

### 15.2 Migration Workflow

```mermaid
flowchart TD
    Change["Schema Change"]
    Migration["Generate Migration"]
    Review["Review Migration SQL"]
    Local["Apply in Development"]
    Tests["Run Integration Tests"]
    Commit["Commit Migration"]
    Staging["Apply in Staging"]
    Validate["Validate Data and Schema"]
    Approval["Approve Deployment"]
    Production["Apply Production Migration"]

    Change --> Migration
    Migration --> Review
    Review --> Local
    Local --> Tests
    Tests --> Commit
    Commit --> Staging
    Staging --> Validate
    Validate --> Approval
    Approval --> Production
```

### 15.3 Prisma Migration Commands

Development:

```bash
npx prisma migrate dev --name add_resources
```

Staging or production:

```bash
npx prisma migrate deploy
```

Migration status:

```bash
npx prisma migrate status
```

Schema validation:

```bash
npx prisma validate
```

<!--
Never use migrate reset or migrate dev
against production databases.

Review generated SQL before deployment.
Use an authorized migration account.
-->

### 15.4 Migration Catalog

| Migration | Description | Status | Related Issue |
|-----------|-------------|--------|---------------|
| {{MIGRATION_ID}} | {{DESCRIPTION}} | Planned | {{ISSUE}} |

### 15.5 Backward Compatibility

{{BACKWARD_COMPATIBILITY_STRATEGY}}

### 15.6 Destructive Changes

{{DESTRUCTIVE_CHANGE_APPROVAL_STRATEGY}}

### 15.7 Recovery Strategy

{{FORWARD_FIX_OR_RESTORE_STRATEGY}}

<!--
Not every migration can be safely reversed.
Evaluate data loss and application compatibility
before choosing a recovery strategy.
-->

## 16. Seed Data

### 16.1 Seed Strategy

{{SEED_STRATEGY}}

### 16.2 Seed Categories

| Category | Environment | Purpose |
|----------|-------------|---------|
| Reference Data | Authorized environments | Required application data |
| Development Data | Development | Local demonstrations |
| Test Fixtures | Testing | Repeatable automated tests |
| Demonstration Data | Demo / Staging | Product demonstrations |

### 16.3 Seed Execution

```bash
npx prisma db seed
```

<!--
Configure the seed command for the installed
Prisma version before execution.

Seed scripts should be repeatable where appropriate.
Never seed real credentials or personal data.
-->

## 17. Data Lifecycle

### 17.1 Data Classification

| Classification | Description | Examples |
|----------------|-------------|----------|
| Public | Approved for public access | Public reference data |
| Internal | Intended for internal use | Operational metadata |
| Confidential | Restricted business or personal data | User email |
| Restricted | Highly sensitive information | Authentication secrets |

### 17.2 Classification Catalog

| Entity | Attribute | Classification | Protection |
|--------|-----------|----------------|------------|
| User | email | Confidential | {{PROTECTION}} |
| {{ENTITY}} | {{ATTRIBUTE}} | {{CLASSIFICATION}} | {{PROTECTION}} |

### 17.3 Retention Policy

| Data Category | Retention Period | Rationale | Disposal Method |
|---------------|------------------|-----------|-----------------|
| {{CATEGORY}} | {{PERIOD}} | {{RATIONALE}} | {{METHOD}} |

### 17.4 Deletion Strategy

| Entity | Deletion Type | Justification |
|--------|---------------|---------------|
| {{ENTITY}} | {{HARD_OR_SOFT_DELETE}} | {{RATIONALE}} |

### 17.5 Data Archiving

{{ARCHIVING_STRATEGY_OR_NA}}

### 17.6 Data Anonymization

{{ANONYMIZATION_STRATEGY_OR_NA}}

## 18. Database Security

### 18.1 Access Control

| Role | Responsibility | Permissions |
|------|----------------|-------------|
| Application | Runtime operations | Required data operations only |
| Migration | Schema management | Authorized DDL and DML |
| Read-only | Approved reporting | Restricted SELECT |
| Administrator | Database administration | Controlled administrative access |

### 18.2 Least Privilege

{{LEAST_PRIVILEGE_STRATEGY}}

### 18.3 Credential Management

{{CREDENTIAL_MANAGEMENT_STRATEGY}}

### 18.4 Encryption

| Protection | Strategy |
|------------|----------|
| In Transit | {{TLS_STRATEGY}} |
| At Rest | {{ENCRYPTION_STRATEGY}} |
| Sensitive Fields | {{FIELD_PROTECTION_STRATEGY}} |
| Passwords | {{PASSWORD_HASHING_STRATEGY_OR_NA}} |

### 18.5 SQL Injection Prevention

- Use parameterized queries.
- Validate external input.
- Avoid unsafe dynamic SQL.
- Restrict database privileges.
- Review raw SQL operations.

### 18.6 Privacy Requirements

{{PRIVACY_REQUIREMENTS}}

<!--
Evaluate applicable legislation, including LGPD
when processing personal data in Brazil.

Document the legal basis, retention and data
subject request procedures where applicable.
-->

### 18.7 Audit Logging

{{DATABASE_AUDIT_STRATEGY}}

## 19. Environment Configuration

| Environment | Database | Data Type | Access |
|-------------|----------|-----------|--------|
| Development | {{DATABASE}} | Synthetic | Developer |
| Testing | {{DATABASE}} | Test fixtures | Test runner |
| Staging | {{DATABASE}} | Synthetic or approved sanitized data | Restricted |
| Production | {{DATABASE}} | Real application data | Authorized services |

### 19.1 Environment Variables

| Variable | Purpose | Required |
|----------|---------|----------|
| DATABASE_URL | Runtime database connection | Yes |
| {{VARIABLE}} | {{PURPOSE}} | {{YES_NO}} |

### 19.2 Connection Configuration

| Setting | Value | Rationale |
|---------|-------|-----------|
| Connection Pool Size | {{VALUE}} | {{RATIONALE}} |
| Connection Timeout | {{VALUE}} | {{RATIONALE}} |
| Statement Timeout | {{VALUE}} | {{RATIONALE}} |
| TLS Mode | {{VALUE}} | {{RATIONALE}} |

## 20. Performance Strategy

### 20.1 Performance Requirements

| Metric | Target | Measurement Method |
|--------|--------|--------------------|
| Query Latency | {{TARGET}} | {{METHOD}} |
| Transaction Throughput | {{TARGET}} | {{METHOD}} |
| Connection Utilization | {{TARGET}} | {{METHOD}} |
| Storage Growth | {{TARGET}} | {{METHOD}} |

### 20.2 Query Optimization

- Select only required columns.
- Avoid unnecessary database round trips.
- Prevent N+1 query patterns.
- Use pagination for large collections.
- Evaluate query execution plans.
- Measure performance before optimization.

### 20.3 Pagination Strategy

{{OFFSET_OR_CURSOR_PAGINATION_STRATEGY}}

### 20.4 Caching Strategy

{{CACHING_STRATEGY_OR_NA}}

### 20.5 Scalability Strategy

{{SCALABILITY_STRATEGY}}

## 21. Backup and Recovery

### 21.1 Recovery Objectives

| Metric | Target | Rationale |
|--------|--------|-----------|
| RPO | {{TARGET}} | {{RATIONALE}} |
| RTO | {{TARGET}} | {{RATIONALE}} |

### 21.2 Backup Policy

| Backup Type | Frequency | Retention | Storage |
|-------------|-----------|-----------|---------|
| {{BACKUP_TYPE}} | {{FREQUENCY}} | {{RETENTION}} | {{STORAGE}} |

### 21.3 PostgreSQL Backup Example

```bash
pg_dump --format=custom \
  --file=backup.dump \
  --dbname=app_database
```

### 21.4 Recovery Example

Restore into an isolated recovery database:

```bash
pg_restore \
  --exit-on-error \
  --dbname=app_recovery_database \
  backup.dump
```

<!--
The recovery database must already exist
and must be prepared for the restore.

Use secure authentication configuration.
Protect backup files with appropriate access controls.

These examples use Bash line continuation.
Adapt commands for the target shell.

A logical dump alone does not provide point-in-time
recovery or guarantee the required RPO and RTO.
-->

### 21.5 Recovery Validation

| Activity | Expected Result | Evidence |
|----------|-----------------|----------|
| Restore backup | Successful restoration | {{EVIDENCE}} |
| Validate schema | Expected schema version | {{EVIDENCE}} |
| Validate integrity | Constraints preserved | {{EVIDENCE}} |
| Execute smoke tests | Critical operations succeed | {{EVIDENCE}} |
| Measure recovery time | RTO target evaluated | {{EVIDENCE}} |

## 22. Database Observability

| Metric | Threshold | Monitoring Method |
|--------|-----------|-------------------|
| Active Connections | {{THRESHOLD}} | {{METHOD}} |
| Slow Queries | {{THRESHOLD}} | {{METHOD}} |
| Transaction Failures | {{THRESHOLD}} | {{METHOD}} |
| Storage Utilization | {{THRESHOLD}} | {{METHOD}} |
| Lock Wait Time | {{THRESHOLD}} | {{METHOD}} |
| Backup Failures | {{THRESHOLD}} | {{METHOD}} |

### 22.1 Alerting

{{DATABASE_ALERTING_STRATEGY}}

### 22.2 Maintenance

{{DATABASE_MAINTENANCE_STRATEGY}}

## 23. Database Testing

### 23.1 Testing Strategy

| Test Type | Objective |
|-----------|-----------|
| Unit | Validate domain data rules |
| Integration | Validate real database operations |
| Migration | Validate schema evolution |
| Environment | Validate connectivity and configuration |
| Performance | Validate query and transaction targets |
| Recovery | Validate backup restoration |

### 23.2 Database Test Cases

| Test ID | Scenario | Expected Result |
|---------|----------|-----------------|
| INT-{{NUMBER}} | Insert valid resource | Record persisted |
| INT-{{NUMBER}} | Insert duplicate email | Unique constraint rejects operation |
| INT-{{NUMBER}} | Insert invalid foreign key | Referential constraint rejects operation |
| INT-{{NUMBER}} | Insert invalid status | Check constraint rejects operation |
| INT-{{NUMBER}} | Transaction failure | Related changes rolled back |
| ENV-{{NUMBER}} | Database connectivity | Connection established |
| ENV-{{NUMBER}} | Migration status | Expected migrations applied |

### 23.3 Test Data Isolation

{{TEST_DATA_ISOLATION_STRATEGY}}

### 23.4 Database Cleanup

{{TEST_DATABASE_CLEANUP_STRATEGY}}

<!--
Destructive cleanup must be restricted
to explicitly authorized test databases.
-->

## 24. Requirements Traceability

| Requirement | Entity | Constraint or Operation | Test |
|-------------|--------|-------------------------|------|
| FR-{{NUMBER}} | {{ENTITY}} | {{OPERATION}} | INT-{{NUMBER}} |
| BR-{{NUMBER}} | {{ENTITY}} | {{CONSTRAINT}} | INT-{{NUMBER}} |
| NFR-{{NUMBER}} | {{ENTITY}} | {{CONTROL}} | {{TEST_ID}} |

## 25. Database Architecture Decisions

| ADR | Decision | Status | Reference |
|-----|----------|--------|-----------|
| ADR-{{NUMBER}} | {{DECISION}} | Proposed | {{PATH}} |

## 26. Risks and Technical Debt

| ID | Description | Impact | Mitigation | Related Issue |
|----|-------------|--------|------------|---------------|
| RISK-001 | {{RISK}} | {{IMPACT}} | {{MITIGATION}} | {{ISSUE}} |
| TD-001 | {{TECHNICAL_DEBT}} | {{IMPACT}} | {{ACTION}} | {{ISSUE}} |

## 27. Database Design Review Checklist

### Modeling

- [ ] Conceptual model is documented.
- [ ] Logical model is documented.
- [ ] Physical model is documented.
- [ ] Entities reflect business requirements.
- [ ] Relationships and cardinalities are defined.
- [ ] Normalization is evaluated.
- [ ] Denormalization is justified when applicable.

### Implementation

- [ ] Naming conventions are consistent.
- [ ] Data types are appropriate.
- [ ] Primary keys are defined.
- [ ] Foreign keys are defined.
- [ ] Unique constraints are defined.
- [ ] Check constraints are evaluated.
- [ ] Indexes support actual query patterns.
- [ ] Data dictionary is complete.

### Security

- [ ] Sensitive data is classified.
- [ ] Database access follows least privilege.
- [ ] Credentials are managed securely.
- [ ] Encryption requirements are evaluated.
- [ ] Privacy and retention policies are documented.

### Operations

- [ ] Migrations are version controlled.
- [ ] Seed data is appropriate for each environment.
- [ ] Environments are isolated.
- [ ] Backup policy is defined.
- [ ] Recovery procedures are tested.
- [ ] Monitoring strategy is defined.

### Quality

- [ ] Database integration tests are implemented.
- [ ] Constraint violations are tested.
- [ ] Transaction behavior is tested.
- [ ] Migration behavior is verified.
- [ ] Requirements are traceable.
- [ ] Documentation matches the implemented schema.

## 28. References

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Prisma Documentation](https://www.prisma.io/docs)
- [Mermaid Entity Relationship Diagrams](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)
- [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Database Security](https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html)

## 29. Engineering Standards

- [Database Design](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/architecture/database-design.md)
- [Clean Architecture](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/architecture/clean-architecture.md)
- [Backend Architecture](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/architecture/backend-architecture.md)
- [Integration Testing](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/integration-testing.md)
- [Environment Testing](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/environment-testing.md)
- [Environments](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/devops/environments.md)
- [Architecture Decision Records](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/documentation/architecture-decision-records.md)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026