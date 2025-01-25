# Overview 📜

Here you will learn how to install the software and how its structure works in general.

### Summary
- [How to contribute 🚀](#how-to-contribute-)
- [Node version](#node-version)

## How to contribute 🚀

1. **Fork the Repository:**

   - Fork this repository by clicking the "Fork" button in the top right corner of this page. This will create a copy of the repository in your GitHub account.

2. **Clone the Repository:**

   - Clone the forked repository to your local development environment.

   ```bash
   git clone git@github.com:Luizboaventura1/EzosFit
   cd EzosFit
   npm install
   npm run dev

   ```

3. **Create your firebase project**

- put the environment variables in the `.env.template` example.

4. **Firebase configuration**

- Create a document called "users" and another called "foods", and then add the Google login option to Firebase authentication

### .env.template

```
# Create a project in firebase and put your keys here
API_KEY=
AUTH_DOMAIN=
PROJECT_ID=
STORAGE_BUCKET=
MESSAGING_SENDER_ID=
APP_ID=
MEASUREMENT_ID=
```

## Node version

`v22.12.0`