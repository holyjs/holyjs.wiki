![Google](https://camo.githubusercontent.com/204e6b07369021b5b9eb7d228d051aca72a457ef/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f7468756d622f322f32662f476f6f676c655f323031355f6c6f676f2e7376672f3130303070782d476f6f676c655f323031355f6c6f676f2e7376672e706e67)

To use Google API Client please follow this directions.

1. Go to [Google Cloud Console](https://cloud.google.com/console/project)
2. Click on **Create Project** button from top navbar (on dropdown menu).
3. Enter a _project name_, then click on **Create** button.
4. Wait until Google create project. Google will automatically redirect to project name.
5. Click on **Enable and manage APIs** link on **Use Google APIs** box.
6. Click on **Google+ API** in **Social APIs**
7. Click on **Enable** blue button. 
8. Click to **Credentials** on sidebar.
9. Click on **Create Credentials** blue button.
10. Select **OAuth Client ID**
11. Select **Web application** in list.
12. Set a name for application.
13. Set **http://localhost:3000** for **Authorized JavaScript origins**.
14. Set **http://localhost:3000/auth/google/callback** for **Authorized redirect URIs**.
15. Click on **Create** button.
16. Copy **client ID** and **client secret** to `.env` file.

> Please change **Authorized JavaScript origins** and **Authorized redirect URIs** on deployment to production.