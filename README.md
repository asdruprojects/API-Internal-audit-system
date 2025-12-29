# Sistema de Auditoria Interna ConsultoresJDG

BACKEND

Access Backend: cd backend

Install Dependencies: npm install

Run Server: npm run backend (Corre el proyecto backend)
Run Migrations: npx sequelize-cli db:migrate (Realiza un alter table en las tablas cuyos campos fueron modificados)
Run Seeders: npx sequelize-cli db:seed:all (Insertar todos los Seeders)
        npx sequelize-cli db:seed --seed {nombre del archivo} (Insertar un Seeder)
Undo Seeders: npx sequelize-cli db:seed:undo:all (Borrar todos los Seeders)