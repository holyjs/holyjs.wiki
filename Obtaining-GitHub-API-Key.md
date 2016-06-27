![GitHub](https://camo.githubusercontent.com/7318ebef474f99229892e6bf052f0117ca86f0e4/68747470733a2f2f6769746875622e676c6f62616c2e73736c2e666173746c792e6e65742f696d616765732f6d6f64756c65732f6c6f676f735f706167652f4769744875622d4c6f676f2e706e67)

To use GitHub API Client please follow this directions.

1. Go to [Account Settings](https://github.com/settings/profile).
2. Select **Applications** from sidebar.
3. Then inside **Developer applications** click on **Register new application**.
4. Enter _Application Name_ and _Homepage URL_.
5. Type **http://localhost:3000/auth/github/callback** for _Authorization Callback URL_.
6. Click to **Register application**.
7. Copy and paste Client ID and Client Secret to `.env`

> Change **Authorization Callback URL** when deploying to production.