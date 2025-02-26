# Assignment: Implement i18n Support with react-i18next

## Objective
Extract static text from all screens in the Next.js application and implement internationalization (i18n) using `react-i18next`. The static text should be placed in a single `translations.json` file located next to the `page.tsx` file for each route, with different sections for each language.

## Steps

1. **Install Dependencies**
   - Ensure that `react-i18next` and `i18next` are installed in the project. If not, run:
     ```bash
     npm install react-i18next i18next
     ```

2. **Set Up i18next Configuration**
   - Create a configuration file for `i18next` (e.g., `i18n.ts`) in the `src` directory.
   - Initialize `i18next` with the necessary settings, including language detection and fallback language.

3. **Create Translation Files**
   - For each route, create a single `translations.json` file next to the `page.tsx` file.
   - For now just generate the __english values__ and reference them
   - The structure should look like this.
     ```
     /src
       /app
         /route1
           - page.tsx
           - translations.json
         /route2
           - page.tsx
           - translations.json
     ```

4. **Define Translation Structure**
   - In the `translations.json` file, organize the translations by language. For example:
(there will be no french translations for now. Just an example below.)

```json
{
  "en": {
    "DASHBOARD_WELCOME_MESSAGE": "Welcome to the Dashboard",
    "DASHBOARD_LOGOUT": "Logout"
  },
  "fr": {
    "DASHBOARD_WELCOME_MESSAGE": "Bienvenue au tableau de bord",
    "DASHBOARD_LOGOUT": "Déconnexion"
  }
}
```

5. **Extract Static Text**
   - Go through each `page.tsx` file and identify all static text strings.
   - For each static text string, create a corresponding key in the `translations.json` file under the appropriate language section.

6. **Reference Translation Keys in Components**
   - Replace the static text in `page.tsx` with the corresponding translation keys using the `useTranslation` hook from `react-i18next`. For example:
     ```tsx
     import { useTranslation } from 'react-i18next';

     const Page = () => {
       const { t } = useTranslation();
       return <h1>{t('welcomeMessage')}</h1>;
     };
     ```

7. **Test Each Screen**
   - After making changes, ensure that each screen renders correctly and displays the same text as before.
   - Verify that the translations work by switching languages (if multiple languages are implemented).

8. **Document Changes**
   - Keep a record of all changes made, including the keys added to the `translations.json` file and the corresponding static text that was replaced.

9. **Code Review**
   - Submit the changes for a code review to ensure best practices and consistency across the application.

## Notes
- Ensure that the `translations.json` files are structured properly and follow a consistent naming convention.
- Prefix keys with route name 
- All caps because it's a constant and for clarity.
- Please make a general or common `translations.json` file for the sidebar and the top menu

```json
{
  "en": {
    "DASHBOARD_WELCOME_MESSAGE": "Welcome to the Dashboard",
    "DASHBOARD_LOGOUT": "Logout"
  },
  "fr": {
    "DASHBOARD_WELCOME_MESSAGE": "Bienvenue au tableau de bord",
    "DASHBOARD_LOGOUT": "Déconnexion"
  }
}

```

## Deadline
- Please complete this assignment by 1st of March.
