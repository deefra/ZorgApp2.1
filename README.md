# ZorgApp 2.1

I made this for a school assignment. It's a small healthcare app that runs in the terminal, written in Java with JLine. After logging in you can look up a patient by name or ID, view and edit their details, see their prescriptions and browse the list of medications. Some menu options, like adding medication, aren't finished.

All data is made up and lives in memory, so changes are gone once you log out or close the app.

## Where to find things

Everything is in `src/main/java`.

- `Main.java` starts the app and switches between the login screen and the main menu
- `menu/` has the screens you see and handles key presses
- `patient/` has the patient class, search and editing
- `medication/` has the medication list
- `prescriptions/` links medications to patients
- `user/` handles accounts and logging in
- `util/` has helpers for centering text, input and colors

## How to run it

You need JDK 25 and IntelliJ IDEA.

1. Open the project folder in IntelliJ and let it load the Maven dependencies.
2. Go to Build > Build Artifacts > ZorgApp2.1:jar > Build.
3. Open a terminal in the project folder and run:

```
java -jar out/artifacts/ZorgApp2_1_jar/ZorgApp2.1.jar
```

Use a real terminal for this. The menus don't work properly in IntelliJ's run window.

You can log in with username `admin` and password `admin`.
