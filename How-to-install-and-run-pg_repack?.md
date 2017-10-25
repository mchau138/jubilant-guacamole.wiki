**pg_repack** is a PostgreSQL extension which lets you remove bloat from tables and indexes, and optionally restore the physical order of clustered indexes. Unlike CLUSTER and VACUUM FULL, it works online, without holding an exclusive lock on the processed tables during processing. pg_repack is efficient to boot, with performance comparable to using CLUSTER directly.

For more information, please go to https://pgxn.org/dist/pg_repack/1.3.3/doc/pg_repack.html

## Step-by-step guide:

Note: This is for Postgres 9.3. Here are the involved steps:

1) wget http://api.pgxn.org/dist/pg_repack/1.4.1/pg_repack-1.4.1.zip
2) unzip pg_repack-1.4.1.zip
3) make sure that you have the right version of the following packages installed. Otherwise, it will not compile:
      
*) ii postgresql-server-dev-9.3 9.3.5-1.pgdg12.4+1 development files for PostgreSQL 9.3 server-side programming
*) ii libpq-dev 9.3.5-1.pgdg12.4+1 header files for libpq5 (PostgreSQL library)
*) ii libpq5 9.3.5-1.pgdg12.4+1 PostgreSQL C client library
    
4) cd pg_repack-1.4.1 
5) sudo make
6) sudo make install
7) login into postgres to create extension of pg_repack:
  activemind_db=# CREATE EXTENSION pg_repack; 

8) export PATH=/usr/lib/postgresql/9.3/bin:$PATH
9) confirm the version of pg_repack : pg_repack --version
10) run pg_repack on the OS command line :
   i.e : pg_repack -h <database-ipaddress> -p 5432 -U <database-user> -d <database-name> -t <database-table>

Related articles
For more information about pg_repack and vacuum, please refer to https://begriffs.com/posts/2016-04-19-postgres-adores-vacuum.html.
