### SwanSong CMS Front End (Vue.js)

The SwanSong site provides the front end to the SwanSong CMS, giving users the ability to manage the SwanSong CMS data.

The project is a single page application (SPA), developed using the [Vue.js](https://vuejs.org/) library.  

Other libraries used are:

[Vuex (storage)](https://vuex.vuejs.org/)  
[Axios (http client)](https://axios-http.com/docs/intro)           
[VueRouter (routing)](https://router.vuejs.org//)       
[Element-plus (components)](https://element-plus.org/)       

Element-plus rules are used for control validation.
 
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

### Api

The project makes calls to the [SwanSong Api](https://github.com/HammerheadShark666/swansong-backend/wiki).

### Hosting

The SwanSong CMS site is hosted on Azure, within an microsoft.web/staticsites service. 
 
Images are retrieved from Azure Storage Containers.

### CI/CD 

The CI/CD process is:

1. Push local branch to remote branch.

2. Create a pull request for the branch.

3. Merge pull request into the main branch.

4. The merge to main triggers the ci/cd pipeline workflow to build and deploy the project to the Azure Static Website **swansong-fe-uat**. 

### Code

The pipeline workflow file can be found at [azure-static-web-apps-yellow-glacier-0d171ca03.yml](https://github.com/HammerheadShark666/swansong-frontend/blob/main/.github/workflows/azure-static-web-apps-yellow-glacier-0d171ca03.yml)

### Completed Pipeline Workflow

<img src="https://user-images.githubusercontent.com/103519731/186966525-22e3f771-7577-4f4c-adca-f5931d4a0d6c.PNG" width="700"/>
