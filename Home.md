### SwanSong Front End (Vue.js)

This project is the front end of the SwanSong CMS, giving uses the ability to manage the SwanSong data.

The [SwanSong Api](https://github.com/HammerheadShark666/swansong-backend/wiki) provides the backend functionality.

The project is made up of the following areas:

- [Register](./Register)
- [Forgotten Password](./Forgotten-Password)
- [Login](./Login)
- [Home](./Home-Page)
- [Albums](./Albums)
- [Artists](./Artists)
- [Members](./Members)
- [Look Ups](./Look-Ups)
- [Profile](./Profile)

### Hosting

The Vue.js project is hosted on Azure, within an microsoft.web/staticsites. 
 
Images are retrieved from Azure Storage Containers.

### CI/CD 

The process for CI/CD is:

1. Push local branch to remote branch.

2. Create a pull request for the branch.

3. Merge pull request into the main branch.

4. The Merge triggers the ci/cd pipeline to build and deploy the project to the Azure Static Website  swansong-fe-uat. 