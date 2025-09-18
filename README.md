# Sveikas Startas — pilnas SPA
- Puslapiai: Home, Plans, Questionnaire (vietinė anketa), Contact, Privacy, Terms, Success, 404
- React + Vite + Tailwind + React Router
- Minimalistinis pastelinės spalvos dizainas

## Stripe redirect į svetainės anketą
Stripe Payment Link -> After payment -> Redirect to URL:
- Basic → `https://JŪSŲ-DOMENAS/questionnaire?plan=basic`
- Popular → `https://JŪSŲ-DOMENAS/questionnaire?plan=popular`
- Premium → `https://JŪSŲ-DOMENAS/questionnaire?plan=premium`

## Anketos pateikimas
Pagal nutylėjimą rezultatai saugomi localStorage ir rodoma „Success“.
Norėdami gauti atsakymus el. paštu / į DB be backend'o, įrašykite `FORM_ENDPOINT` `Questionnaire.jsx` faile (pvz., Formspree).

## Paleidimas
npm install
npm run dev

## Vercel
Framework: Vite
Build: npm run build
Output: dist
