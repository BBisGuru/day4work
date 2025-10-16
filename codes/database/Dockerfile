FROM postgres:15-alpine

COPY init-database.sql /docker-entrypoint-initdb.d/

#set environment variable

ENV POSTGRE_USER =nimc_user
ENV POSTGRE_DB=nimc_db
ENV POSTGRE_PASSWORD =nimc_password

EXPOSE 5432




