# ============================================
# Database Dockerfile - PostgreSQL Alpine
# ============================================

FROM postgres:15-alpine

# Copy initialization script
# Scripts in /docker-entrypoint-initdb.d/ run automatically
# on first container start when data directory is empty
COPY init.sql /docker-entrypoint-initdb.d/

# Set correct permissions for init script
RUN chmod 644 /docker-entrypoint-initdb.d/init.sql
