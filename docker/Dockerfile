FROM postgres:15

ENV POSTGRES_DB=taskflow
ENV POSTGRES_USER=taskflow
ENV POSTGRES_PASSWORD=taskflow

COPY init.sql /docker-entrypoint-initdb.d/

EXPOSE 5432