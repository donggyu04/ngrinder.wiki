Since 3.5.0 we support MySQL for main database and fade out Cubrid. so, we provide migration script from Cubrid to MySQL.
you can use by following steps.

1. Download migration scripts from GitHub.

   <img width="437" src="assets/mysql-migration-1.png">

2. Edit database configuration in `cubrid-to-mysql-migrator.js`.
3. Run `npm install` for installation required modules.
4. Run `node --max-old-space-size=5120 cubrid-to-mysql-migrator.js`.
   - You must create ngrinder database manually in your MySQL before running the script.
5. After some time.

   <img width="561" src="assets/mysql-migration-2.png">