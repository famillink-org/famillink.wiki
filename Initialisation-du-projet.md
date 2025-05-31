## Pour l'API :

1 - Installation du client :
`npm i -g @nestjs/cli`

2 - Installation de pnpm :
`curl -fsSL https://get.pnpm.io/install.sh | sh -`
`source /home/nicolas/.bashrc`

3 - Création du projet :
`nest new famillink-api`

4 - Tests :
`cd famillink-api/`
`pnpm run start`

5 - Initialisation git :
`git remote add origin git@github.com:famillink-org/famillink-api.git`
`git branch -M main`
`git add .`
`git commit -am 'Chore: first commit after project creation'`
`git push -u origin main`

## Pour le front :

1 - Installation du client :
`pnpm install -g @angular/cli`
`source /home/nicolas/.bashrc`
`cd ..`

2 - Création du projet
`ng new famillink-app --package-manager=pnpm`

3 - Tests :
`cd famillink-app/`
`pnpm run start` 

4 - Initialisation git :
`git remote add origin git@github.com:famillink-org/famillink-app.git`
`git branch -M main`
`git add .`
`git commit -am 'Chore: first commit after project creation'`
`git push -u origin main`