Since 3.5.0 we support MySQL for main database and fade out Cubrid. so, we provide Cubrid to MySQL migration script.  
you can use by following steps.

1. Download migration scripts from GitHub.

   <img width="437" src="assets/mysql-migration-1.png">

2. Edit database configuration in `cubrid-to-mysql-migrator.js`.
3. Run npm install for installation required modules.
4. Run node --max-old-space-size=5120 cubrid-to-mysql-migrator.js.
   - You must create the ngrinder database manually in your MySQL before running the script.
5. Wait migration.

   <img width="561" src="assets/mysql-migration-2.png">