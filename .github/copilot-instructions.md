# GitHub Copilot Instructions — TaskManager Project

## Database environment
- Local development: SQL Server 2025 running in a Docker container
- Cloud / production: Azure SQL Database
- All T-SQL must be compatible with both environments
- When using SQL Server 2025-specific features (e.g., VECTOR data type,
  native JSON functions), mark them with a comment:
  -- Requires SQL Server 2025 / Azure SQL Database

## T-SQL conventions
- Use PascalCase for ALL table and column names (e.g., TaskId, CreatedAt, UserId)
- Use NVARCHAR for all text/string columns — never VARCHAR
- Use BIGINT for all primary keys — never INT
- Every table MUST include these audit columns:
    CreatedAt  DATETIME2(7) NOT NULL DEFAULT GETUTCDATE()
    UpdatedAt  DATETIME2(7) NOT NULL DEFAULT GETUTCDATE()
- Always schema-qualify all objects: dbo.TableName (not just TableName)
- Use clustered primary keys on all tables
- Foreign key column names follow the pattern: [ReferencedTable]Id (e.g., UserId, ProjectId)
- Never use SELECT * — always name columns explicitly

## What I'm building
A task management application. Core entities:
- Users create and belong to Projects
- Projects contain Tasks
- Tasks have Status (todo/in-progress/done) and Priority (low/medium/high/critical)
- Users can be assigned to Tasks (many-to-many)
- Tasks support Comments

## What to avoid
- Do NOT generate stored procedures unless I explicitly ask for one
- Do NOT use deprecated T-SQL syntax (e.g., no *= for joins, no non-ANSI joins)
- Do NOT generate ORM models or application code — focus on T-SQL only
