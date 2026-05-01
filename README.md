# Projeto PostgreSQL + Alembic

## Tecnologias
- Python
- Docker
- PostgreSQL
- SQLAlchemy
- Alembic

## Como rodar

```bash
docker-compose up -d
python -m alembic upgrade head
