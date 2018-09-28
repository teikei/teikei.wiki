*  get database dump from legacy prod system
￼*  Migrate legacy data
*  psql teikei_dev < dump.sql
*  migrations: yarn migrate:latest
*  drop table knex_migrations;
*  drop table knex_migrations_lock;
*  api: yarn migrate:latest
￼*  add test users [superadmin@teikei.com](mailto:superadmin@teikei.com), [admin@teikei.com](mailto:admin@teikei.com), [user@teikei.com](mailto:user@teikei.com)
￼*  Transfer data to database
*  dokku postgres:expose api-staging-db
*  source db: pgadmin backup
*  target db: drop schema public cascade; create schema public;
*  target db: pgadmin restore
￼*  deploy all services
*  git push map-staging
￼*  git push admin-staging
* git push api-staging
￼* git push migrations-staging
* cleanup containers