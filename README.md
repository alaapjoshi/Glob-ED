<p align="center"><img src="docs/images/banner.png" alt="Glob-ED, a learning app prototype with an AI tutor and volunteer teacher directory"></p>

Glob-ED gives students a place to ask an AI tutor questions and browse a directory of volunteer teachers.

![React Native](https://img.shields.io/badge/React_Native-0.71-61DAFB?style=flat&logo=react&logoColor=white) ![Expo](https://img.shields.io/badge/Expo-SDK_48-000020?style=flat&logo=expo&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=flat&logo=firebase&logoColor=black) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat)

## Highlights

- **6 screens** cover the home page, AI tutor, and the teacher flow from sign-up to a chat prototype.
- **3 Expo run targets** share one React Native codebase for Android, iOS, and web.
- Volunteer teachers can add a profile with their name, age, specialties, and timezone. Students can browse those profiles in the Human tab.

## Gallery

<table>
  <tr>
    <td width="50%"><img src="docs/images/gallery-1.png" alt="AI tutor chat showing the question 'Can you explain photosynthesis simply?' and a short plain-language answer" /><br /><sub>The AI tutor answers a photosynthesis question in the Ai tab</sub></td>
    <td width="50%"><img src="docs/images/gallery-2.png" alt="Sign Up as a Teacher form filled in with name, age, specialties, and timezone" /><br /><sub>Volunteer teachers sign up with a four-field form</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/gallery-3.png" alt="Teachers list with three cards, each showing age, specialties, timezone, and a Go to Chat button" /><br /><sub>Registered teachers are listed with a Go to Chat button on each card</sub></td>
    <td width="50%"><img src="docs/images/gallery-4.png" alt="Chat screen for Priya Raman with two blue student messages about a geometry test" /><br /><sub>A teacher's chat screen shows their specialties and the student's messages</sub></td>
  </tr>
</table>

[Project cover](docs/images/cover.png)

## How it works

The **Ai** tab sends the current question to OpenAI's Chat Completions API and displays the reply. The visible conversation stays in React state.

In the **Human** tab, **Sign Up** writes teacher profiles to the Firestore `teachers` collection. **Get Help** fetches the directory when the screen opens. Each teacher card opens a chat prototype with the teacher's name and specialties.

## Run it

Install dependencies with Node.js and npm. The second install command adds the web adapter for Expo SDK 48.

```bash
npm install --legacy-peer-deps
npm install --legacy-peer-deps react-native-web@~0.18.10
```

1. Enable Cloud Firestore in your Firebase project and replace the `firebaseConfig` placeholders in `src/screens/teachers/TeacherSignUpScreen.jsx` and `src/screens/teachers/TeacherListScreen.jsx`.
2. In `src/screens/AiTutorScreen.jsx`, replace the `apiKey` placeholder for local testing.
3. In `src/screens/HomeScreen.jsx`, replace `require('')` with `require('../../assets/Globe-ED.logo.png')`.

```bash
npm run web
npm run android
npm run ios
```

Use Android Studio for the Android emulator or Xcode on macOS for the iOS simulator. If the web build hits an OpenSSL error, try `NODE_OPTIONS=--openssl-legacy-provider npm run web` in a shell that supports inline environment variables.

## Stack

| Area | Technology |
| --- | --- |
| App | React Native 0.71, Expo SDK 48, React Navigation 6, React Native Paper |
| AI tutor | OpenAI Chat Completions API (`gpt-3.5-turbo`) via Axios |
| Teacher profiles | Firebase Cloud Firestore |

## Notes

- Teacher chat messages exist only in screen memory. Teachers never receive them.
- The AI tutor sends each question by itself. Earlier turns stay in the UI.
- The OpenAI key is configured in client code. Keep builds containing a real key local.
- Use the tab bar to navigate. The Home cards and Get Started button are placeholders.

## Author

Alaap Joshi · [GitHub](https://github.com/alaapjoshi) · [LinkedIn](https://linkedin.com/in/alaapjoshi)

## License

[MIT](LICENSE)
